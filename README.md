# terraform-hcloud-nat-gateway

> Hetzner has no managed NAT, so this module builds the box that does the job.

**Status:** 🚧 In development

## Overview

Terraform module that builds an egress NAT gateway on Hetzner Cloud, which has no managed NAT: a small server with IP forwarding and masquerading plus the private-network routes that point the subnets at it.

## Features

- Provisions a gateway server and enables `net.ipv4.ip_forward` plus an nftables masquerade rule through cloud-init
- Adds `hcloud_network_route` entries so the chosen private subnets default-route through the gateway
- Optional floating IP, so the egress address survives a rebuild of the gateway server
- Firewall rules that accept forwarded traffic only from the module's own subnets, never from the public side
- Outputs the public egress IP for downstream allow-lists

## Stack

Terraform + the hetznercloud/hcloud provider.

## Usage

```hcl
module "nat_gateway" {
  source = "github.com/moveeeax/terraform-hcloud-nat-gateway"

  name        = "prod-nat"
  location    = "nbg1"
  server_type = "cx22"

  network_id      = hcloud_network.main.id
  gateway_ip      = "10.0.0.10"
  routed_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  ssh_keys        = [hcloud_ssh_key.ops.id]

  use_floating_ip = true

  labels = {
    environment = "production"
    managed_by  = "terraform"
  }
}
```

## License

MIT
