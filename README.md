# terraform-cloudflare-lz-device-profiles

Cloudflare One Client device settings, the default and custom device profiles, and their Local Domain Fallback lists.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `devices` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "device_profiles" {
  source  = "CloudflareLandingZone/lz-device-profiles/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  custom_profiles = {
    # Engineers reach the lab range through the client, everything else as
    # normal. Exclude mode: the entries are what stays OFF the tunnel.
    engineering = {
      name       = "Engineering"
      precedence = 10
      match = {
        user_group_names = ["Engineering"]
        os_names         = ["windows", "mac"]
      }

      service_mode  = { mode = "warp" }
      switch_locked = true

      split_tunnel = {
        mode = "exclude"
        entries = [
          { address = "192.168.0.0/16", description = "Home and office LANs" },
          { host = "printer.example.com", description = "Local print server" },
        ]
      }

      fallback_domains = [
        { suffix = "corp.example.com", dns_servers = ["192.0.2.53"] },
        { suffix = "local" },
      ]
    }

    # Contractors: only the application range goes through the client.
    contractors = {
      name             = "Contractors"
      precedence       = 20
      match_expression = "identity.email matches \".*@contractor\\.example\\.net\""

      split_tunnel = {
        mode = "include"
        entries = [
          { address = "198.51.100.0/24", description = "Application range" },
        ]
      }
    }
  }
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
