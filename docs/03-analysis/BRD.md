# Business Requirements Document (BRD) — MTech Marketplace

| Version | Date | Author | Approved by | Status |
|---|---|---|---|---|
| 0.1 | 2026-12-31 | business-analyst | | Draft: rules in section 6 waiting for the owner's confirmation |

## 1. Purpose & background
MTech Marketplace is one place where companies, schools and individuals can fix, maintain, buy, sell and renew their
computer equipment. The owner manages every deal: users never trade with each other.

This document turns the approved [Idea Brief](../01-idea/idea-brief.md) and [market research](../02-research/market-research.md)
into business requirements and rules. What the software must do is in the [PRD](PRD.md).

**How to read the "Basis" column**

| Basis | Meaning |
|---|---|
| Owner | Decided by the owner |
| Law | From the Consumer Protection Law, tax or data protection sources in section 13. Research, not legal advice |
| Proposed | Our suggestion. It becomes a rule when the owner approves this phase |

Amounts, limits and times marked **setting** can be changed later in the admin portal without new development.

## 2. Business objectives
| ID | Objective | KPI | Target |
|---|---|---|---|
| OBJ-01 | Companies use the platform to get services | Companies with at least one accepted request, order or plan | 50 within 6 months of launch |
| OBJ-02 | The platform earns income | Total monthly income | At least SAR 5,000 during the first 6 months |
| OBJ-03 | Paid support works | Monthly income from paid fixes | SAR 500 during the first 6 months |

Income means amounts received excluding VAT and refunds. Partners' share of a job is a cost, and is reported separately.

## 3. Stakeholders
| Stakeholder | Role | Interest / responsibility | RACI |
|---|---|---|---|
| Owner | Runs the platform | Accepts requests, sets prices, routes jobs, approves each phase | A |
| Staff (added later) | Help run the platform | Do the tasks the owner permits | R |
| Individual customers | Buy, sell, request services | Clear price, warranty, privacy | I |
| Companies and schools | Buy, sell, request services, hold plans | One provider, proper invoice, usage they can see | C |
| Partners | Deliver routed jobs | Steady work, clear pay | C |
| Accountant and lawyer | Advisers | Confirm the points in section 12 | C |
| Payment, instalment and delivery providers | Suppliers | Take payments and deliver | C |

## 4. Scope
**In scope (one launch):** customer portal, admin portal, partner portal, service requests, paid fixes through chat, project
quotes, company plans, online store, item requests, buying from customers, partner subscriptions, job assignment and job
market, AI guide, payments, invoices, warranty records, returns, privacy tools, Arabic and English.

**Out of scope:** operating outside Saudi Arabia, users or partners selling to each other or directly to customers, native
mobile apps, remote monitoring of company devices, loyalty points, software codes and gift cards.

## 5. Business requirements
| ID | Requirement | Rationale | Priority (MoSCoW) | Source |
|---|---|---|---|---|
| BR-001 | Individuals and companies must have free accounts, and a company account must support several people | One place for every need | Must | Idea Brief §4, §6 |
| BR-002 | Customers must be able to request a service, and the owner must accept it before any work or routing | Main goal of the platform | Must | Idea Brief §4 |
| BR-003 | Customers must be able to buy a fix from a fixed list and get help through chat | Paid support income (OBJ-03) | Must | Idea Brief §4, Research §2 |
| BR-004 | Projects must be handled by quote, including a full lab renewal | Schools and companies need one offer | Must | Idea Brief §1, §6 |
| BR-005 | Companies must be able to hold an optional plan with limits and see what they have used | About four plans reach most of OBJ-02 | Must | Idea Brief §6, Research §7 |
| BR-006 | The platform must sell computer equipment, parts and accessories, new and used | Approved scope | Must | Idea Brief §4 |
| BR-007 | Customers must be able to request an item that is not in the store | Avoids holding much stock | Must | Idea Brief §4 |
| BR-008 | Customers must be able to offer anything computer-related for the owner to buy | Approved scope | Must | Idea Brief §4, owner 2026-12-31 |
| BR-009 | Partners must be able to join under conditions and a paid subscription | Approved business model | Must | Idea Brief §6 |
| BR-010 | The owner must be able to assign an accepted job to a partner or publish it to the job market | Approved operating model | Must | Idea Brief §4 |
| BR-011 | The owner must be able to run and configure everything from one admin portal | Small team | Must | Idea Brief §4 |
| BR-012 | An AI guide must help users find the right path | Approved scope | Must | Idea Brief §4 |
| BR-013 | Customers must be able to pay by the approved methods, and receive or hand over items by delivery or at the shop | Approved business model | Must | Idea Brief §6 |
| BR-014 | Every sale must have a correct invoice, and the platform must be ready for VAT registration | Tax rules | Must | Research §8 |
| BR-015 | Warranty, cancellation, returns and refunds must follow the Consumer Protection Law | In force about 26 May 2027 | Must | Research §8, §12 |
| BR-016 | Personal data must be protected and used only with a valid reason | Data protection law | Must | Research §8 |
| BR-017 | Everything customers and partners see must work in Arabic and English, on phones and computers | Approved scope | Must | Idea Brief §2, §9 |
| BR-018 | The owner must be able to see income, companies, response times and ratings | Measures the objectives | Must | Idea Brief §7 |
| BR-019 | Countries, currencies and languages must be possible to add later without rebuilding | Growth plan | Should | Idea Brief §9 |

