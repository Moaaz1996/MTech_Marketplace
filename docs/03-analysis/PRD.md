# Product Requirements Document (PRD) — MTech Marketplace

| Version | Date | Author | Approved by | Status |
|---|---|---|---|---|
| 0.1 | 2026-12-31 | business-analyst | | Draft: waiting for the rules in the BRD to be confirmed |

## 1. Overview
Companies, schools and individuals in Riyadh use a different shop or technician for each computer need. MTech Marketplace gives
them one account, one request path and one responsible provider. See the [Idea Brief](../01-idea/idea-brief.md) and the
[BRD](BRD.md), which holds the rules (`RULE`) and edge cases (`EC`) used here.

## 2. Goals & non-goals
**Goals:** the three objectives in BRD section 2; every request visible in one place; prices, scope and warranty clear before
payment.

**Non-goals:** direct trade between users, native apps, other countries at launch, remote monitoring, loyalty points.

## 3. Users & roles
| Role | Description | Key permissions |
|---|---|---|
| Visitor | Not signed in | Browse the store, fixes and plans; use the AI guide |
| Individual | Verified personal account | Request, order, sell, pay, chat, rate, claim warranty |
| Company member | Person in a company account | Same for the company; approving and paying only if permitted |
| Company admin | Manages the company account | Members, permissions, plan, approvals, payments |
| Partner | Approved, registered company with one or more technicians | See and accept jobs, update them, see pay, manage technicians and subscription |
| Staff | The owner's own team, including technicians | Only what the owner permits; technicians see only their own jobs |
| Owner | Runs the platform | Everything, including settings and permissions |

## 4. Features
| Feature | Description | Priority | Related BR |
|---|---|---|---|
| F-01 | Accounts and companies | Must | BR-001 |
| F-02 | Service requests, fixes and chat | Must | BR-002, BR-003 |
| F-03 | Quotes and projects | Must | BR-004 |
| F-04 | Company plans | Must | BR-005 |
| F-05 | Store and item requests | Must | BR-006, BR-007 |
| F-06 | Buying from customers | Must | BR-008 |
| F-07 | Partners and jobs | Must | BR-009, BR-010 |
| F-08 | Payments, invoices and tax | Must | BR-013, BR-014 |
| F-09 | Delivery and shop handover | Must | BR-013 |
| F-10 | Warranty, returns and refunds | Must | BR-015 |
| F-11 | AI guide | Must | BR-012 |
| F-12 | Admin portal and reports | Must | BR-011, BR-018 |
| F-13 | Privacy, languages and notifications | Must | BR-016, BR-017 |

