# ALOY · Shipment tracking correction — interactive prototype

Click-through prototype for correcting a tracking number on orders that are already grouped into a shipment, inside ALOY (Palmstreet's internal ops console).

## What it demonstrates

- **Scope selection.** One tracking number belongs to one physical parcel, but a shipment can hold many orders. So the operator chooses what the change applies to: the entire shipment, this order only, or a hand-picked set of orders.
- **Split on partial change.** Changing tracking for a subset splits those orders into a new shipment; the untouched orders keep their original shipment and tracking.
- **Duplicate tracking.** If the new number already exists on another shipment, the flow offers to move the selected orders into that shipment instead of creating a second copy.
- **Address guard.** Orders (or a target shipment) with a different recipient / shipping address cannot be assigned to the same parcel — the update is blocked and nothing is written.
- **Reason + audit.** Every correction requires a reason and lands on a per-order timeline: who, when, action, before → after, and why.
- **Bulk.** Update or remove tracking for several selected orders straight from the order list.

## Pages

- `index.html` — **V3**, the main demo: order list, order detail, correction modal, audit timeline
- `v2.html` — same correction engine with a simpler list shell
- `v1.html` — the original design that was rejected: editing one order silently overwrites the whole shipment

## Data

Dummy orders, shipments and addresses only — no real seller data, no production calls. Nothing is persisted: refresh resets the demo, or use **Reset demo** at the bottom of the list.
