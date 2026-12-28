# RFC 9026 — Bottle-Organised Termination & Adhesive Lashing (BOTAL)

![Strip 1: BOTAL always delivers](comics/rfc-9026-botal-strip-1.png)

*BOTAL always delivers. Jahan ISP, wahan Botal.*

**Category:** Informational / Satire  
**Status:** Sealed With Tape  
**Author:** ISP Field Operations & Procurement Joint Committee  
**Obsoletes:** Splice Enclosure Standards  
**Updates:** Jugaad Universal Gateway Adjustment & Adaptation Directive (RFC 9015)

---

## Notice

This document is satire inspired by historical humorous RFCs and does not describe real Internet standards, protocols, operational requirements, or engineering best practices.

The fibre figures in Section 3 are real and should be used as actual engineering guidance. Only the procurement decisions, the meetings, and the approved responses are satirical. The meetings are real. The tape was not satirical.

No operator, manufacturer, product, beverage, or individual is identified in this document, and none should be inferred from its contents. Any resemblance to a specific rooftop is the reader's own deduction.

---

## Abstract

This document defines the Bottle-Organised Termination & Adhesive Lashing (BOTAL), a field practice in which a fibre splice is protected by whatever container is nearest to hand, most commonly an empty beverage bottle, and secured to a railing with adhesive tape.

BOTAL was developed after a field team attended a rooftop fibre fault without a splice enclosure, splice tray, or heat-shrink sleeve in its kit. The team adapted. The adaptation is documented here, because the Committee has been asked by the public to document it and would rather document it than fix it.

Under BOTAL:

- The splice is protected by a bottle.
- The bottle is secured by tape.
- The tape is blue, for identification purposes.
- The fault is closed when the link comes up, and the splice is not inspected again until the next fault.

---

## 1. Introduction

A fibre splice is a joined point in an optical cable. It is fragile in a specific way: the glass is thinner than a human hair, and it is ruined by three things, namely bending past its minimum radius, moisture, and ultraviolet light.

A splice enclosure exists to stop all three. It is a sealed box with a tray to hold the fibres at a safe bend radius and a seal to keep the rain out.

The rooftop in question had none of these. The team had a bottle, a green cap, two cables, and a roll of blue tape. The Committee has determined that this is a supply chain issue and not a competence issue, because the competence was on the rooftop and the supply chain was in an office with a plant on the desk.

---

## 2. Terminology

**Splice Enclosure**
A sealed container that holds a fibre splice at a safe bend radius and keeps out water and light. Under BOTAL, it is an aspiration.

**Improvised Enclosure**
Any container that is not a splice enclosure but can be made to hold a splice. A bottle qualifies. A shoebox qualifies. A customer's cupboard has been submitted and is under review.

**Bend Radius**
The smallest radius a fibre can be curved to without damage. Going past it increases loss or breaks the fibre outright. Under BOTAL, a bend is a "shape."

**Splice Loss**
The light lost at a joint, measured in dB. Under BOTAL, it is "whatever the link says."

**Tape Retention**
The degree to which an enclosure stays on a railing after a monsoon. Measured in monsoons.

---

## 3. Fibre Arithmetic

A well-made fusion splice typically adds well under 0.1 dB of loss. A bare splice, exposed to rain and sunlight and dragged over a railing, can add far more, and can fail outright.

Two rules are used by the field:

- Do not bend single-mode fibre tighter than its specified minimum bend radius. A figure around 30 mm is common for standard single-mode fibre. Check the cable datasheet for the exact value.
- Protect the splice from water and UV. Sealed enclosures are rated for this. A bottle is rated for holding water, which is the opposite of what it needs to do.

The bottle in the field photograph has a cable entering it at a sharp angle, with the cable exiting at a second sharp angle at the cap. The Committee has measured the angles. The measurements were taken with a protractor from the Committee's own stationery budget.

The label on a splice enclosure is its specification. A beverage label is not a specification. It is a label.

---

## 4. Symptoms and Likely Causes

Implementations SHOULD use the following table to route symptoms. BOTAL treats the table as optional. Customers will find it useful. The Committee will find it a threat.

| Symptom | Likely Cause |
|---|---|
| Link down after rain | Moisture in the improvised enclosure |
| Link flapping in afternoon sun | UV degradation of tape and cable jacket |
| Intermittent loss over several days | Bend below minimum radius at the cap |
| Enclosure found on the ground after wind | Tape retention failure |
| Link restored, then lost again next week | Splice not protected, fault closed anyway |

BOTAL defines the "Splice not protected" row as a feature. It means the fault was closed on time, which is the only measurement that appears in the dashboard.

---

## 5. Mandatory Field Procedure

When a fibre fault is attended, the ISP MUST perform the following steps before closing the ticket:

1. Confirm the splice enclosure in the field kit is present, sealed, and rated for outdoor use.
2. If the kit has no enclosure, record the absence in the ticket notes, under a field labelled "Notes."
3. If an improvised enclosure is used, record its type and the tape used.
4. Measure the splice loss with an optical power meter, and record the reading in dB.
5. Check that no fibre is bent below its minimum radius at any point in the enclosure.
6. Record the ambient conditions and the expected weather for the following week.
7. Schedule a return visit to replace the improvised enclosure with a proper one, if the reading is within specification.

Step 7 is marked OPTIONAL in most deployments. The return visit is not in the budget. The budget is in a meeting.