## 5. Functional requirements
| ID | Requirement | Feature | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|---|
| FR-001 | The system shall let a person register, verify a mobile number or email, sign in, recover access and sign out | F-01 | Must | BR-001, RULE-001 | Unverified users cannot send or buy |
| FR-002 | The system shall let a company register, invite and remove members, and set who may approve and pay | F-01 | Must | BR-001, RULE-002, RULE-003 | Last admin cannot leave |
| FR-003 | The system shall let customers send a service request with type, description, devices, photos, place and preferred time | F-02 | Must | BR-002, RULE-001, RULE-006 | Appears in the admin queue with the expected reply time |
| FR-004 | The system shall let customers buy a fix from a fixed list that shows price, scope, exclusions and warranty | F-02 | Must | BR-003, RULE-007 | All four shown before payment |
| FR-005 | The system shall let the owner accept, ask for information or decline a request with a reason | F-02 | Must | BR-002, RULE-005, RULE-006 | Partners see nothing before acceptance |
| FR-006 | The system shall provide chat on each request, with files, and record consent for each remote session | F-02 | Must | BR-003, RULE-013, RULE-014 | Card numbers are blocked |
| FR-007 | The system shall record agreement to start, extra-work approval, completion, and the customer's confirmation or problem report | F-02 | Must | BR-002, RULE-008, RULE-011, RULE-012 | No start without agreement |
| FR-008 | The system shall let the owner create quotes with lines, versions, expiry and payment stages, and let customers approve or decline them | F-03 | Must | BR-004, RULE-009, RULE-010 | Only the latest valid version can be approved |
| FR-009 | The system shall provide a "renew my lab" request that joins buying old devices, supplying new ones and installation | F-03 | Should | BR-004, RULE-037 | One request, with separate purchase and sale documents |
| FR-010 | The system shall let a company buy, renew, change and cancel a package or a per-device plan | F-04 | Must | BR-005, RULE-015, RULE-019 to RULE-022, RULE-077 | Renewal only with agreement |
| FR-011 | The system shall count plan use, show what is left, and price anything above the limits before it goes ahead | F-04 | Must | BR-005, RULE-016 to RULE-018 | Counter matches accepted requests |
| FR-012 | The system shall let a company keep a list of its devices with their service history | F-04 | Must | BR-005, RULE-077 | Each closed job appears on its device |
| FR-013 | The system shall let everyone search and filter store items by category, brand, price, condition and availability | F-05 | Must | BR-006, RULE-023, RULE-025 | Used items clearly marked |
| FR-014 | The system shall provide a cart and checkout with stock hold, full price and order confirmation, and allow corrections | F-05 | Must | BR-006, RULE-023, RULE-024, RULE-067 | Never sells more than the stock |
| FR-015 | The system shall let customers request an item that is not in the store and receive a quote | F-05 | Must | BR-007, RULE-027 | Not ordered before payment |
| FR-016 | The system shall let the owner manage items, stock, photos, conditions, prices and discounts in both languages | F-05 | Must | BR-006, RULE-025, RULE-028, RULE-075 | No publishing without Arabic text |
| FR-017 | The system shall let customers offer an item with category, details, condition, photos and expected price | F-06 | Must | BR-008, RULE-029, RULE-030 | Visible only to the seller and admin |
| FR-018 | The system shall support a first offer, inspection checklist, final offer, seller verification, signature and payment record | F-06 | Must | BR-008, RULE-031 to RULE-034 | No payment before all steps |
| FR-019 | The system shall record wiping, and move a bought item into stock only when wiping and testing are recorded | F-06 | Must | BR-008, RULE-035 | Blocked without a record |
| FR-020 | The system shall calculate the lowest safe price and block a lower one unless the owner records a reason | F-06 | Must | BR-008, RULE-036 | Matches the BRD examples |
| FR-021 | The system shall let partners apply with the required documents, and let the owner approve, decline, suspend or restore them | F-07 | Must | BR-009, RULE-038, RULE-078 | Expired documents block new work |
| FR-022 | The system shall manage the free month, partner subscription, reminders and non-payment | F-07 | Must | BR-009, RULE-020, RULE-039, RULE-047 | One free month per commercial registration |
| FR-023 | The system shall let the owner assign a job to a partner, publish it or do it themselves, and return unanswered jobs | F-07 | Must | BR-010, RULE-042, RULE-043, RULE-045, RULE-050 | Unanswered jobs return on time |
| FR-024 | The system shall show eligible partners a job market and give each job to the first who accepts | F-07 | Must | BR-010, RULE-044, RULE-046, RULE-079 | Exactly one winner |
| FR-025 | The system shall let the partner update a job, add notes and completion photos, and report problems | F-07 | Must | BR-010, RULE-008, RULE-046 | Customer sees each status |
| FR-026 | The system shall calculate the margin and partner pay, and record payouts and holds | F-07 | Must | BR-009, RULE-040, RULE-041, RULE-048, RULE-049, RULE-080 | SAR 200 job → partner SAR 170; SAR 2,000 job → SAR 1,750 |
| FR-027 | The system shall take payment by Apple Pay, cards, Tabby and Tamara, and let permitted people record cash | F-08 | Must | BR-013, RULE-052 to RULE-055 | One order for a repeated click |
| FR-028 | The system shall issue invoices and credit notes in Arabic, with English optional | F-08 | Must | BR-014, RULE-056, RULE-059 | Contains every required field |
| FR-029 | The system shall apply VAT from the registration date and alert the owner near the thresholds | F-08 | Must | BR-014, RULE-057, RULE-058, RULE-081 | No VAT before the date |
| FR-030 | The system shall offer delivery or shop handover for sales and purchases, with fees, areas, times and status | F-09 | Must | BR-013, RULE-023, RULE-026 | Late orders can be cancelled |
| FR-031 | The system shall create a warranty record for each product and service, and record the buyer's one-year agreement for used items | F-10 | Must | BR-015, RULE-060 to RULE-062 | Dates match the rules |
| FR-032 | The system shall let customers claim warranty and let the owner repair, replace, redo, refund or decline with a reason | F-10 | Must | BR-015, RULE-051, RULE-063 | Partner work returns to that partner |
| FR-033 | The system shall let customers cancel and return within the legal periods, and track each refund's deadline | F-10 | Must | BR-015, RULE-064 to RULE-068 | Refund within 14 days |
| FR-034 | The system shall provide an AI guide in both languages that answers from published information, opens the right form and passes the user to a person | F-11 | Must | BR-012, RULE-074 | Never promises an unpublished price |
| FR-035 | The system shall give the owner one queue of everything waiting for a decision, sorted by deadline | F-12 | Must | BR-011, RULE-006 | Overdue items on top |
| FR-036 | The system shall let the owner change every value marked as a setting, plus fixes, plans, working hours and areas | F-12 | Must | BR-011, RULE-004 | Change is logged and affects new records only |
| FR-037 | The system shall let the owner add staff and choose permissions, and shall keep a log of admin actions | F-12 | Must | BR-011, RULE-004, RULE-072 | Blocked without permission |
| FR-038 | The system shall report companies using the platform, income by source, partner costs, plan use, response times and ratings | F-12 | Must | BR-018 | Totals match invoices |
| FR-039 | The system shall let customers rate completed orders and services | F-12 | Must | BR-018, RULE-073 | One rating each |
| FR-040 | The system shall show a privacy notice, record consent, and handle requests to see, correct, export or delete personal data | F-13 | Must | BR-016, RULE-069, RULE-070 | Answered within 30 days |
| FR-041 | The system shall let the owner record a data incident with its 72-hour deadline | F-13 | Must | BR-016, RULE-071 | Countdown shown |
| FR-042 | The system shall let every user switch between Arabic (right to left) and English | F-13 | Must | BR-017, RULE-075, RULE-076 | Choice is remembered |
| FR-043 | The system shall notify users by email or SMS and inside the platform about each step that affects them | F-13 | Must | BR-017, RULE-069 | Service messages need no marketing consent |
| FR-044 | The system shall send the same notifications by WhatsApp to people who choose it | F-13 | Should | BR-017 | Can be switched off |
| FR-045 | The system shall keep country, currency, tax rate and language as data, not fixed values | F-13 | Should | BR-019 | A test country can be added without code changes |

