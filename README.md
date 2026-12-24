# pfSense • Domain filtering in a virtual LAN

This lab explores how DNS answers and firewall rules affect a client's ability to reach a site. The [implementation walkthrough](pfsense_fierwall_implementation.pdf) contains the original lab evidence.

## Traffic flow

```mermaid
flowchart LR
    C[LAN client] -->|Name lookup| D[pfSense DNS Resolver]
    C -->|Connection| F[LAN firewall rules]
    F -->|Allowed traffic| W[Destination]
```

## Verify the policy

Use a lab client and record its configured DNS server. Select one domain covered by the policy and one permitted domain as a control.

| Check | Evidence to collect |
| --- | --- |
| Resolve both names before the change | Baseline DNS answers and resolver address |
| Repeat after applying the policy and clearing cached answers | The restricted name follows the override while the control still resolves |
| Test a new connection | Record its destination, time and matching firewall log entry if logging is enabled |
| Revert the lab change | Confirm that the baseline returns |

If both names fail, check DNS reachability before attributing the failure to the policy. If a browser and a command-line lookup disagree, compare their DNS settings and caches.

A DNS override affects clients using that resolver. It cannot establish that every connection to a destination is blocked. Keep DNS results and firewall evidence separate when reporting the outcome.
