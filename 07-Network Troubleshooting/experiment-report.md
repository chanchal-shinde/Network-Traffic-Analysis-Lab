# Experiment 07 — Network Troubleshooting

## 1. Objective

To understand how to troubleshoot basic network connectivity problems by identifying physical connection failures and incorrect IP configuration using Cisco Packet Tracer.

## 2. Tools Used

- Cisco Packet Tracer
- PC2 and Server0
- Cisco 2960 switch
- Cisco 2811 router
- Ping command
- IP Configuration settings

## 3. Network Setup

The experiment used the existing Packet Tracer network topology.

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC2 | `192.168.10.11` | `255.255.255.0` |
| Server0 | `192.168.10.20` | `255.255.255.0` |
| Router gateway | `192.168.10.1` | `255.255.255.0` |

PC2 and Server0 were connected to the same switch and subnet. Connectivity was tested by pinging Server0 from PC2.

## 4. Experiment Procedure

### Scenario 1 — Physical Connectivity Failure

**Step 1: Establish baseline connectivity**

- Kept all network connections active.
- Opened the command prompt on PC2.
- Executed:

```bash
ping 192.168.10.20
```

**Observation:** PC2 successfully received all four replies from Server0, with 0% packet loss.

**Step 2: Introduce a physical connection fault**

- Deliberately disconnected the Ethernet cable connecting Server0 to the switch.
- Kept the IP configurations unchanged.

**Step 3: Test connectivity again**

Executed the same ping command from PC2:

```bash
ping 192.168.10.20
```

**Observation:** All four ping requests failed, resulting in 100% packet loss.

**Step 4: Diagnose the problem**

- Inspected the Packet Tracer topology and identified the disconnected Server0-to-switch link.
- Checked the IP configurations of PC2 and Server0.
- Confirmed that their IP addresses and subnet masks were still correctly configured.

**Diagnosis:** The failure was caused by a disconnected physical network link, not an incorrect IP configuration.

**Step 5: Apply the fix**

- Reconnected Server0 to an available switch port using an Ethernet connection.
- Tested connectivity again to confirm that communication was restored.

### Scenario 2 — Incorrect IP Configuration

**Step 1: Keep the physical connection active**

- Ensured that Server0 remained connected to the switch.
- Kept PC2's IP configuration unchanged.

**Step 2: Introduce an IP configuration fault**

Changed Server0's IP address from:

`192.168.10.20`

to:

`192.168.20.20`

The subnet mask remained:

`255.255.255.0`

PC2 continued to use `192.168.10.11` and attempted to reach the original Server0 address, `192.168.10.20`.

**Step 3: Test connectivity**

Executed:

```bash
ping 192.168.10.20
```

**Observation:** The ping requests failed, resulting in a timeout.

**Step 4: Diagnose the problem**

- Inspected the Packet Tracer topology and confirmed that the physical connection was active.
- Checked the IP configuration of PC2 and Server0.
- Identified that Server0 was configured with `192.168.20.20`, while PC2 was attempting to reach `192.168.10.20`.

**Diagnosis:** The failure was caused by an incorrect IP address configuration. Server0 was no longer using the IP address that PC2 was trying to reach.

**Step 5: Apply the fix**

- Restored Server0's original IP address to `192.168.10.20`.
- Kept the subnet mask as `255.255.255.0`.
- Repeated the ping test from PC2 to verify that connectivity was restored.

## 5. Results and Observations

| Test | Physical Connection | IP Configuration | Ping Result |
|---|---|---|---|
| Baseline | Connected | Correct | Successful |
| Scenario 1 | Disconnected | Correct | Failed |
| Scenario 2 | Connected | Incorrect | Failed |
| After correction | Connected | Restored to correct values | Verify successful ping |

Both faults produced a similar ping failure. However, their root causes were different.

- In Scenario 1, the physical communication path was interrupted.
- In Scenario 2, the server's IP address no longer matched the destination address being used by PC2.

This demonstrates why ping results alone are not enough to identify a network problem.

## 6. Troubleshooting Approach

The experiment followed this basic troubleshooting sequence:

1. Check the physical network connection.
2. Inspect the IP address and subnet mask of the devices.
3. Run a ping test to observe connectivity.
4. Identify the root cause using the collected evidence.
5. Correct the identified fault.
6. Repeat the connectivity test to verify the fix.

## 7. Conclusion

This experiment demonstrated two common network connectivity problems: physical link failure and incorrect IP address configuration.

Although both problems resulted in ping timeouts, inspecting the physical topology and device IP configurations helped distinguish their root causes.

The experiment reinforced the importance of troubleshooting systematically rather than relying only on ping output. A network administrator must inspect the relevant evidence, identify the actual cause, apply the appropriate correction and verify that communication has been restored.

**Key learning:** A failed ping indicates a connectivity problem, but further investigation is required to determine its cause.
