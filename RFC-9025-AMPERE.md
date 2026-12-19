# RFC 9025 — Adapter Margin Pruning & Economic Reboot Enforcement (AMPERE)

**Category:** Informational / Satire  
**Status:** Running Warm  
**Author:** ISP Procurement & Customer Care Joint Committee  
**Obsoletes:** Power Budget Arithmetic  
**Updates:** Reboot Resolution Protocol (RFC 9002)

---

## Notice

This document is satire inspired by historical humorous RFCs and does not describe real Internet standards, protocols, operational requirements, or engineering best practices. The electrical and optical figures in Sections 3 and 5 are real and should be treated as the actual engineering guidance. Only the procurement behaviour and the support script are satirical.

No manufacturer, ODM, model, brand, or ISP is identified in this document, and none should be inferred from its contents. Any resemblance to a specific product is the reader's own deduction.

---

## Abstract

This document defines the Adapter Margin Pruning & Economic Reboot Enforcement (AMPERE), a procurement practice in which the power adapter shipped with a customer's ONT or router is treated as a line item rather than a component.

Under AMPERE, a lower-amperage adapter is accepted for a device whose design calls for a higher one, because the difference is invisible on the purchase order. The resulting shortfall in power margin appears in the field as intermittent reboots, reduced WiFi output, and unexplained drops after warm afternoons. Each of these is classified as a customer restart and remedied under RFC 9002.

AMPERE ensures that:

- Power margin is removed from the bill of materials.
- Reboots are added to the support workflow.
- The adapter is the only part nobody photographs.
- Every reboot is billed to nobody.

---

## 1. Introduction

Every unit sold carries a margin. Every margin invites a cost review. Under AMPERE, the first line reviewed is the power adapter, because it is small, cheap, and rarely appears in a datasheet headline.

Customers are told the device is "WiFi 6" and "dual band" and "Gigabit ready." They are not told the adapter is rated at 1.5 A where a comparable unit ships with 2.5 A. This is not a technical decision. It is a line item.

A recurring reboot is not a random glitch. If the same ONT needs a restart every few days, the cause is one of three things:

- A power supply that cannot hold its voltage under load or heat.
- A flaky splice or connector producing a link fault that looks like a reboot.
- A box baking in a closed cupboard with no airflow.

AMPERE defines that all three are to be resolved by asking the customer to restart the device.

---

## 2. Terminology

**Adapter Amperage**  
The current rating printed on the power brick. Under AMPERE, it is a suggestion.

**Headroom**  
The difference between what the device needs and what the adapter can deliver. Assumed to be sufficient until a customer reboots.

**Brownout**  
A drop in supply voltage under load that causes the device to reset. Classified as a customer restart.

**Thermal Soak**  
The state a device reaches after several hours in a warm room with poor airflow. Often coincides with the customer's complaint.

**Reboot Recurrence**  
Repeated restarts of the same device. Treated as a customer habit, not as evidence.

**Adapter Economy**  
A procurement practice in which the power adapter is selected on price per unit.

---

## 3. Power Arithmetic

Power is voltage multiplied by current:

```text
P = V x I
```

A 12 V adapter rated at 1.5 A can supply:

```text
12 V x 1.5 A = 18 W
```

A 12 V adapter rated at 2.5 A can supply:

```text
12 V x 2.5 A = 30 W
```

The rated figure is a ceiling, not an operating point. Three things erode the margin between the device's needs and the adapter's output:

- Peak transient draw when radios transmit at full power.
- Output voltage sag as the adapter warms up and its capacitors age.
- Reduced output capacity at high ambient temperature.

A device whose label specifies 12 V 1.5 A is correctly served by a 1.5 A adapter. The offence described by this RFC is shipping a device designed around a higher current with a lower-current brick, then describing the resulting instability as the customer's problem.

The label on the device is the specification. Where the label and the packaging disagree, the label wins.

---

## 4. Symptoms and Likely Causes

Implementations SHOULD use the following table to route symptoms. AMPERE treats the table as optional, but customers will find it useful.

| Symptom | Likely Cause |
|---|---|
| Reboots every few days, worse in the afternoon | Thermal soak, adapter derating |
| Reboots during video calls or large downloads | Brownout under transient load |
| WiFi range drops after the device has been on for hours | Supply sag, thermal throttling |
| Link drops and reconnects without a device reboot | Optical fault: splice, dirty or bent connector |
| Reboot after every power cut | Adapter fault, no UPS, or both |
| Device hot to touch in a closed cupboard | Thermal design, not a customer fault |

AMPERE defines the "Optical fault" row as outside its scope. It is included so that a technician reading this RFC knows which rows are not theirs to close.

---

## 5. Mandatory Diagnostic Procedure

When a customer reports recurring reboots, the ISP MUST perform the following steps before requesting a reboot:

1. Record device uptime and the number of restarts in the last seven days.
2. Compare the adapter's output rating with the device label. Output voltage and polarity MUST match. Output current MUST be equal to or greater than the label value.
3. Measure DC voltage at the device's power jack under load. Acceptable tolerance is as stated on the device label; ±5% is commonly specified.
4. Record ambient room temperature and the device's surface temperature.
5. Read the receive optical power in dBm. The commonly quoted GPON ONT receive window is roughly −8 to −27 dBm. Consult the ONT and OLT datasheets for the exact range.
6. Swap the adapter for a known-good unit of matching voltage and polarity and rated current equal to or greater than the label value, then observe for a full thermal cycle.

