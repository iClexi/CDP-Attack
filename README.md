**English** &nbsp; / &nbsp; [Español](README.es.md)

<h1 align="center">CDP at the access edge</h1>

Which interfaces actually need neighbor discovery? Compare the expected device inventory with the ports where discovery is enabled.

I reviewed the screenshots included in this lab. The observations refer to the original material. The December 27, 2026 review involved no live network traffic.

## 1. Check the scope of the change

The console shows `int g0/1` followed by `no cdp enable` in interface mode. I recorded the port alongside the command to distinguish this check from the switch-wide one.

![Check the scope of the change](images/cdp_disabled_interface.png)

## 2. Read the neighbor check

The next capture shows a global change. Running `show cdp neighbors` returns `% CDP is not enabled`. This explains the missing table in this check. Registration of a phone on a port that should have a neighbor still needs a separate test.

![Read the neighbor check](images/cdp_disabled_global.png)

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- |
| Port role | | | |
| Expected neighbor | | | |
| Last valid entry | | | |
| Control plane load | | | |

Some desk phones rely on discovery for voice settings. Check that a known phone still registers before approving a change.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide/c-configure-cdp.pdf#page=5)

---

[MIT](LICENSE) for original contributions by Michael Robles. Third-party code, brands and assets retain their own terms.