## 6. Non-functional requirements
| ID | Category | Requirement (measurable) |
|---|---|---|
| NFR-001 | Performance | Main pages show their main content within 2.5 s on a 4G phone for 75% of visits. 95% of server responses under 500 ms at 100 users at once |
| NFR-002 | Availability | 99.5% a month, excluding announced maintenance |
| NFR-003 | Security | OWASP ASVS level 2. Two-step sign-in for the owner, staff and partners. Card data never touches our servers |
| NFR-004 | Privacy | Personal data encrypted in transit and at rest. Seller identification has extra access control. Hosting location follows the data protection rules in force |
| NFR-005 | Accessibility | WCAG 2.1 AA in both languages |
| NFR-006 | Localisation | All screens, messages and invoices in Arabic (right to left) and English, with no missing text |
| NFR-007 | Scalability | 10,000 accounts, 5,000 items and 1,000 requests a month without redesign |
| NFR-008 | Backup / recovery | At most 24 hours of data lost and 4 hours to recover. Restore tested before launch and every 6 months |
| NFR-009 | Browser / device support | Latest two versions of Chrome, Safari, Edge and Firefox. Screens from 360 px wide |
| NFR-010 | Audit | Admin and money actions kept for the period the accountant confirms, and not editable |
| NFR-011 | Cost | Monthly running cost estimated in phase 04, with a spending limit and alert on AI and messages |

## 7. User experience
- **Customer:** home with "Fix, Buy, Sell, Plans"; one "My activity" page for requests, orders, offers, payments and warranty.
- **Partner:** job market, my jobs, pay, subscription, documents.
- **Admin:** one queue, then requests, quotes, orders, stock, offers, partners, plans, money, reports and settings.
- **Always visible:** working hours, expected reply time and a way to reach a person.
- **Notifications:** received, accepted, quote ready, payment, visit booked, complete, refund, plan limit, renewal, new job.

## 8. Data & reporting
**Key records:** person, company, member, device, request, message, quote, job, partner, technician, subscription, plan, plan use,
item, stock, order, delivery, seller offer, inspection, wipe record, payment, payout, invoice, credit note, warranty, claim,
rating, consent, setting, action log.

**Reports:** the KPIs in BRD section 2, taxable sales over 12 months, stock age, profit per used item, partner performance,
overdue items.

## 9. Integrations
| System | Purpose | Direction | Notes |
|---|---|---|---|
| Card and Apple Pay provider | Payments and refunds | Both | Chosen in phase 04 |
| Tabby, Tamara | Instalments | Both | Written approval needed (BRD Q4) |
| Invoicing that supports the tax authority | Electronic invoices | Out | Chosen in phase 04 |
| SMS, email, WhatsApp | Notifications | Out | |
| AI provider | AI guide | Both | No identification or payment data is sent |
| Delivery company | Shipping | Both | May start by hand |

## 10. Release plan
Everything launches together, as the owner decided. Development is split into parts that are built and tested in order.

| Release | Scope (features) | Target date |
|---|---|---|
| Part 1 | F-01, F-13 basics, F-12 basics | After phase 04 |
| Part 2 | F-02, F-03, F-08 | After phase 04 |
| Part 3 | F-04, F-07 | After phase 04 |
| Part 4 | F-05, F-09, F-10 | After phase 04 |
| Part 5 | F-06, F-11, remaining reports | After phase 04 |
| Launch | All parts | Set after phase 04 |

## 11. Success metrics
BRD section 2. Also tracked: requests answered within the target time, repeat customers, average rating, warranty claims per 100
jobs, and partners who stay after the free month.

## 12. Risks & mitigations
| Risk | Mitigation |
|---|---|
| The full scope takes too long | Simplest useful form of each feature; "Should" items can wait |
| The owner becomes the bottleneck | One queue, reminders, staff permissions, automatic returns of unanswered jobs |
| Free repeat work under warranty | Written scope for every fix; partners cover their own work |
| Used items lose money | Lowest safe price, inspection, refusal rules |

The full risk register will be in `impact-analysis.md`.

## 13. Open questions
See BRD section 12. There are no others.
