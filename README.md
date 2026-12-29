# Azure Networking Lab (AZ-700 aligned): PowerShell, rebuildable and cost-controlled

A set of idempotent Azure PowerShell scripts that build, test and tear down a realistic Azure
networking environment from Azure Cloud Shell. I built it to practice for the Microsoft **AZ-700**
(Azure Network Engineer Associate) skills and to keep the cost of learning close to zero: every
expensive resource lives in its own resource group that can be deleted in one command.

> **Lab use only.** Several resources (VPN gateway, Application Gateway + WAF, Virtual WAN hub,
> Azure Firewall, load balancers) bill by the hour while they exist. Read the cost section and
> tear labs down when you finish.

## What it covers

Lab Name | Scripts | What it demonstrates | Tested |

Core hub-and-spoke | `Deploy-Foundation`, `Deploy-VNets`, `Deploy-VNet_Peering`, `Deploy-NSG`, `Deploy-RouteTables`, `Deploy-PrivateDNS` | VNets and subnets, hub-and-spoke peering, NSGs with explicit deny, UDRs ("next hop none" isolation), Private DNS zone with VNet links and auto-registration | Tested |

Test VMs and validation | `Deploy-TestVMs`, `Test-VnetLab`, `Run-OnVm` | Arm64 test VMs with no public IPs; automated allow/deny checks across peering, NSG and UDR; Network Watcher *Verify IP flow* and *Next hop* | Tested |

Load Balancer + Traffic Manager | `Deploy-LbTmLab`, `Test-LbTmLab` | Standard public LB, health probe, session persistence, inbound NAT, explicit outbound (SNAT) rule, Traffic Manager priority/weighted routing, scripted failover | Tested |

Application Gateway + WAF | `Deploy-WAF`, `Test-WafLab` | WAF_v2, OWASP managed rules plus a custom rule, multi-site listener, URL path-based routing, Azure DNS alias/CNAME records | Not Tested |

Site-to-site VPN | `Deploy-VPN` | Route-based VPN gateway, local network gateway, IKEv2 with an explicit IPsec policy, homelab as "on-premises" (strongSwan) | Not Tested |

Hybrid DNS | `Deploy-HybridDNS`, `Test-HybridDns` | DNS Private Resolver inbound/outbound endpoints and a forwarding ruleset between Azure and an on-prem DNS server | Not Tested |

Virtual WAN | `Deploy-VirtualWAN` | Virtual WAN, Standard hub, spoke connections | Not Tested |

Hub add-ons | `Deploy-AdvancedNetworking`, `Deploy-LoadBalancer`, `Deploy-TrafficManager` | Azure Firewall (Basic) and DNS Private Resolver in the hub; internal LB; Traffic Manager with external endpoints | Not Tested |

"Tested" means I deployed it in my own subscription and ran the matching test script. The rest are
written but not yet validated; I update this table as I run them.

## Design principles

- **Idempotent.** Every script checks what already exists and skips it, so a failed run is safe to repeat.
- **One config file.** Region, subscription name and resource group names live in `scripts/Lab-Config.ps1`.
  Early versions repeated them in every script, and a region mismatch between two scripts was the first bug I fixed.
- **Safety checks.** Scripts refuse to run in the wrong subscription; destructive scripts list what they will
  delete and ask for confirmation; scripts reject unknown parameters instead of silently ignoring them.
- **Separate resource groups per expensive lab**, isolated per resource groups for cleaner tear down.
- **No public IPs on test VMs.** Validation runs through Azure Run Command and Network Watcher.
- **Quota-aware.** The LB/Traffic Manager lab checks vCPU quota before it builds anything.

## Architecture (core lab)

```mermaid
graph TD
  HUB["HUB-VNET 10.0.0.0/16<br/>shared services"]
  PROD["PROD-VNET 10.10.0.0/16<br/>Web / DB subnets"]
  DEV["DEV-VNET 10.20.0.0/16<br/>App / Testing subnets"]
  DNS["Private DNS zone<br/>az.700.internal"]
  HUB <-->|peering| PROD
  HUB <-->|peering| DEV
  PROD -.-|"UDR next hop None<br/>(no PROD-DEV path)"| DEV
  DNS --- HUB
  DNS --- PROD
  DNS --- DEV
```

