<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Cloud GPU for HostBill"></p>

# HiTechCloud Cloud GPU for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Resell HiTechCloud Cloud GPU from HostBill, from order to cancellation.

Download: [PowerPoint](hitechcloud-hostbill-gpu-en.pptx) · [PDF](hitechcloud-hostbill-gpu-en.pdf)

## One panel instead of two

| Before | With this project |
| --- | --- |
| Staff order the GPU by hand after the customer pays | Create places the upstream order and pays it from your credit |
| A failed payment can lead to a duplicate order | A retry pays the same invoice, it never orders twice |
| Customers open a ticket to restart a machine | Start, stop and reboot buttons on the service page |

## What the module does

<img src="images/features-en.png" alt="Automatic ordering; Power controls; Firewall rules; Renewal; Upgrades; Protected actions">

## From payment to a running GPU

<img src="images/flow-en.png" alt="Customer pays → Module orders → Invoice settled → GPU delivered">

## What is in the package

| Part | What it does |
| --- | --- |
| hitechcloud_gpu | Hosting module with lifecycle functions and product options |
| Client widget | Upstream details and service actions on the service page |
| hitechcloud-hostbill-core | Required core plugin: credentials, HTTP client, product import, cron sync |

## Install in three steps

1. Install and configure hitechcloud-hostbill-core
2. Unzip the module into the HostBill root and activate it
3. Add an App connection, then import the GPU products

```bash
unzip hitechcloud-hostbill-gpu-<version>.zip -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_gpu
# Settings > Apps > add connection
#   host: api.hitechcloud.vn
```

## Good to know

- **Core plugin required.** The module does not run without hitechcloud-hostbill-core
- **Terminate is a request.** Cancellation is sent upstream for end of period or immediately, and reported as a request

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-gpu-en.pdf)
