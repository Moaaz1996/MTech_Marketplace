# Idea Brief — MTech Marketplace

| Field | Value |
|---|---|
| Version | 1.6 |
| Date | 2026-12-31 |
| Owner | Moaaz |
| Status | In review |

Everything here comes from the owner, or is linked to a source, unless it is listed as an open question or assumption.

## 1. Problem
Schools, companies and individuals need to fix, maintain, buy, sell and upgrade computers and related equipment.
Each need usually means a different shop, technician or supplier. A school renewing its computer lab, for example, may
need new devices, software, installation, maintenance and a way to sell the old machines.

How often this happens and what it costs customers today is not known yet (see Q5).

## 2. Target users & market
- Primary users: companies and organisations, such as schools, that need IT services and equipment
- Also served: individuals who need a fix, a service, a device or a part
- Secondary users / admins: the platform owner and staff; partners who deliver services
- Country / region / language(s): Riyadh first, then the rest of Saudi Arabia, later other countries.
  Arabic (RTL) and English from day one
- Customer type: B2B and B2C

## 3. Current alternatives
A first look only. The full comparison belongs to phase 02.

| Alternative | What it covers | What it leaves open |
|---|---|---|
| [Jarir after-sales](https://jarir.com/sa-en/afs) | Repairs, setup, upgrades, home collection | Page shows no paid remote support or business contracts |
| [Revibe](https://sa.revibe.me/collections/laptops-used-refurbished?page=4) | Refurbished laptops with warranty | Page shows no repair or IT service |
| [Souq Penny](https://www.wamda.com/en/2022/04/penny-software-launches-b2b-sourcing-marketplace-saudi-arabia) | Business buying with quote requests | No support described |
| [Ajeer](https://www.iajeer.com/en) | Home and business maintenance | Page does not mention computers or IT |
| Individual technicians on classifieds ([example](https://haraj.com.sa/en/11190280649/Professional_Computer_Technical_Support_and_Maintenance_at_F/)) | Low-cost single fixes | Little for a business that needs a contract |

Local IT maintenance companies have not been compared yet.

## 4. Proposed solution
**One sentence:** MTech Marketplace helps companies, schools and individuals fix, maintain, buy and sell their computer
equipment in one place, through one accountable provider, unlike separate shops, technicians and suppliers.

Key capabilities:
1. Paid support through platform chat
2. Service requests, such as formatting, maintenance and IT projects, with a price or quote
3. Selling laptops, desktops, printers, parts and related items
4. Buying devices and parts from customers
5. Customer portal for individuals and companies, separate from an admin portal to manage and configure the platform
6. A place for partners to join and deliver work
7. An AI assistant that guides users in chat and around the platform

**How the marketplace runs:** the owner manages it and is the only seller and the only buyer. Users never trade with each
other. Everything arrives in the admin portal:

| A user wants to | What the user does | What the owner does |
|---|---|---|
| Buy an item in the store | Orders it | Fulfils the order |
| Buy an item that is not in the store | Sends a request through a guided process | Reviews and manages the request |
| Sell an item | Adds the item and its details | Checks it and answers |
| Get a service | Sends a service request | Reviews and accepts it first, then does the work or routes it |

No request reaches partners until the owner accepts it. For each accepted job, the owner then chooses one of two ways:

1. **Assign:** send it to a chosen partner.
2. **Publish:** add it to the partner job market, where the first partner to accept gets the work.

## 5. Value proposition & differentiation
- **All in one place:** one account and one request path for every computer need.
- **One accountable provider:** the owner deals with the customer and routes work to partners when needed.
- **Built for companies and individuals:** quick fixes and full projects on the same platform.

## 6. Business model
Confirmed by the owner:

| Who | Subscription | What they pay for |
|---|---|---|
| Individuals | None. The account and sending any request are free | What they buy, and each fix or service |
| Companies and schools | Optional monthly plan or yearly contract | The plan, plus a quote per project and anything above the plan's limits |
| Partners | Required, monthly, after a free first month | The subscription, plus a small margin the platform keeps on each job |

Company plans have usage limits. Each plan includes a set amount of services, for example maintenance visits,
consulting or support requests. Prices, limits and the partner margin are set in phase 03.

**Payment methods:** cash, Apple Pay, debit and credit cards, Tabby and Tamara.

**Handover:** delivery or in person at the shop, for both selling and buying.

Team members may join by contract, salary or commission. Partners join by subscription, with conditions.

## 7. Goals & success metrics
| Goal | KPI | Target | By when |
|---|---|---|---|
| Companies use the platform to get services | Companies using the platform | 50 | 6 months after launch |
| The platform earns income | Total monthly income | At least SAR 5,000 | During the first 6 months |
| Paid support works | Monthly income from paid fixes | SAR 500 | During the first 6 months |

Repeat requests and customer ratings will also be tracked. Their targets can be set from the first months of real data.

## 8. Scope for v1
The owner chose to launch **everything together** (2026-12-31), over starting with services only or a store only.

**In scope:**
- Customer portal for individuals and companies
- Admin portal to manage and configure the platform
- Paid support through chat, service requests and quotes for projects
- Online store for laptops, desktops, printers, parts and related items
- Buying devices and parts from customers, who submit items for the owner to check and answer
- Requests for items that are not in the store
- Company plans with usage limits, and partner subscriptions
- Delivery or shop handover, and the payment methods in section 6
- Partners: joining the platform and receiving work the owner assigns or publishes to the partner job market
- AI assistant in chat and as guidance around the platform

**Out of scope:**
- Operating outside Saudi Arabia (planned for later)
- Users or partners selling directly to each other or to customers without the owner in between
- Native iOS and Android apps (planned for later)

Development can still be split into parts that are built and tested one after another before the single launch.

## 9. Constraints
| Type | Constraint |
|---|---|
| Budget | Cost-effective: prefer low fixed costs and free or pay-as-you-go services. Running costs to be estimated in phase 04 |
| Deadline | Launch date to be set after technical design (phase 04), when the amount of work is known |
| Team | Starts small and grows with team members and partners |
| Compliance / legal | A Saudi online store must be [added to the commercial registration](https://help.salla.sa/en/article/merchant-ecommerce-obligations/g0cbvwqncrfmptexs580y6f7). VAT invoicing, data protection, payments to partners, used-device rules and the approval terms of payment providers to be checked in phase 02 |
| Platforms | Responsive web app for the customer and admin portals |
| Other | Must be able to add countries, currencies and languages later |

## 10. Assumptions & riskiest assumption
**Riskiest:** A1. If organisations will not move this work to one platform, the main goal fails. Launching everything
together raises the cost of finding this out late, so A1 should be tested with a real organisation before the launch.

| # | Assumption | How we'll validate |
|---|---|---|
| A1 | Companies and schools want one provider for repair, supply and projects | Trial with a first organisation, plus interviews |
| A2 | Individuals will pay for help through chat | Offer a small set of fixed-price fixes and measure completed payments |
| A3 | Reliable partners will pay a subscription and a small margin to receive routed work | Ask technicians in Riyadh what they would pay, and for how much work |
| A4 | The full scope can be built and run within the budget and team | Estimate after requirements (phase 03) and compare with the budget and date |
| A5 | A small team can answer paid requests fast enough | Publish working hours and measure response time in the trial |

## 11. Open questions
| # | Question | Owner | Status |
|---|---|---|---|
| Q1 | What do we build first? | Moaaz | Decided: everything together |
| Q2 | When is the launch? | Moaaz | Decided: set the date after technical design (phase 04) |
| Q3 | What are the income targets? | Moaaz | Decided: SAR 5,000 total, including SAR 500 from fixes |
| Q4 | Arabic and English together at launch? | Moaaz | Decided: yes |
| Q5 | How do target customers handle this today, and what does it cost them? | Phase 02 | Carried to phase 02 |
| Q6 | Is a mobile-friendly website enough for v1, or are apps needed? | Moaaz | Decided: responsive web app first |
| Q7 | Is the business model in section 6 accepted? | Moaaz | Decided: yes |
| Q8 | Does the platform also keep a margin on each job routed to a partner? | Moaaz | Decided: yes, a small margin on top of the subscription |
| Q9 | How do jobs reach partners? | Moaaz | Decided: the owner accepts each request, then assigns it or publishes it for the first partner to accept |
