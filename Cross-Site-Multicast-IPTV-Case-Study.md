# Cross-Site Multicast IPTV over WireGuard and VXLAN

*An operational case study using two residential UniFi networks*

**Author (provisional pseudonym): LayerBridge Lab**

**Draft v0.2 — private review candidate, not yet published**

## Abstract

This case study examines the transport of multicast IPTV between two independently connected residential networks, using UniFi gateways, a WireGuard-based site-to-site SD-WAN, and a dedicated VXLAN Layer 2 overlay. The project investigated the networking requirements of a physical IPTV receiver. The principal challenges were encapsulation overhead, TCP connectivity for interactive services, and the persistence of the overlay across gateway lifecycle events.

Packet-level observations, controlled comparisons and functional testing established a working deployment. The receiver played live television, changed channels and accessed its interactive interface. A recovery test following a gateway reboot succeeded. The owner subsequently reported stable everyday use; continuous availability and packet-loss measurements are not yet available.

This is a de-identified, pseudonymous engineering account, not a provider-specific setup guide. The technologies are applicable to laboratory and authorized network-extension scenarios; compatibility and permission must be assessed separately for each service.

## 1. Problem and design objectives

A routed VPN was already available between the two sites. Basic IP connectivity, however, was not sufficient to establish the required behavior of the IPTV receiver. A television service may combine several traffic classes: multicast media, group-membership signaling, and unicast application sessions. Success with one class does not establish that the others work.

The objectives were to:

- preserve the existing residential networks and their normal Internet connectivity;
- confine the Layer 2 extension to a dedicated television segment rather than joining both household LANs;
- investigate both media delivery and application responsiveness;
- make the network recoverable and auditable without relying on continual manual intervention.

The deployment used standard UniFi SD-WAN capabilities [5] as the routed transport and an additional, locally managed overlay. No claim is made that the complete overlay is an officially supported UniFi feature.

## 2. Logical architecture

```mermaid
flowchart LR
    S["Service attachment"] --- BA
    subgraph A["Site A gateway"]
      BA["Dedicated TV bridge"] --- VA["VXLAN endpoint"]
    end
    subgraph B["Site B gateway"]
      VB["VXLAN endpoint"] --- BB["Dedicated TV bridge"]
    end
    VA <-->|"Ethernet overlay inside routed, encrypted WireGuard transport"| VB
    BB --- R["IPTV receiver"]
```

*Figure 1. Logical relationship between the gateway-hosted VXLAN endpoints and the routed transport. It is not a physical wiring diagram or production configuration.*

WireGuard provides an encrypted Layer 3 IP tunnel [6]. VXLAN carries Ethernet frames over an IP network [1]. These are complementary layers, not interchangeable VPN settings. The dedicated television bridge was extended across the sites while the ordinary LANs remained outside that bridge. The deployment used two UniFi gateways; exact models and migration details are withheld to reduce correlation risk.

## 3. Diagnostic methodology

### 3.1 Separate reachability from application behavior

Tests began by distinguishing the inter-site routed path, the Layer 2 overlay, and the receiver's application-level behavior. The diagnostic question was not simply whether the gateway could be reached, but which traffic was present at each observation point and what happened when it crossed the overlay.

IGMP group membership was relevant to the IPv4 multicast delivery path [2]. The interactive interface and other receiver features were evaluated independently, because functional live video did not imply functional TCP sessions.

### 3.2 Use paired observations

Packet captures were taken at multiple points in the path during the same test windows. A comparison showed a size-correlated pattern: some larger media packets observed on ingress were not observed on overlay egress, while smaller packets were present at both observation points. This was not a matched, end-to-end packet-loss measurement.

A controlled change to the effective overlay MTU allowed larger packets to appear at egress and restored live playback. Reversing the change reproduced the playback failure. Short functional tests, including channel changes, were successful after correction.

The controlled reversal supported the MTU diagnosis more strongly than a single connectivity test or an isolated packet capture. It did not establish the absence of fragmentation or packet loss throughout all subsequent operation. Exact production packet sizes, addressing and capture files are deliberately omitted.

### 3.3 Diagnose the interactive plane independently

In a later configuration, live television could play while receiver menu and programme-guide loading remained slow or incomplete. Captures showed TCP retransmission symptoms and a mismatch between observed segment sizes and the overlay's effective packet-size constraints.

The project investigated bidirectional TCP Maximum Segment Size (MSS) handling separately for IPv4 and IPv6. TCP MSS is an advertised limit affecting the data sent by the peer; it is not the same quantity as interface MTU [3, 4]. Attention to traffic direction and capture location was essential when interpreting SYN and SYN-ACK observations. MSS handling at connection establishment affects new TCP connections; it does not repair the UDP media path.

Rule counters and additional captures supported the intervention, without establishing the result of every handshake; the owner reported that the interactive interface was responsive following the changes. Some individual packet-level observations were not retained, so the record does not establish that every TCP handshake was modified as intended. No universal MTU or MSS values are proposed: the appropriate bounds depend on the actual transport and encapsulation.

## 4. Operational resilience

During gateway lifecycle events, the project observed that an overlay interface could remain present while losing membership in its intended bridge. The existence of an interface alone was therefore an inadequate health check.