## 6. Business rules

### 6.1 Accounts
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-001 | A person must verify a mobile number or email before sending a request, ordering or selling | Proposed | Accounts | Unverified user presses Send → asked to verify; the form is kept | Browsing and the AI guide need no account |
| RULE-002 | A company account must have a company name and commercial registration or school licence number before it buys a plan. It must always have at least one company admin | Proposed | Companies | The last admin cannot leave the account | None |
| RULE-003 | Only a company admin, or a member the admin permits, must be able to approve quotes, pay or change the plan | Proposed | Companies | Member without permission presses Approve → sent to the admin | None |
| RULE-004 | Staff must have only the permissions the owner gives them. Every admin change to price, status, payout, permission or setting must be logged with who, when, old and new value | Proposed | Admin | Staff without finance permission cannot see payouts | None |

### 6.2 Service requests, fixes and quotes
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-005 | No request must reach a partner before the owner accepts it | Owner | Services | Status Submitted → not visible to any partner | None |
| RULE-006 | The owner must accept, ask for information or decline with a reason. The target is 4 working hours (setting). The customer must see working hours and the expected reply time | Proposed | Services | Sent Thursday after closing → timer starts at the next opening | None |
| RULE-007 | A fix from the fixed list must show its price, written scope, what is excluded and warranty before payment | Proposed | Fixes | "Windows setup" lists the programs included | None |
| RULE-008 | Work outside the agreed scope must not start until the customer approves a new price in writing | Law | Services | Technician finds a failed disk → new quote sent | None |
| RULE-009 | A quote must be valid for 7 days (setting), then expire. A changed quote is a new version, and only the latest can be approved | Proposed | Quotes | Approving version 1 after version 2 is sent → refused | None |
| RULE-010 | A quote may have several payment stages. Work on a stage must start only after that stage is paid | Proposed | Quotes | Stage 1 unpaid → job cannot be routed | Work covered by an active plan |
| RULE-011 | Before work starts, the customer must agree to the start and be told that the right to cancel ends once the service is complete | Law | Services | No tick → Start is blocked | Purchases by a company for its own work follow the contract |
| RULE-012 | When work is marked complete, the customer must confirm or report a problem. With no answer after 3 days (setting) it is treated as complete | Proposed | Services | Completed Sunday 10:00, no answer → closed Wednesday 10:00 | An open problem stops the timer |
| RULE-013 | A remote access session must start only after the customer agrees to that session, and the customer can end it at any time | Proposed | Remote support | Second session next day → asked again | None |
| RULE-014 | The platform must never ask for passwords or card numbers in chat, and must warn anyone who tries to send a card number | Proposed | Chat, AI | 16-digit card number typed → blocked with a warning | None |

