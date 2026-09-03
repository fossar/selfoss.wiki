## Basic installation

[NixOS](https://nixos.org/nixos/) contains a [module](https://github.com/NixOS/nixpkgs/blob/0107ee8c322e57cdb2ebcc1c9c4286ff7db53d5c/nixos/modules/services/web-apps/selfoss.nix) for installing selfoss as a PHP-FPM service.

You can also choose a different database engine using `services.selfoss.database` option or specify any other settings in `services.selfoss.extraConfig`.

The module however installs selfoss into mutable `/var/lib/selfoss` which can potentially be exploited. Additionally, it runs a stable version of selfoss, but we might want to install development build to get the latest and greatest features. See below for nightly & immutable options.

### Nginx
By default the module assumes a nginx server so we will need to set it up too.

```nix
{ config, lib, pkgs,  ... }:
{
  networking.firewall.allowedTCPPorts = [
    80
    443
  ];

  services = {
    nginx = {
      enable = true;

      virtualHosts = {
        "reader.example.org" = {
          root = "/var/lib/selfoss"; # hardcoded in the module
          extraConfig = ''
            include /var/lib/selfoss/.nginx.conf;
            location ~ \.php$ {
              fastcgi_pass unix:${config.services.phpfpm.pools.${config.services.selfoss.pool}.socket};
              include ${config.services.nginx.package}/conf/fastcgi.conf;
              fastcgi_param PATH_INFO $fastcgi_path_info;
              fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;
            }
          '';
        };
      };
    };

    selfoss = {
      enable = true;
    };
  };
}
```

### Caddy
This leverages the built-in NixOS module and this wiki's Caddy configuration, changing the defaults to work for Caddy and NixOS respectively.

```nixos
{ config, lib, pkgs,  ... }:
{
  networking.firewall.allowedTCPPorts = [
    80
    443
  ];

  services.caddy = {
    enable = true;
    virtualHosts."selfoss.example.com".extraConfig = ''
      root * /var/lib/selfoss

      # Ensure these cannot be leaked.
      @private path /config.ini /data/*
      handle @private {
          respond "Access denied" 403 {
              close
          }
      }

      # Images for feeds
      @media path /favicons/* /thumbnails/*
      handle @media {
          rewrite * /data{path}
          # Keep for a month, favicons might be updated.
          header Cache-Control "max-age=2592000"
          file_server
      }

      # Static assets for PWA support
      @pwa_assets path /selfoss-sw-offline.js /selfoss.webmanifest
      handle @pwa_assets {
          rewrite * /public{path}
          # Not doing cache busting.
          header Cache-Control "no-cache"
          file_server
      }

      # Static assets
      @assets file /public{path}
      handle @assets {
          rewrite * /public{path}
          header Cache-Control "public, max-age=31536000, immutable"
          file_server
      }

      # User customization
      @user_assets path /user.js /user.css
      handle @user_assets {
          # We bust cache using query string parameter.
          header Cache-Control "max-age=31536000, immutable"
          file_server
      }

      handle {
          try_files /index.php
          header Cache-Control "no-cache"
          php_fastcgi unix/${config.services.phpfpm.pools.${config.services.selfoss.pool}.socket}
      }
    '';
  };

  services.phpfpm.pools.selfoss_pool = {
    user = lib.mkForce "caddy";
    settings = {
      "listen.owner" = lib.mkForce "caddy";
      "listen.group" = lib.mkForce "root";
    };

    phpOptions = ''
      ; Set up $_ENV superglobal.
      ; https://php.net/request-order
      variables_order = "EGPCS"
    '';
  };
      
  services.selfoss = {
    enable = true;
    user = "caddy";
  };
}
```

## Using nightly releases of selfoss

### Custom package
```nix
# selfoss.nix
{ stdenv
, fetchurl
, lib
, unzip
}:

stdenv.mkDerivation (finalAttrs: {
  pname = "selfoss";
  version = "2.20-2429274";

  src = fetchurl {
    url = "https://dl.cloudsmith.io/public/fossar/selfoss-git/raw/names/selfoss.zip/versions/${finalAttrs.version}/selfoss-${finalAttrs.version}.zip";
    hash = "sha256-4/qxXL5RGW+h9swcxP1fwMQqkwu3lhPqT40MVgjJz5M=";
  };

  nativeBuildInputs = [
    unzip
  ];

  installPhase = ''
    runHook preInstall

    cp -r . $out

    runHook postInstall
  '';

  meta = {
    description = "Multipurpose RSS reader and aggregation web app";
    homepage = "https://selfoss.aditu.de";
    license = lib.licenses.gpl3Only;
    maintainers = with lib.maintainers; [ jtojnar ];
    platforms = lib.platforms.all;
  };
})
```

```nixos
# configuration.nix
{
  nixpkgs.overlays = [
    (final: prev: {
      # Let’s use latest development build selfoss instead of the stable version from Nixpkgs.
      selfoss = prev.callPackage ./selfoss.nix { };
    })
  ];
}
```

### Url & version overlay
```nixos
{
  nixpkgs.overlays = [
    (final: prev: {
      selfoss = prev.selfoss.overrideAttrs (old: rec {
        version = "2.20-e9de584";
        src = pkgs.fetchurl {
            url = "https://dl.cloudsmith.io/public/fossar/selfoss-git/raw/names/selfoss.zip/versions/${version}/selfoss-${version}.zip";
            hash = "sha256-/MdLjFl+UX+VO7rudh3AzWh+Y8d5ZjLM6B6ZzLp/d+s=";
          };
        });
      })

  ];
}
```

## With immutable root
We will leave downloading and installing selfoss to Nix. selfoss will be loaded from a read-only directory in Nix store so data will need to be written to a different location. We will use systemd for that.

```nix
{ config, lib, pkgs,  ... }:
let
  settings = {
    username = "myname";
    password = "$2y$10$V5mUC2qhO4hGaiIi/d.IhOAuTu6PYAwHvIDI5FjrhakOPo1XA4hz6";
    auto_mark_as_read = true;
    share = "p";
    homepage = "unread";
    datadir = "/var/lib/selfoss";
    logger_destination = "file:php://stderr";
    logger_level = "DEBUG";
    debug = "1"; # extra logging info
    base_url = "https://reader.example.org/";
    items_lifetime = "9999";
  };

  settingsEnv = lib.mapAttrs' (name: value: lib.nameValuePair "selfoss_${name}" value) settings;

  # Modify the upstream nginx config to point to our mutable datadir.
  nginxConf =
    pkgs.runCommand
      "selfoss.nginx.conf"
      {
        src = "${pkgs.selfoss}/.nginx.conf";
      }
      ''
        substitute "$src" "$out" \
          --replace-fail 'try_files $uri /data/$uri;' 'root ${settings.datadir};'
      '';
in {
  networking.firewall.allowedTCPPorts = [
    80
    443
  ];

  services = {
    nginx = {
      enable = true;

      virtualHosts = {
        "reader.example.org" = {
          root = pkgs.selfoss;
          extraConfig = ''
            include ${nginxConf};

            location ~ \.php$ {
              fastcgi_pass unix:${config.services.phpfpm.pools.reader.socket};
              include ${config.services.nginx.package}/conf/fastcgi.conf;
              fastcgi_param PATH_INFO $fastcgi_path_info;
              fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;
            }
          '';
        };
      };
    };

    phpfpm = rec {
      pools = {
        reader = {
          user = "reader";

          settings = {
            "listen.owner" = "nginx";
            "listen.group" = "root";
            "pm" = "dynamic";
            "pm.max_children" = 5;
            "pm.start_servers" = 2;
            "pm.min_spare_servers" = 1;
            "pm.max_spare_servers" = 3;
            # push stderr output to journal
            "catch_workers_output" = true;
            # Accept settings from the systemd service.
            "clear_env" = false;
          };

          phpOptions = ''
            ; Set up $_ENV superglobal.
            ; https://php.net/request-order
            variables_order = "EGPCS"
          '';
        };
      };
    };
  };

  users = {
    users = {
      nginx.extraGroups = [
        "reader"
      ];

      reader = { uid = 501; group = "reader"; isSystemUser = true; };
    };

    groups = {
      reader = { gid = 501; };
    };
  };

  # I was not able to pass the variables through services.phpfpm.pools.reader.phpEnv:
  # https://github.com/NixOS/nixpkgs/issues/79469#issuecomment-631461513
  systemd.services.phpfpm-reader.environment = settingsEnv;
  systemd.services.phpfpm-reader.serviceConfig.StateDirectory = "selfoss"; # TODO: make it create cache, sqlite, thumbnails and favicons subdirectories.

  systemd.services.selfoss-update = {
    serviceConfig = {
      ExecStart = "${pkgs.php}/bin/php ${pkgs.selfoss}/cliupdate.php";
      User = "reader";
      StateDirectory = "selfoss";
    };
    environment = settingsEnv;
    startAt = "hourly";
    wantedBy = [ "multi-user.target" ];
  };

  nixpkgs.overlays = [
    (final: prev: {
      # Let’s use latest development build selfoss instead of the stable version from Nixpkgs.
      selfoss = prev.callPackage ./selfoss.nix { };
    })
  ];
}
```