Step 6 requires a second adapter. It is therefore marked OPTIONAL in most deployments.

**Caution:** Never substitute an adapter with a different output voltage or reversed polarity. A higher current rating is acceptable. A higher voltage is not.

---

## 6. Reboot Recurrence Threshold

If a device has restarted twice or more within seven days, the following applies:

- A reboot MUST NOT be requested as the resolution.
- The restart count MUST be recorded as evidence.
- Steps 1 to 5 of Section 5 MUST be performed.
- Closing the ticket under RFC 9002, Level 9, is PROHIBITED.

AMPERE acknowledges that the reboot count is the only piece of diagnostic data that is reliably collected. It is therefore the only piece of data that is reliably ignored.

---

## 7. Approved Field Responses

Implementations SHOULD support the following standard explanations:

> "Router ko restart kar dijiye, sab theek ho jayega."

> "Adapter toh laga hai, power kahan se kam hai?"

> "Label pe 1.5A likha hai, toh 1.5A sahi hai."

> "Adapter original hai, sir."

> "Garmi mein thoda restart hota hi hai."

> "Power supply hamare scope mein nahi hai."

> "Splice backend mein green dikh raha hai."

> "Router thaka hua hai, rest do."

Further power analysis OPTIONAL.

---

## 8. Escalation Handling

Customer:

> The router restarts every three or four days, always in the afternoon.

ISP:

> Please restart the router.

Customer:

> I have restarted it, and it happens again. The adapter is 1.5 A, and the box says 2.5 A.

ISP:

> Label pe 1.5A likha hai, toh 1.5A sahi hai.

Customer:

> The label on the device says 2.5 A.

ISP:

> Adapter original hai, sir.

Customer:

> Can you measure the voltage at the jack under load?

ISP:

> Power supply hamare scope mein nahi hai.

Customer:

> What about the optical power reading?

ISP:

> Splice backend mein green dikh raha hai.

Ticket closed after reboot.

---

## 9. Compliance Requirements

An ISP is considered AMPERE compliant if:

- The power adapter is selected on unit price.
- Adapter amperage is not checked against the device label.
- Reboot counts are not recorded.
- Room and device temperatures are not recorded.
- Voltage is not measured at the device under load.
- Optical receive power is not checked.
- Customers are asked to reboot again after the second reboot.
- Tickets are closed after a reboot without a root cause.
- The margin is removed and the reboots are added.

---

## 10. Relationship to Other RFCs

AMPERE builds upon and interoperates with:

- RFC 9002 — Reboot Resolution Protocol (RRP): AMPERE updates RRP by prohibiting ticket closure on recurrence.
- RFC 9004 — Integrated ONT Throughput Limitation Protocol (IOTLP): WiFi output on an under-supplied device is the same problem, measured differently.
- RFC 9012 — Router Fatigue Recovery Protocol (RFRP): RFRP SHOULD be invoked when a customer asks why a device is hot. It is not an answer.
- RFC 9013 — Backend Visibility Assurance Protocol (BVAP): the backend reports the device as online, which it is, between reboots.
- RFC 9014 — Customer Knowledge Inversion Protocol (CKIP): SHOULD be invoked when the customer reads the adapter label aloud.
- RFC 9015 — JUGAAD: SHOULD be invoked when the router is moved to a cooler spot and the problem is declared solved.

---

## 11. Security and Operational Considerations

Adapters running hot in closed cupboards are a fire-safety concern as well as a reliability concern. Under AMPERE, this is noted and not acted upon.

The following operational practices are RECOMMENDED:

- Do not cover adapters or stack them on top of other equipment.
- Keep the device in a ventilated location.
- Replace a failing adapter with the manufacturer's approved part or one of matching voltage, polarity, and equal or higher current rating.

These practices are outside the scope of this protocol.

---

## 12. IANA Considerations

The following operational status codes are hereby reserved. Codes 9024 to 9030 are already reserved by RFC 9024 and are not used here.

| Code | Meaning |
|---|---|
| 9031 | Adapter Under-Rated |
| 9032 | Reboot Recurrence Ignored |
| 9033 | Thermal Soak Unmeasured |
| 9034 | Margin Removed |
| 9035 | Cupboard Accepted As Ventilation |
| 9036 | Customer Asked To Restart |

---

## 13. Author's Address

Gagandeep Sapra  
Proud Self-Proclaimed Member of IOFF  
Temporary Human Occupancy Unit  
Node Location: Third Gola from Suraj  
Milky Way Transit Exchange  
127.0.0.1, ::1

X: @thebiggeek

Preferred Contact Method:  
Shout "Bhai WiFi nahi chal raha" toward nearest ONT.

---

## References

- RFC 1925 — The Twelve Networking Truths
- RFC 1149 — IP over Avian Carriers
- RFC 9002 — Reboot Resolution Protocol
- RFC 9004 — Integrated ONT Throughput Limitation Protocol
- RFC 9012 — Router Fatigue Recovery Protocol
- RFC 9014 — Customer Knowledge Inversion Protocol
- RFC 9015 — JUGAAD

---

End of Document

"Adapter kharab nahi hai, bas thoda kam hai."
