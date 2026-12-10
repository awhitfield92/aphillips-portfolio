# Inventory Chat - Cecil St 09/11/2026

Interviewee: Caro, accounts manager, 5 years?

Scan items for then put to the size - check items for the schedule. Make sure it’s all there. After scanning all items then put on shelf.

Separate areas for separate clients. They want to avoid a product that’s meant to be shot for Kmart but ends up on a Target set.

Predesignated zones (qr codes) What they think is best for designating zones.

Scan packages → scan items → put away on designated zones

Update where the products are for their designated zones (to be shot → shot)

Differentiate between packaging and e-comm (apparently there is some way to tell on the delivery labels, e.g. if they’re sent from overseas, from buyers.

Current problem: Where’s the chair? There’s a chair. Is that the chair? I don’t know. - No image reference, no location

Or they’re looking and they’re going through a box and the product they’re looking for isn’t there. Can take anywhere between 5-10 minutes to 30 minutes+.

Doesn’t delay the shoot. They get everything sorted and organise before a shoot.

User specific logging and auditing - nice to have. Not a blocker.

Furniture may be difficult to sort.

Props. Products can become a prop when they’re done shooting.

Labels or printouts to stick on products that have missing swing tags. - nice to have.

Context, impact and emotion.

The cost of the pain point. Consequences.

E.g. **Time**: how long does it take? **Impact**: Who does this delay? **Emotion**: Minor annoyance? Friction between teams?

# Summary

Caro (Accounts Manager, 5 years) highlighted that the warehouse is currently relying on fragmented manual systems (spreadsheets and physical sorting) to manage ~50 packages a day. The primary operational risk is client cross-contamination (e.g., Kmart products ending up on a Target set), while the biggest efficiency drains are visual identification ("Is this the right chair?") and a high volume of missing swing tags (30-40%).

The new mobile application must bridge the gap between inbound delivery scanning, zone-based storage and shoot-status tracking, which currently lacks a unified digital workflow.

## Identified Pain Points & Workarounds

1. **The "Blind Search" Inefficiency**
    - **The Problem:** Staff spend 5 to 30+ minutes looking for specific items in boxes because they lack visual references and precise location tracking.
    - **The Impact:** While it doesn't delay the shoots (because they front-load the prep work), it is a massive drain on warehouse labor efficiency.
    - **Current State:** Staff rely on memory, spreadsheets, or physical hunting to match a text description to a physical item.
2. **The Missing Tag Bottleneck (High Frequency)**
    - **The Problem:** 30–40% of items arrive without swing tags, and this number is increasing.
    - **The Workaround:** Users set the physical item aside, leave their mobile scanning device, and manually enter the item into a separate web application.
    - **The Insight:** Caro listed "printable labels" as a *nice-to-have*, but given that this impacts nearly half of all inventory and breaks the mobile workflow, solving this is actually a high-priority operational requirement.
3. **Client Cross-Contamination Risk**
    - **The Problem:** Mixing up items from different clients (e.g., Kmart vs. Target) is a major risk that they currently manage through physical separation alone.
    - **The Opportunity:** The system needs to create digital guardrails to support their physical predesignated zones (potentially using the QR codes or a manual input).

## **Actionable "How Might We" Statements**

| **Core Theme** | **Raw Observation** | **Actionable HMW Statement** | **Notes** |
| --- | --- | --- | --- |
| **Identification** | Where’s the chair? Is that the chair? I don’t know. - No image reference, no location. | **How might we** provide immediate visual confirmation and exact zone locations on the web application so users can find items in under 60 seconds? |  |
| **Organization** | Predesignated zones. What they think is best... separate areas for separate clients. | **How might we** use physical zones to ensure a Kmart item can never be accidentally digitally checked into a Target zone and to locate products whereabouts? |  |
| **Status Tracking** | The to be shot and shot does not exist... they use a spreadsheet. | **How might we** allow users to update an item's status (To Be Shot → Shot) with a single scan or tap on their mobile device? |  |
| **Missing Tags** | 30-40% [missing tags]. Set aside and then manually entered into the web application. | **How might we** allow users to handle missing swing tags directly within the mobile app workflow without forcing them to switch to a desktop web app? | Until we make the mobile app a 2 way system, this will have to be lower priority even though it’s high impact. There is a workaround for this. |