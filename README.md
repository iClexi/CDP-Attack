**English** &nbsp; / &nbsp; [Español](README.es.md)

# CDP on Cisco IOSvL2 · Neighbors, CPU load and mitigation

The five-second CPU reading on SW-1 went from 2% to 38%. I compared both screenshots with the neighbor table and reviewed the switch-wide and per-interface CDP settings separately.

> This lab ran on an isolated virtual network. Screenshots and results come from the original session. Identifying details have been omitted from the affected examples.

## Lab objective

The main objective was to observe how the incident affected the switch, particularly the following conditions.

- Increased CPU utilization.
- A large number of false CDP neighbors.
- Resources used to process CDP packets.
- Possible degradation in device performance.

The verification phase focused on which ports needed neighbor discovery and what information should remain visible after the change.

## Lab topology

The GNS3 topology includes a Kali Linux machine, a Cisco IOSvL2 switch and a client PC.

The diagram also shows R-1 as the gateway. These are the connections in the lab.

```text
          R-1 (F0/0)
              |
            SW-1
             / \
    Gi0/1   /   \   Gi0/2
           /     \
   Kali Linux    PC1
```

| Device | Interface | Role |
| --- | --- | --- |
| R-1 | F0/0 | Network gateway |
| SW-1 | e1 / Gi0/1 | Port connected to Kali |
| SW-1 | e2 / Gi0/2 | Port connected to PC1 |
| Kali Linux | eth0 | Test host |
| PC1 | eth0 | LAN workstation |

> GNS3 can label the interfaces `e0`, `e1` or `e2`. Inside IOSvL2 they can appear as `GigabitEthernet0/0`, `GigabitEthernet0/1` or `GigabitEthernet0/2`. Check the actual interface name with `show ip interface brief`.

## Preparing the lab

### 1. Check CDP on the switch

The first query shows known neighbors. The other two let you inspect protocol counters and the interfaces that participate in discovery.

```cisco
enable
show cdp neighbors
show cdp traffic
show cdp interface
```

| Query | What to compare between readings |
| --- | --- |
| `show cdp neighbors` | Device ID, local port, hold time and remote port. |
| `show cdp traffic` | CDP traffic counters over the same interval. |
| `show cdp interface` | Ports where a neighbor is expected. |

### 2. Check the CPU before the test

```cisco
show processes cpu sorted
```

This screenshot shows the initial state of the switch before the high volume of CDP traffic.

![Initial SW-1 CPU readings of 2%, 1% and 4%](images/cpu_before.png)

The first line summarizes switch utilization. The rows below it list individual processes. A process row and the total utilization of the switch measure different things.

## Observed impact

### 3. CPU usage during the incident

I repeated the same query on the same device to compare matching time windows.

```cisco
show processes cpu sorted
```

![SW-1 CPU during the test, with readings of 38%, 16% and 7%](images/cpu_after.png)

| Console window | Before | During the test | Difference |
| --- | --- | --- | --- |
| Five seconds | 2% | 38% | +36 percentage points |
| One minute | 1% | 16% | +15 percentage points |
| Five minutes | 4% | 7% | +3 percentage points |

The largest difference appears in the shortest window. The five-minute readings help distinguish a short increase from sustained load. Two screenshots cannot establish the duration of the peak.

### 4. Inspect the CDP neighbors

```cisco
show cdp neighbors
```

The table showed several device identities on the same local port. I compared the local interface column with the SW-1 link in the topology. Personal identifiers from the original rows are omitted here.

### 5. Distinguish table entries from physical devices

A row represents information learned by the protocol. Comparing the entries with the links in the diagram reveals a discrepancy. The number of rows does not give the physical device count.

| Field | Interpretation in this lab |
| --- | --- |
| `Device ID` | Advertised identity to compare with the approved inventory. |
| `Local Intrfce` | SW-1 port on which the advertisement arrived. |
| `Holdtme` | Remaining hold time at the time of the query. |
| `Port ID` | Port reported by the neighbor. |

## Countermeasures applied

The lab used two approaches to mitigate a CDP denial-of-service incident.

### 6. Disable CDP globally

CDP can be disabled across the switch when discovery is not required.

```cisco
configure terminal
no cdp run
end
```

Verification query on the SW-1 console.

```cisco
show cdp neighbors
```

Recorded response.

```text
% CDP is not enabled
```

![Neighbor query after disabling CDP globally](images/cdp_disabled_global.png)

The console confirms that the protocol is disabled. With CDP running and no known neighbors, the query would return an empty table instead of this message.

### 7. Disable CDP on one interface

If discovery is needed on some links but not on user-facing or untrusted ports, it can be disabled only on the affected interface.

The second configuration is an alternative to the first. To observe its selective effect, the protocol must remain enabled elsewhere on the switch.

```cisco
configure terminal
interface gigabitEthernet0/1
no cdp enable
end
```

![Selection of Gi0/1 and disabling CDP on that interface](images/cdp_disabled_interface.png)

This is more selective because it leaves CDP enabled on other ports where it may help with management or diagnostics.

## Post-mitigation verification

### 8. Preserve the original measurement

The notes include these two reset commands. They discard the table or reset counters. Save the earlier output and timestamp before using them in the lab. Neither configuration screenshot shows a reset.

```cisco
clear cdp table
clear cdp counters
```

### 9. Compare subsequent readings

```cisco
show cdp neighbors
show cdp traffic
show processes cpu sorted
```

With the interface-specific setting, the user port should stop learning unexpected neighbors while links using CDP remain visible. The global setting produces the protocol-disabled message.

| Check | Available evidence | Remaining measurement |
| --- | --- | --- |
| CPU | Readings before and during the incident. | Measure the same windows after the change. |
| Global configuration | Output of `show cdp neighbors`. | Confirm which services require discovery. |
| Interface configuration | `no cdp enable` on Gi0/1. | Compare the other ports with the expected inventory. |

## Conclusion

This lab shows why Layer 2 discovery protocols, while useful for management and troubleshooting, can pose a risk when left enabled on untrusted interfaces.

The screenshots establish the scope of each change and the initial CPU difference. A later CPU measurement is still needed to quantify recovery.

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- | --- |
| Port role | | | |
| Expected neighbor | | | |
| Last valid entry | | | |
| Control plane load | | | |

Some desk phones rely on discovery for voice settings. Check that a known phone still registers before approving a change.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide/c-configure-cdp.pdf#page=5)

---

[MIT license](LICENSE)