Load Balancer + Traffic Manager lab:

```mermaid
graph TD
  C[Client] -->|DNS query| TM["Traffic Manager<br/>priority routing"]
  TM -->|priority 1| FE["Public IP on LB frontend"]
  TM -->|priority 2| S2["vm-site2 public IP"]
  FE --> LB[Standard Load Balancer]
  LB --> V1[vm-lb1]
  LB --> V2[vm-lb2]
```

## Quick start (Azure Cloud Shell, PowerShell)

```powershell
git clone https://github.com/<your-user>/azure-az700-network-lab.git
cd azure-az700-network-lab/scripts
Get-AzContext                      # subscription name must match $SubscriptionName in Lab-Config.ps1

./Deploy-All.ps1                   # core lab: RG, VNets, peering, NSGs, private DNS, route tables, Traffic Manager
./Deploy-TestVMs.ps1 -Only vm-hub,vm-prod-web,vm-dev-test
./Test-VnetLab.ps1                 # PASS/FAIL matrix for peering, NSG, UDR and DNS

./Deploy-LbTmLab.ps1               # separate lab, 3 VMs
./Test-LbTmLab.ps1 -Scenario Basic
./Test-LbTmLab.ps1 -Scenario TmFailover
```

Settings you will likely change are at the top of `scripts/Lab-Config.ps1`: region, subscription name, VM size.

## Cost control

- `./Deploy-TestVMs.ps1 -Stop` deallocates the test VMs (stops compute billing and frees vCPU quota).
- `./Remove-ExpensiveResources.ps1` deletes only the hourly-billed labs and keeps the core lab.
- `./Cleanup.ps1` deletes every lab resource group after an explicit confirmation.
- Each script header states which resources bill hourly and how long they take to build.

## Problems I hit and how I solved them

These are real failures from building this against an Azure for Students subscription.

| Symptom | Cause | Fix |
|---|---|---|
| NSG, route table and LB deployments failed | Region typed separately in each script | Single `$Location`; dependent resources take the region from the VNet |
| `Trusted Launch` error on `Standard_B2pts_v2` | Newer Az versions default new VMs to Trusted Launch, which that size does not support | Explicit `-SecurityType Standard` |
| VM image rejected | `B2pts_v2` is an Arm64 size and needs an Arm64 image | Helper picks the image from the size name |
| Deployment blocked at 6 vCPUs | The *regional total* quota was lower than the per-family quota | Quota pre-check, per-VM sizes, `-Only` and `-Stop` to manage capacity |
| `Get-AzVMSize -Location` failed | Parameter removed from newer Az.Compute | Read vCPU counts from `Get-AzComputeResourceSku` |
| NIC creation: "parameter set cannot be resolved" | Mixed ID and object parameters on `New-AzNetworkInterface` | Use the `*Id` parameters consistently |
| `RulesOfSameLoadBalancerTypeUseSameBackendPortProtocolAndIPConfig` | A NIC cannot sit behind an LB rule and an inbound NAT rule on the same backend port without floating IP | NAT rules target backend port 443 |
| VMs came up with no web listeners | cloud-init finished "degraded" | Post-deploy verification through Run Command, plus a `-FixListeners` repair switch |
| Intended single-VM delete removed every VM | Old script copy silently ignored an unknown parameter | `[CmdletBinding()]` everywhere and a confirmation when no `-Only` is given |


## Repo layout

```
scripts/   all PowerShell scripts plus Lab-Config.ps1 (keep them in one folder)
docs/      homelab VPN and hybrid DNS setup, AZ-700 skills map
```

See [docs/az700-skills-map.md](docs/az700-skills-map.md) for how each lab maps to the exam skills outline.
