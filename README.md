<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Cloud GPU for HostBill: Resell HiTechCloud Cloud GPU from HostBill, from order to cancellation"></p>

# HiTechCloud Cloud GPU for HostBill

**English** · [Tiếng Việt](README.vi.md)

HostBill hosting module `hitechcloud_gpu` for resellers. It orders, renews, suspends and cancels HiTechCloud Cloud GPU services through the public User API, and gives the customer power and firewall controls on the HostBill service page.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-hostbill-gpu-en.pptx), [PDF](docs/presentation/hitechcloud-hostbill-gpu-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the module does: Automatic ordering; Power controls; Firewall rules; Renewal; Upgrades; Protected actions"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Customer pays → Module orders → Invoice settled → GPU delivered"></p>

## Function mapping

| HostBill function | What happens upstream |
|---|---|
| Create | `POST /order/{product}` (cycle from the account, configured option map), invoice paid from your credit; the upstream service ID is stored in the account detail "HiTechCloud service ID". A retry after a failed payment pays the same invoice, never orders twice |
| Suspend | Suspend can also power the service off upstream (product option "On suspend" = poweroff). |
| Unsuspend | Reverses what suspend did |
| Terminate | `POST /service/{id}/cancel` — a cancellation request (end of period or immediate, product option "On terminate"), reported as a request |
| Renewal | `POST /service/{id}/renew`, paid from credit, when HostBill renews the account |
| ChangePackage | Only if `GET /service/{id}/upgrade` offers the new product; otherwise a clear error |
| testConnection | `GET /details` with the App connection token |
| Client area | Widget "HiTechCloud" on the service page: upstream details (secrets never shown) and the actions below, protected by the HostBill security token |

To link an existing upstream service, type its ID in the account detail "HiTechCloud service ID".

## Service actions

An action is shown only when `GET /service/{id}/methods` lists its route for that service.

| Key | Action | Who | Upstream route |
|---|---|---|---|
| `start` | Start | client | `PUT /service/@id/vms/start` or `POST /service/@id/shadeform/power` |
| `stop` | Stop | client | `PUT /service/@id/vms/stop` or `POST /service/@id/shadeform/power` |
| `reboot` | Reboot | client | `PUT /service/@id/vms/reboot` or `POST /service/@id/shadeform/power` or `POST /service/@id/instance/restart` |
| `sync` | Sync resource | client | `POST /service/@id/instance/sync` |
| `firewall_add` | Add firewall rule | client | `POST /service/@id/vms/firewall` |

## Installation

1. Install and configure [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) first.
2. Unzip `hitechcloud-hostbill-gpu-<version>.zip` into the HostBill root (`includes/modules/Hosting/hitechcloud_gpu`).
3. Settings → Modules → Hosting Modules → activate **hitechcloud_gpu**.
4. Settings → Apps → add a connection of that type: hostname `api.hitechcloud.vn` or
   `ote.hitechcloud.vn`, password = token (empty = token of the core plugin). Test connection.
5. Extras → HiTechCloud Reseller → Import products of this group (matched by: gpu, nvidia, dgx, ai factory), or
   create a product with module `hitechcloud_gpu` and fill "Upstream product ID".

## Product options

| Option | Meaning |
|---|---|
| Upstream product ID | HiTechCloud product ID |
| Billing cycle | `auto` = account cycle, or a fixed upstream cycle |
| On suspend | `local` or `poweroff` (only where the service supports it) |
| On terminate | `end` or `immediate` |
| Auto-pay upstream | Pay upstream invoices from your credit |
| Client actions | Show the actions to the client |
| Option map | `HostBill option name = upstream custom field ID`, one per line |

## Development

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
then `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## License

MIT, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