**Caution:** Do not bend a fibre to make a bottle fit. The bottle is not the specification. The bottle has no idea what a bend radius is.

---

## 6. Approved Field Responses

Implementations SHOULD support the following standard explanations. They were workshopped for ninety minutes in a room with a whiteboard that said "Field Excellence."

> "Splice box nahi tha, sir. Bottle se kaam chal gaya."

> "Link up hai, toh splice theek hai."

> "Tape se sab secure hai."

> "Ye temporary hai, permanent box next quarter mein aayega."

> "Dhoop aur barish ki zimmedari customer ki hai."

> "Team ne jugaad kiya, sir. Ye hamara culture hai."

> "Ticket close kar rahe hain, link chal raha hai."

Further technical analysis OPTIONAL.

---

## 7. Escalation Handling

**Minutes of the Post-Incident Review, Tuesday, 11:00, Room With the Plant**

*Present: Field Lead, Procurement Lead, Customer Experience Lead, and a Technician who was asked to attend, to make the room feel more inclusive.*

*Agenda item 1: "Rooftop splice without enclosure."*

*The Procurement Lead said the splice box was "not in the approved kit list," which was true, because the approved kit list was a document from before the kit existed. The Customer Experience Lead said the photograph "has gone viral in a positive way." The Field Lead said the team had "shown great initiative." The Technician asked where the enclosure was. The meeting was adjourned for a stakeholder alignment call, which was scheduled for next quarter.*

*Action item: Field team to be thanked for their initiative. Owner: Field team.*

Following the review, the following exchange was recorded from a customer ticket, unedited, because nobody thought to edit it:

Customer:

> The splice on my rooftop is inside a plastic bottle, taped to the railing.

ISP:

> Splice box nahi tha, sir. Bottle se kaam chal gaya.

Customer:

> Is it waterproof?

ISP:

> Link up hai, toh splice theek hai.

Customer:

> What happens when it rains?

ISP:

> Tape se sab secure hai.

Customer:

> What is the bend radius at the cap?

ISP:

> Ye temporary hai, permanent box next quarter mein aayega.

Ticket closed. Link is up. Customer satisfaction survey sent. The survey asked, "How likely are you to recommend us to a friend?" The customer replied with a photograph. The survey was closed as "No response."

---

## 8. Compliance Requirements

An ISP is considered BOTAL compliant if:

- Splice enclosures are not in the field kit.
- Improvised enclosures are described as "initiative."
- Bend radius is not checked, because the bottle has a curve and the curve is considered to be the design.
- Splice loss is not measured, or is measured and not recorded.
- The approved kit list is maintained by a document that predates the kit.
- The temporary enclosure is still in use after the permanent one "arrives next quarter."
- A photograph of the setup is shared publicly by a third party, and the response is to commission a second photograph of the same bottle, for internal review.

---

## 9. Relationship to Other RFCs

BOTAL builds upon and interoperates with:

- RFC 9015 — JUGAAD: BOTAL is JUGAAD applied to optical fibre. Temporary becomes permanent, and the permanent becomes a slide.
- RFC 9002 — Reboot Resolution Protocol: SHOULD be invoked when the link drops, and the customer is asked to restart the router. The router is not the problem. The router is also not the splice. The router is simply the only device the customer can reach.
- RFC 9013 — Backend Visibility Assurance Protocol: the backend shows the link as up, which it is, until the next rain.
- RFC 9014 — Customer Knowledge Inversion Protocol: SHOULD be invoked when the customer asks what a bend radius is.
- RFC 9024 — Fibre Infrastructure Destruction & Subscriber Disconnection Protocol (FIDS-DP): the same team, a different rooftop, and the same answer.
- RFC 9025 — Adapter Margin Pruning & Economic Reboot Enforcement (AMPERE): the same procurement logic, applied to a different box.

---

## 10. Security and Operational Considerations

An exposed splice is a safety and reliability concern. Fibre fragments are sharp, and a broken fibre in an open bottle is a hazard for anyone who handles the enclosure later. A bottle on a railing is also a trip hazard for anyone who uses the balcony.

The following practices are RECOMMENDED:

- Use a sealed enclosure rated for outdoor use.
- Keep the splice at or above the minimum bend radius.
- Remove the enclosure from public view once it has been replaced.
- Do not leave fibre fragments in beverage containers. Dispose of them in a sharps container.

These practices are outside the scope of this protocol. They are also outside the kit, which is the more important constraint.

---

## 11. IANA Considerations

The following operational status codes are hereby reserved. Codes 9031 to 9036 are reserved by RFC 9025 and are not used here.

| Code | Meaning |
|---|---|
| 9037 | Improvised Enclosure Deployed |
| 9038 | Splice Box Not In Kit |
| 9039 | Bend Radius Unchecked |
| 9040 | Temporary Enclosure Made Permanent |
| 9041 | Link Up, Splice Unprotected |
| 9042 | Initiative Commended |

---

## Author's Address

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
- RFC 9013 — Backend Visibility Assurance Protocol
- RFC 9014 — Customer Knowledge Inversion Protocol
- RFC 9015 — JUGAAD
- RFC 9024 — Fibre Infrastructure Destruction & Subscriber Disconnection Protocol
- RFC 9025 — Adapter Margin Pruning & Economic Reboot Enforcement

---

End of Document

"Link up hai, toh splice theek hai."