### 6.3 Company plans
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-015 | A company must be able to choose one of three packages or the per-device plan, with the prices and limits below (settings) | Owner (both types, package amounts), Proposed (per-device amounts) | Plans | Business package: SAR 900. Per-device plan with 30 devices: SAR 1,500 | Yearly contracts are made by quote |
| RULE-016 | An accepted request must use one unit of the matching limit. A declined or cancelled request, or a warranty repair, must use none | Proposed | Plans | Declined request → unit returned | None |
| RULE-017 | When a limit is used up, the customer must see and approve the price before an extra request goes ahead | Owner | Plans | 11th remote request on Business → price shown | None |
| RULE-018 | Unused units must not carry over to the next period | Proposed | Plans | 3 unused requests on day 30 → counter resets | None |
| RULE-019 | A plan period must run from its start date to the same day next month, or the last day when that month is shorter | Proposed | Plans | Starts 31 January → next period starts 28 February, then 31 March | None |
| RULE-020 | A plan must renew automatically only if the customer agreed to it. A reminder must be sent 7 days (setting) before, with an easy way to refuse | Law (notice), Proposed (7 days) | Plans, partners | No agreement → plan ends | None |
| RULE-021 | If a renewal payment fails, the plan must continue for 7 days (setting), then pause. A paused plan accepts requests only at the normal price | Proposed | Plans | Day 8 unpaid → paused | None |
| RULE-022 | An upgrade must start immediately for the price difference and with the higher limits. A downgrade must start at the next period | Proposed | Plans | Basic to Business mid-month → pays SAR 410 | None |
| RULE-077 | The per-device plan must cover only devices on the company's list, with at least 10 (setting). Added devices must be charged at the full monthly price at once and raise the limits. Removed devices must lower the price from the next period | Proposed | Per-device plan | 10 to 12 devices mid-month → pays SAR 100 now, and remote requests rise from 5 to 6 | None |

**Packages (decision D1, chosen by the owner)**

| Package | Price a month | Remote requests | On-site visits (up to 2 hours each) | Consulting |
|---|---|---|---|---|
| Basic | SAR 490 | 5 | 1 | None |
| Business | SAR 900 | 10 | 2 | 1 hour |
| Plus | SAR 1,690 | 20 | 4 | 2 hours |

**Per-device plan (type chosen by the owner, amounts proposed)**

| Item | Value (settings) | 10 devices | 30 devices | 60 devices |
|---|---|---|---|---|
| Price a month | SAR 50 per device | SAR 500 | SAR 1,500 | SAR 3,000 |
| Remote requests | 1 for every 2 devices, rounded down | 5 | 15 | 30 |
| On-site visits (up to 2 hours each) | 1 for every 10 devices, rounded down | 1 | 3 | 6 |
| Consulting | None | None | None | None |