The recovery approach used targeted, repeatable checks for expected overlay state, bridge membership and packet-size constraints. Local recovery tasks were designed to avoid unnecessary changes when the state was already correct. Configuration backups and rollback considerations were included in the private operational record.

A real reboot of the receiving-site gateway was followed by a successful recovery of the configuration tested at that time and a working receiver. This reboot did not include a later IPv6-related addition. Additional recovery logic was later checked in the non-destructive, already-present-interface scenario. Not every failure branch was deliberately induced, and persistence across all future firmware releases has not been demonstrated.

## 5. Evidence and limits

| Observation or test | Recorded outcome | Evidence boundary |
|---|---|---|
| Paired media captures and controlled MTU comparison | Playback failure reproduced and then corrected | Short capture and functional test windows |
| Receiver live television and channel changes | Successful | Functional observation, not a service-level guarantee |
| Interactive interface and programme guide | Responsive after later TCP-related changes | Owner observation supported by captures and counters |
| Receiving gateway reboot | Tested configuration recovered and television resumed | One recorded real reboot; not every later change was included |
| Recovery task with overlay already present | Completed successfully | Missing-overlay branch not deliberately tested |
| Subsequent everyday use | Stable according to the owner | No continuous uptime, jitter or loss dataset |

A functioning overlay should not be mistaken for a comprehensive security or failure-mode validation. The project did not independently verify every firewall interaction.

No claims are made about guaranteed performance, general compatibility, all receiver features, or first-of-its-kind status.

## 6. Suggested validation checklist

The following is a portable diagnostic checklist for an authorized lab or network-extension deployment. It is not a record that every row was performed in this case, and it does not prescribe provider-specific configuration.

| Layer or function | Observation to compare | When to investigate further |
|---|---|---|
| Routed transport | Reachability and route selection between permitted lab endpoints | Reachability is intermittent or the expected route is absent |
| Ethernet overlay | Expected bridge membership and endpoint state on both sides | An interface is up but not attached to its intended bridge |
| Multicast control | Group membership signals and associated authorized test traffic | Membership is observed without the corresponding media flow |
| Media delivery | Paired captures at the overlay boundary; compare size distributions | Larger packets are consistently absent at one observation point |
| Interactive services | TCP behavior, direction of MSS advertisement and response, across IPv4 and IPv6 where applicable | Repeated retransmission symptoms or incomplete loading |
| Functional outcome | Live test stream, group changes and application responsiveness | Success in one function hides a failure in another |
| Recovery | Compare intended and actual state after an authorized lab restart; retest functionality | Interfaces exist but the intended service has not recovered |

Use synthetic traffic and non-production addresses for independent replication. Change one variable at a time, keep a rollback, and distinguish positive observations from conclusions about the whole path. If testing could disrupt a working network, use an isolated lab instead.

## 7. Security and publication scope

Extending Layer 2 across sites changes the trust boundary. Broadcast, multicast and other Ethernet traffic may travel across it, so dedicated segmentation and a review of permitted flows are essential. Encryption of the transport does not replace access controls or endpoint security.

This write-up intentionally excludes production addresses, VLAN and overlay identifiers, endpoint hostnames, firewall rules, credentials, packet captures, recovery scripts and implementation commands. It does not disclose the service operator, either site's location or the specific hardware pairing. De-identification reduces but cannot eliminate correlation risk. Technical feasibility is distinct from authorization to extend any particular service.

## 8. Lessons learned

1. **Connectivity is not service validation.** Test media delivery and interactive application functions independently.
2. **Encapsulation overhead matters.** Diagnose packet-size issues at different points in the path rather than relying solely on tunnel status.
3. **Observe both directions and protocol families.** IPv4 success does not establish IPv6 success; capture location affects interpretation.
4. **Separate recovery from configuration.** Interface existence and correct bridge membership are different health signals.
5. **Keep a change history.** Controlled comparisons, rollback and careful evidence classification are more useful than isolated reports that something works.
6. **Measure claims.** Everyday stability is valuable operational evidence, but an availability percentage requires defined monitoring and a measurement period.

The principal contribution is the diagnostic method and the integration of existing networking technologies into an operational residential deployment, rather than a new protocol.

## References

[1] IETF, RFC 7348, *Virtual eXtensible Local Area Network (VXLAN)* — https://www.rfc-editor.org/rfc/rfc7348

[2] IETF, RFC 9776, *Internet Group Management Protocol, Version 3* (2025, supersedes RFC 3376) — https://www.rfc-editor.org/rfc/rfc9776

[3] IETF, RFC 6691, *TCP Options and Maximum Segment Size (MSS)* — https://www.rfc-editor.org/rfc/rfc6691

[4] IETF, RFC 9293, *Transmission Control Protocol (TCP)* — https://www.rfc-editor.org/rfc/rfc9293

[5] Ubiquiti, *UniFi Gateway – Setting Up SD-WAN with UniFi Site Manager and Fabrics* — https://help.ui.com/hc/en-us/articles/16750417515159-UniFi-Gateway-Setting-Up-SD-WAN-with-UniFi-Site-Manager-and-Fabrics

[6] WireGuard, *Protocol and Cryptography* — https://www.wireguard.com/protocol/

The case observations are drawn from a private technical project record and subsequent security audit. Those documents are not distributed with this case study, so the deployment-specific results are not independently reproducible from this article alone.
