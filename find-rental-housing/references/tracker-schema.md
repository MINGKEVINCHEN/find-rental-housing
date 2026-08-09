# US rental contact tracker

Adapt the schema to the user's needs and local market. Suggested fields:

1. City, state, ZIP code, and neighborhood
2. Property and address
3. Unit or listing identifier
4. Listing and official-property URLs
5. Date checked
6. Availability and move-in date
7. Monthly base rent
8. Mandatory recurring costs
9. Estimated total recurring cost
10. Deposit, commission, and other move-in costs
11. Size and measurement unit
12. Lease term and furnishings
13. Requirement result and missing evidence
14. Verified contact details and supported channels
15. US property time zone and office hours
16. Contact status, last action, and next follow-up
17. Tour type, platform, and confirmed time in both time zones
18. Representative identity evidence
19. Video-tour status, exact-unit/model-unit distinction, and recording link if approved
20. Source-backed notes and conflicts

Suggested contact statuses: `Not contacted`, `Draft ready`, `Inquiry sent`, `Replied`, `Identity needs review`, `Representative verified`, `Follow-up sent`, `Tour requested`, `Recorded tour received`, `Live tour scheduled`, `Unavailable`, and `Complete`.

Treat the workflow as `Complete` only when representative verification and a recorded or scheduled live tour are both documented.

Do not add application, document, fee, deposit, payment, or lease-execution tracking unless the user explicitly expands the scope. Retain unavailable properties and prior interactions. Before outreach, check for the same property, unit, contact, and recent message to prevent duplicates. Preserve existing workbook or database structure unless the user authorizes a redesign.