For comparison, one competitor's entry price of SAR 1,269 for 20 laptops and a printer is about SAR 60 per device
([market research](../02-research/market-research.md#4-competitor-analysis)).

Parts are never included. All plan prices, and the partner subscription in RULE-039, are before VAT (RULE-081).

### 6.4 Store and item requests
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-023 | The displayed price must be the full price with all taxes and unavoidable fees. Delivery cost must be shown before payment | Law | Store, services | No fee may first appear after payment | None |
| RULE-024 | An item must not be sold beyond available stock. Stock must be held for 30 minutes (setting) while the customer pays | Proposed | Store | Last laptop held for A → B sees "reserved" | None |
| RULE-025 | A used item must be shown as used, with its condition, known defects, real photos and tested date | Law (clear information), Proposed (details) | Used items | Weak battery → stated on the page | None |
| RULE-026 | An order must be delivered or ready within 15 days, unless another date was agreed. If late, the customer may cancel and be refunded within 14 days | Law | Store, services | Day 16, no agreed date → Cancel is available | None |
| RULE-027 | A requested item must be ordered from a supplier only after the customer approves and pays the quote | Proposed | Item requests | Approved but unpaid → not ordered | None |
| RULE-028 | A discount must show the earlier price, using the lowest price in the period set by the law's regulation | Law | Store | Regulation not issued yet: 30 days until known (setting) | None |

### 6.5 Buying from customers
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-029 | Only the owner's side must buy. Items offered by a customer must never be visible to other customers | Owner | Buying | An offered laptop is seen only in the admin portal | None |
| RULE-030 | Any computer-related item may be offered: laptops, desktops, printers, parts and accessories. Anything else must be declined | Owner | Buying | A sofa → declined | None |
| RULE-031 | A first offer is an estimate valid for 3 days (setting). The final offer must be made only after inspection, and the seller may refuse it | Proposed | Buying | Seller refuses → item handed back, free at the shop | None |
| RULE-032 | The seller must be at least 18, show valid identification, and sign that they own the item. A company seller must name an authorised person | Proposed | Buying | No identification → no purchase | None |
| RULE-033 | A device must be refused if it is locked, its serial number is missing or altered, or it is reported stolen | Proposed | Buying | Firmware password unknown → refused | Accessories without serial numbers |
| RULE-034 | The seller must be paid only after inspection, signature and acceptance of the final offer | Proposed | Buying | Photos accepted, item not seen → no payment | None |
| RULE-035 | Every storage device must be wiped before resale, with a record of date, method and person. If wiping fails, the disk must be destroyed or removed | Proposed | Buying | No wipe record → item cannot be listed | Items that store no data |
| RULE-036 | A used item must not be listed below its lowest safe price: `(cost + minimum profit) ÷ (1 ÷ (1 + VAT rate) − payment fee rate)`, rounded up to a whole riyal. VAT rate is 0 before registration. Cost includes purchase, parts, testing and pickup | Owner (minimum profit), Proposed (formula) | Used items | Sample values: cost 800, profit 100, VAT 15%, fee 6% → SAR 1,112. Before VAT registration → SAR 958 | The owner may override with a written reason, which is logged |
| RULE-037 | Selling old equipment and buying new must be two documents: a purchase from the customer and a sale to them. The tax on the sale must be on its full price | Proposed, accountant to confirm | Lab renewal | New lab 50,000 and old lab 8,000 → invoice shows 50,000 | None |

The minimum-profit values are kept in the admin settings and **not in this public repository**, so that sellers and
competitors cannot read them.

### 6.6 Partners and jobs
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-038 | Only a registered company may be a partner, and the owner must approve it before it sees any job. Approval needs commercial registration, bank account, skills, service area, a list of technicians with valid work documents, and a signed partner agreement. An individual technician may only join the owner's own team | Owner | Partners | Expired work permit → that technician cannot be sent | None |
| RULE-039 | The first month must be free, once per commercial registration. Then the subscription is SAR 199 a month (setting) | Owner | Partners | Same registration joins again → no second free month | The owner may extend the free month |
| RULE-040 | The platform must keep 15% of the first SAR 1,000 of the job price and 10% of the rest (settings), both before VAT. The partner must see the job price, the margin and the amount they will receive before accepting | Owner | Jobs | Job SAR 200 → platform 30, partner 170. Job SAR 2,000 → platform 250, partner 1,750 | None |
| RULE-041 | The margin in force when a partner accepts a job must stay the same for that job | Proposed | Jobs | Setting changes later → accepted jobs unchanged | None |
| RULE-042 | The owner must assign an accepted job to one partner, publish it, or do it themselves | Owner | Jobs | Assigned job is not on the job market | None |
| RULE-043 | An assigned partner must accept or decline within 2 working hours (setting). Otherwise the job returns to the owner | Proposed | Jobs | No answer → owner alerted | None |
| RULE-044 | A published job must go to the first eligible partner who accepts, and to only one | Owner | Jobs | Two press Accept together → one gets it, the other sees "taken" | None |
| RULE-045 | A published job with no taker after 24 hours (setting) must return to the owner | Proposed | Jobs | Owner is alerted and can assign it | None |
| RULE-046 | Before acceptance a partner must see only the job type, district, time and pay. Customer name, phone and address appear only after acceptance, and are hidden again 30 days after the job closes (setting) | Proposed | Jobs, privacy | Job market never shows a phone number | An open warranty claim |
| RULE-047 | A partner whose subscription is unpaid or who is suspended must not accept new jobs, but must finish accepted ones unless the owner reassigns them | Proposed | Partners | Subscription lapses mid-job → job continues | None |
| RULE-048 | Partners must not take payment from customers for platform jobs | Proposed | Partners | Cash offered at a visit → refused and sent to the platform | None |
| RULE-049 | The partner must be paid after the customer confirms or RULE-012 closes the job, within 7 days (setting). An open problem holds the payment | Proposed | Payouts | Closed 1 March → paid by 8 March | None |
| RULE-050 | For a job covered by a company plan, the owner must set the partner's job price before routing | Proposed | Jobs, plans | Plan visit → owner enters SAR 150 | None |
| RULE-051 | A valid warranty claim on a partner's work must go back to that partner without extra pay. If they cannot do it, the owner must still fulfil the warranty | Proposed | Warranty | Partner has left → owner assigns another | The fault is not from the partner's work |
| RULE-078 | The partner agreement must forbid offering or accepting direct work from platform customers, and state the penalty. A confirmed breach must suspend the partner | Proposed, wording by a lawyer | Partners | Customer reports a private offer → owner reviews and suspends | A customer the partner can prove it already served |
| RULE-079 | A new partner must be offered only jobs from individuals until the owner marks it as trusted. Jobs from companies must be visible only to trusted partners and the owner's team | Proposed | Jobs | New partner opens the job market → no company jobs listed | The owner may assign one directly |
| RULE-080 | Before the platform is VAT registered, the partner's pay must include any VAT the partner charges. After registration, the partner's VAT is added on top against a valid tax invoice | Proposed, accountant to confirm | Payouts | Pay SAR 170 → before registration total 170; after it 195.50 with a tax invoice | A partner not registered for VAT adds none |

### 6.7 Payments, invoices and tax
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-052 | Accepted methods must be cash, Apple Pay, debit and credit card, Tabby and Tamara. No extra charge may be added for any method | Owner (methods), provider terms (Tamara) | Payments | Same total for card and Tamara | None |
| RULE-053 | Cash must be taken only at the shop or by the owner's own team, and recorded the same day | Proposed | Payments | Partner visit → paid online before it | None |
| RULE-054 | Tabby and Tamara must be offered only within the provider's limits, and not for plans or partner subscriptions | Proposed | Payments | Order above the limit → option hidden | None |
| RULE-055 | An order must be marked paid only when the payment provider confirms it, or an authorised person records cash | Proposed | Payments | Browser closes after paying → confirmed from the provider | None |
| RULE-056 | Every payment must produce an invoice with seller details, description, price, amount paid, date and, if registered, tax number and tax amount. A refund must produce a credit note | Law | Invoices | Partial refund → credit note for that part | None |
| RULE-057 | No VAT must be charged or shown before the business is registered. From the registration date it must apply to the full price of every sale, used items included | Law | Tax | Order before the date → no VAT line | None |
| RULE-058 | The owner must be alerted when sales in any 12 months reach 80% and 100% of SAR 187,500 and of SAR 375,000 | Proposed, from tax thresholds | Tax | SAR 300,000 → alert | None |
| RULE-059 | Amounts must be in SAR with two decimals. Each line must be rounded half up, and totals must be the sum of the rounded lines | Proposed | All amounts | 10% of 199.95 = 19.995 → 20.00 | RULE-036 rounds up |
| RULE-081 | Plan prices and the partner subscription must be set before VAT. While the business is VAT registered, VAT must be added, and the total with VAT must be the main price shown, with the price before VAT beside it | Proposed, displayed total from Law | Plans, partners | Business package 900 → shows SAR 1,035 including VAT (900 before VAT). Partner subscription 199 → SAR 228.85 | Not registered: only the set price is shown and charged |

### 6.8 Warranty, cancellation and refunds
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-060 | New products must have a warranty of at least 2 years from delivery | Law | Store | Delivered 1 June 2027 → until 1 June 2029 | None |
| RULE-061 | Used products must have at least 1 year if the buyer agrees to it separately at checkout. Without a recorded agreement it must be 2 years | Law | Used items | Agreement missing from the record → 2 years | None |
| RULE-062 | Services must have a warranty of at least 1 year from the day they were done, for the written scope | Law | Services | A new virus after a clean-up is outside "Windows setup" | None |
| RULE-063 | A customer may report a fault within the warranty and within 60 days of noticing it. The owner must repair, replace, redo or refund at no cost to the customer | Law | Warranty | Noticed on day 1, reported on day 61 → may be declined | Misuse, or a defect accepted in writing |
| RULE-064 | A customer may cancel an online product order up to 7 days after receiving it, without a reason. The customer returns it within 7 days of cancelling and pays the return cost | Law | Returns | Received 1 June → may cancel until the end of 8 June | Opened sealed software; custom orders made to the customer's specification; damage by misuse |
| RULE-065 | A customer may cancel a service within 7 days of agreeing to it, unless it is complete and RULE-011 was followed | Law | Services | Cancelled before the visit → full refund | None |
| RULE-066 | A refund must be made within 14 days of the cancellation notice, by the same payment method and at no cost to the customer. It may wait for the item or proof of return | Law | Refunds | Paid by Tabby → refunded through Tabby | The customer agrees to another method |
| RULE-067 | A customer who could not correct a mistake while ordering must be able to correct it within 24 hours, unless the item was received or the service used | Law | Orders | Wrong colour chosen → changed the same day | None |
| RULE-068 | Company purchases for its own work must follow the terms in the quote or plan. If those say nothing, RULE-060 to RULE-066 apply | Proposed | Companies | Company laptop without special terms → 7-day return | None |

### 6.9 Trust, data and AI
| ID | Rule | Basis | Applies to | Example | Exception |
|---|---|---|---|---|---|
| RULE-069 | Marketing messages must be sent only to people who agreed first, and every message must include a way to stop | Law | Marketing | Box is empty by default | Service messages about an order or request |
| RULE-070 | A request to see, correct or delete personal data must be answered within 30 days. Records that tax or warranty rules need must be kept, and the person told why | Law | Privacy | Invoice kept, chat deleted | None |
| RULE-071 | A harmful data breach must be reported to the authority within 72 hours of discovery | Law | Privacy | Incident record starts the clock | None |
| RULE-072 | Seller identification must be visible only to the owner and permitted staff, and every view must be logged | Proposed | Privacy | Partner → never visible | None |
| RULE-073 | Only a customer with a completed order or service may rate it, once. A rating's text must not be edited by the platform. It may be hidden only for abuse or personal data, with a logged reason | Law (no altered reviews), Proposed (the rest) | Ratings | Low score → cannot be hidden for being low | None |
| RULE-074 | The AI guide must say it is an AI, and must not accept requests, promise prices or give discounts. A person must be reachable from every AI conversation | Owner (guide role), Proposed (limits) | AI | "Give me 50% off" → sent to a person | It may repeat prices already published |
| RULE-075 | All legally required information must be in Arabic. English may be shown as well. If they differ, Arabic applies | Law (Arabic), Proposed (the rest) | Content | Item without Arabic text → cannot be published | None |
| RULE-076 | Times must be stored without ambiguity and shown in Riyadh time. A deadline in days must end at 23:59:59 Riyadh time on its last day | Proposed | All deadlines | 7-day window from 1 June, 09:00 → ends 8 June, 23:59:59 | Deadlines in hours are exact |

## 7. Edge cases
| ID | Scenario | Expected behaviour | Related rule/req |
|---|---|---|---|
| EC-001 | The customer submits the same payment twice (double click or refresh) | One charge and one order | RULE-055 |
| EC-002 | Payment succeeds, but the customer's browser closes or the network drops | Order becomes paid from the provider's confirmation; customer is notified | RULE-055 |
| EC-003 | The provider's confirmation arrives twice, late or out of order | Processed once; a late one never reverses a final state | RULE-055 |
| EC-004 | Payment succeeds after the 30-minute stock hold ended and the item was sold | Customer is told and refunded in full; owner is alerted | RULE-024, RULE-066 |
| EC-005 | Two customers buy the last item at the same moment | One gets the hold; the other sees it is unavailable | RULE-024 |
| EC-006 | Two partners accept the same job at the same moment | Exactly one gets it | RULE-044 |
| EC-007 | The owner withdraws a published job while a partner accepts it | The first saved action wins, and the other person sees the current state | RULE-044 |
| EC-008 | The customer cancels after a partner accepted | Partner is notified at once; refund follows the rules; the owner decides any pay for work done | RULE-065 |
| EC-009 | The partner does not show up | Customer can report it; owner can reassign; no payout | RULE-049 |
| EC-010 | The partner's subscription ends while a job is active | Active job continues; new jobs are blocked | RULE-047 |
| EC-011 | Two members of one company use the last plan unit at the same time | One uses the unit; the other sees the extra price | RULE-016, RULE-017 |
| EC-012 | A request is sent in one plan period and accepted in the next | It uses a unit from the period when it was sent | RULE-016, RULE-019 |
| EC-013 | A plan starts on the 29th, 30th or 31st | The period ends on the last day of a shorter month, then returns to the original day | RULE-019 |
| EC-014 | A quote is approved in the minute it expires, or after a new version | Allowed until the exact expiry time; old versions are refused | RULE-009 |
| EC-015 | The inspected item is worse than described | A new final offer with reasons; the seller may refuse and take it back | RULE-031 |
| EC-016 | The seller does not collect a refused item | Reminders after 7 and 21 days (setting), kept safe; the owner decides next, under the signed terms | RULE-031 |
| EC-017 | The same serial number is offered twice, or matches an item already bought | Owner is warned before making an offer | RULE-033 |
| EC-018 | A device cannot be switched on, so it cannot be wiped or tested | It may be bought for parts only; the disk is removed or destroyed | RULE-035 |
| EC-019 | VAT registration starts between a quote and its payment | The customer pays the total they approved; tax is worked out from it for the date the law requires | RULE-057 |
| EC-020 | Part of an order is returned or cancelled | Refund and credit note for that part only; warranty continues on the rest | RULE-056, RULE-066 |
| EC-021 | A refund is refused by the provider or the card has expired | Owner is alerted; another method is used with the customer's agreement; the deadline stays | RULE-066 |
| EC-022 | A warranty replacement is given | The original warranty end date stays as a minimum, and the replacement is linked to the first item | RULE-060, RULE-061 |
| EC-023 | A customer deletes the account while an order, payment or warranty is open | Deletion waits for the open matter, or the person agrees to close it | RULE-070 |
| EC-024 | A company's only admin leaves or cannot sign in | The owner checks proof from the company, then moves the admin role; it is logged | RULE-002 |
| EC-025 | A file is empty, too large, of a wrong type or harmful | It is refused with a clear message; the rest of the form is kept | RULE-001 |
| EC-026 | Arabic and English are mixed with numbers, serials or phone numbers | Text direction is right, and numbers and serials keep their order. Arabic digits typed by users are accepted | RULE-075 |
| EC-027 | The AI guide is unavailable, unsure or given harmful instructions | A normal request form and a way to reach a person are shown; no private data is revealed | RULE-074 |
| EC-028 | A request arrives outside working hours, on a weekend or a holiday | It is accepted with the expected reply time; timers pause until opening | RULE-006 |
| EC-029 | A customer sends many fake requests or accounts | Sending is limited, and the owner can block the account | RULE-001 |
| EC-030 | A partner and customer try to deal privately | Partner agreement forbids it; the customer can report it; the owner can suspend; warranty covers platform work only | RULE-048, RULE-078 |
| EC-031 | A price changes while an item is in the cart | The new price is shown and must be agreed before payment | RULE-023 |
| EC-032 | A suspended customer has a paid order or valid warranty | Paid orders, refunds and warranty are still honoured | RULE-063 |
| EC-033 | A delivery fails because nobody is there or the address is wrong | Customer is contacted and a new time is agreed; repeated failure returns the item and the owner decides | RULE-026 |
| EC-034 | A list is empty: no orders, jobs, results or stock | A helpful message and a next step are shown | BR-017 |
| EC-035 | A company on the per-device plan asks for help with a device not on its list | It may add the device or pay the normal price; no plan unit is used | RULE-077 |

Checklist considered: empty/null, min/max/boundaries, duplicates, concurrency, timeouts & retries, partial failure,
permissions/roles, time zones/dates (Saudi Arabia has no daylight saving), currency & rounding, localisation/RTL,
deleted/suspended entities, abuse/fraud, offline/slow network, large data volumes (NFR-007 in the PRD).

## 8. Assumptions
| # | Assumption | If wrong |
|---|---|---|
| AS-1 | Customers buy from the platform, and partners are its suppliers | Payment design and contracts change (Q2) |
| AS-2 | Delivery starts in Riyadh and other areas are added as a setting | Delivery prices and times change |
| AS-3 | The implementing regulation keeps the periods in the law | Settings and wording are updated |
| AS-4 | Partners will accept the fee in decision D2 | The amounts are settings and can change |

## 9. Constraints
- **Budget:** prefer low fixed costs and pay-as-you-go services.
- **Time:** the launch date is set after phase 04.
- **Legal:** Consumer Protection Law in force about 26 May 2027; its regulation was not issued when this was written.
- **Data:** a draft change may require personal data to be stored inside Saudi Arabia. Check before choosing hosting.
- **Organisation:** a small team, so routine steps should be automatic and everything else should wait in one queue.
- **Public repository:** no secrets, private details or confidential commercial values in these documents.

## 10. Dependencies
Payment provider (cards, mada, Apple Pay), Tabby, Tamara, invoicing that supports the tax authority's integration, delivery
company, SMS and email, AI provider, hosting, accountant and lawyer.

## 11. Glossary
| Term | Definition |
|---|---|
| Owner | The person who runs the platform and approves each deal |
| Partner | An approved, registered company that delivers routed jobs |
| Own team | Staff and individual technicians who work for the owner by contract, salary or commission |
| Job | An accepted service request that has been assigned or published |
| Job market | The list where eligible partners accept published jobs |
| Fix | A service with a fixed price and written scope |
| Item request | A request to supply something not in the store |
| Offer | The price the owner proposes to pay a customer for an item |
| Margin | The share of a job price that the platform keeps |
| Setting | A value the owner can change in the admin portal |

## 12. Open questions
| # | Question | Owner | Due | Answer |
|---|---|---|---|---|
| D1 | Company plan prices and limits (section 6.3) | Moaaz | Before phase 03 is approved | Decided 2026-12-31: three packages and a per-device plan. The per-device amounts are proposed |
| D2 | Partner subscription and margin (RULE-039, RULE-040) | Moaaz | Before phase 03 is approved | Decided 2027-01-01: companies only, SAR 199 a month, 15% of the first SAR 1,000 of a job and 10% of the rest |
| D3 | Minimum profit on used items (RULE-036) | Moaaz | Before phase 03 is approved | Decided 2027-01-01. The values are kept outside this public repository |
| D4 | Are the rules marked Proposed right? | Moaaz | Before stories are written | Waiting |
| Q1 | VAT timing, VAT on used items, partner jobs and lab renewals | Accountant | Before those parts are built | Open |
| Q2 | Can partners be paid as suppliers without a payments licence? | Lawyer | Before those parts are built | Open |
| Q3 | Warranty and cancellation wording; how long to keep seller identification | Lawyer | Before launch | Open |
| Q4 | Tabby and Tamara: written rates, limits, and whether used items and services are accepted | Moaaz | Before payments are built | Open |
| Q5 | Which fixes to sell at launch, at what price | Moaaz | Before launch; a setting | Open |
| Q6 | Should companies also be able to pay by bank transfer? It is not among the approved methods | Moaaz | Phase 04 | Open |
| Q7 | How are sellers and partners paid: bank transfer, cash or both? | Moaaz | Phase 04 | Open |

## 13. Sources
- [Consumer Protection Law, Arabic text](https://www.uqn.gov.sa/decisions-and-regulations/4002491), read 2026-12-31:
  Articles 8 (Arabic), 10 (approval before repair), 11 and 13 (price), 15 (invoice), 17 (reviews), 20 (marketing), 30 (renewal),
  32 (late delivery), 37 to 39 (cancelling), 41 (correcting mistakes), 45 to 49 (warranty), 76 (start date). The site is
  marked as a trial version, so the lawyer should check the official gazette text.
- Tax, data protection and provider terms: sources 5, 6, 29, 30 and 33 in the
  [market research](../02-research/market-research.md#13-sources).
