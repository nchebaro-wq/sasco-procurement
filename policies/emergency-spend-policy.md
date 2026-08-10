# Emergency Spend Policy

**Owner:** Nora Al-Qahtani (Procurement Manager)  
**Approved by:** VP Operations  
**Effective:** 2026-01-01  
**Review date:** 2027-01-01

---

## Purpose

This policy governs emergency parts and contractor spend required to restore pump uptime during active incidents. It is designed to eliminate approval delays that increase revenue loss.

---

## Approval Thresholds

| Amount | Approver | Method | Max response time |
|---|---|---|---|
| Up to SAR 3,000 | Ops Manager | Self-approve — log in ERP | Immediate |
| SAR 3,001–10,000 | Regional Manager | Slack approval card in `#sasco-procurement` | 30 min |
| SAR 10,001–50,000 | VP Operations | Slack + email | 2 hours |
| >SAR 50,000 | CFO | Email + formal PO | Next business day |

## Qualifying Conditions

Emergency spend is authorised (bypassing standard 3-quote requirement) when ALL of the following are true:

1. An active P1 incident is open (pump uptime SLA breach)
2. The part is on the **approved Gilbarco parts catalog**
3. Stock is confirmed available at a SASCO warehouse
4. The purchase is logged in ERP within 2 hours of approval

## What's Covered

- Approved spare parts from the [Gilbarco Parts Catalog](../parts-catalog/gilbarco-parts.md)
- Expedite / courier fees to deliver parts from warehouse to station
- Certified contractor call-out fees (Gilbarco-authorised technicians only)

## What's Not Covered

- New equipment (not replacement of like-for-like)
- Parts not on the approved catalog (standard PO process applies)
- Spend at stations where incident is P3 or lower severity

## Audit Trail Requirements

Every emergency spend approval must include in ERP:
- Incident reference (e.g. INC-2026-0847)
- Approver name + Slack timestamp
- Part SKU and quantity
- Warehouse release confirmation
- Actual repair completion time

---

## Example: Station 47 Pump Failure (Aug 2026)

| Item | Amount | Approver | Method |
|---|---|---|---|
| GIL-PRV-3400 × 1 | SAR 4,800 | Faisal Al-Otaibi (Regional Manager) | Slack `#sasco-procurement` |
| Expedite courier fee | SAR 600 | Included in above approval | — |
| **Total** | **SAR 5,400** | | |

This approval fell within the SAR 3,001–10,000 band, requiring Regional Manager approval via Slack. Approval was obtained within 14 minutes of request. Parts delivered to station within 38 minutes.
