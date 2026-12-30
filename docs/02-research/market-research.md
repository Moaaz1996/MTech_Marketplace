# Brainstorming & Market Research — MTech Marketplace

| Version | Date | Author | Status |
|---|---|---|---|
| 1.0 | 2026-12-31 | market-analyst | In review |

Numbers in brackets, like [1], point to the sources in section 13. All sources were read on 2026-12-30 or 2026-12-31.
Anything marked **estimate** or **assumption** is ours, not a published fact. The legal points are research, not legal
advice, and the ones in section 9 should be confirmed with an accountant or lawyer before launch.

## 1. Executive summary
- **Recommendation: Go, with conditions** (section 12).
- **The demand side is large.** Riyadh has an estimated 53,000 to 91,000 small and medium companies. The six-month goal
  of 50 companies is under 0.1% of them.
- **IT support is already sold online in Riyadh with public prices.** Satmz starts at SAR 1,269 a month for 20 laptops and
  a printer [1], and Barq at SAR 129 per user a month [2]. The platform cannot win by simply being online.
- **The gap is the combination.** No competitor we checked shows repairs, company support, a store, buying used devices
  and quotes for projects together, for both companies and individuals.
- **A new Consumer Protection Law starts around 26 May 2027** [3][4]. It requires a warranty of at least one year on
  services and, if agreed with the buyer, at least one year on used products (otherwise two). This changes how fixes and
  used devices are priced.
- **Used devices carry a VAT disadvantage.** Once registered for VAT, tax is due on the full selling price of a used
  laptop, not only on the profit [5][6].
- **The owner-managed model helps with payments.** Selling to the customer directly, then paying partners as suppliers,
  looks simpler than holding money for other sellers, which can need a central bank licence [7].
- **Not yet known:** how often target companies need help and what they pay today. Only interviews can answer this
  (section 14).

## 2. Brainstorm — feature ideas
The scope approved in phase 01 is a Must. New ideas are ranked below it.

| # | Feature idea | Theme | MoSCoW (v1) | Rationale |
|---|---|---|---|---|
| 1 | Service requests with a price or quote | Services | Must | Main goal of the platform |
| 2 | Paid fixes through chat, from a fixed list | Services | Must | A fixed list makes the price and the warranty clear |
| 3 | Company plans with limits and a usage counter | Companies | Must | Competitors sell monthly plans; the counter avoids disputes |
| 4 | Store with delivery or pickup | Store | Must | Approved scope |
| 5 | "Request an item" when it is not in the store | Store | Must | Approved scope; avoids holding much stock |
| 6 | Sell-to-us form with photos and condition | Buying | Must | Approved scope |
| 7 | Admin portal: accept, quote, assign or publish | Operations | Must | Approved operating model |
| 8 | Partner portal and job market | Partners | Must | Approved scope |
| 9 | Partner subscription with free first month | Partners | Must | Approved business model |
| 10 | AI guide that finds the right request form | AI | Must | Approved scope; it guides, and a person confirms prices |
| 11 | Arabic and English | Platform | Must | Approved scope |
| 12 | Warranty record for each fix and device | Trust | Must | Needed for the new law |
| 13 | VAT-ready invoices | Finance | Must | Needed as soon as the business is VAT registered |
| 14 | Consent, privacy notice and data deletion | Trust | Must | Needed for the data protection law |
| 15 | Proof that a bought device was wiped | Trust | Should | Jarir's 2022 trade-in left wiping to the customer [8]; schools and companies may value it |
| 16 | Company device list with service history | Companies | Should | Gives companies a reason to stay |
| 17 | Partner ratings and completion photos | Partners | Should | Protects quality when the first to accept gets the job |
| 18 | "Renew my lab" package: buy old, supply new, install | Companies | Should | Shows the all-in-one advantage in one request |
| 19 | WhatsApp notifications | Platform | Should | Common contact channel among the local shops checked |
| 20 | Remote monitoring of company devices | Companies | Could | Satmz and Barq offer it; heavy for a small team |
| 21 | Loyalty points and referrals | Growth | Could | Useful once there is repeat use |
| 22 | Partners selling directly, native apps, other countries | Later | Won't | Out of scope in the Idea Brief |

## 3. Market definition & size
**Market:** computer support, maintenance, equipment and IT projects for small and medium companies, private schools and
individuals in Riyadh.

| Metric | Value | Method | Source |
|---|---|---|---|
| TAM | About SAR 45 billion a year | Saudi IT services market of USD 12.09 billion in 2025, at 3.75. Includes large enterprise work this platform will not serve | [9] |
| SAM, companies | **Estimate:** 53,000 to 91,000 | Low: 1.3 million enterprises × 39% in Riyadh × 10.5% small or medium. High: 867,300 in Riyadh × 10.5%. The 10.5% is a national share | [10][11] |
| SAM, value | **Estimate:** SAR 0.4 to 1.4 billion a year | Those companies × SAR 645 to 1,269 a month, the entry prices of two competitors. A ceiling: many will never buy a plan | [1][2] |
| SOM, first 6 months | 50 companies using the platform | The owner's target; under 0.1% of the SAM | Idea Brief |
| SOM, years 1 to 3 | **Planning scenario:** 10 plans in year 1, 40 by year 3. About SAR 77,000 to 152,000, then SAR 310,000 to 609,000 a year from plans | Assumed plan counts × the same entry prices | Assumption, to be replaced by real data |

The two sources disagree on how many enterprises exist (1.3 million [10] and 1.76 million [11]) and on Riyadh's share (39%
and 49.2%), so a range is safer than one number.

**Private schools:** 2,674 active commercial registrations in Riyadh list private school or kindergarten activity
(September 2026) [12]. A registration is not always an operating school.

**Trends:**
- 51.3% of Saudi establishments used cloud services in 2025, and 98.1% had internet access [13].
- 33.5% of establishments sold over the internet in 2025 [13].
- Used electronics sell online: Soum reported over SAR 300 million in sales in its first three years (January 2025) [14].

## 4. Competitor analysis
"Not shown" means the page we read did not say, not that the company does not do it.

| Competitor | Type | Target segment | Key features | Pricing (SAR) | Strengths | Weaknesses | Link |
|---|---|---|---|---|---|---|---|
| Satmz | Direct | Companies, larger and regulated ones included | Help desk in Arabic and English, same-day visits, networks, servers, CCTV, projects | From 1,269 a month for 20 laptops and 1 printer; 20-laptop rollout 10,483 | In business since 2003, ISO certified, prices public | Aimed at companies; buying used devices not shown | [1](https://satmz.com/pricing) [15](https://satmz.com/it-support/riyadh) |
| Barq | Direct | Riyadh companies from 5 users | Remote help desk, security, patching, Microsoft 365 | 129, 199 or 299 per user a month, before VAT; setup from 1,500 | Clear tiers with security included | On-site visits and projects cost extra | [2](https://barq-tech.com/en/managed-it) |
| Snitec | Direct | Offices in Riyadh | Maintenance visits for office equipment | 650 for 4 visits, one device inspected per visit | Simple, low-cost package | Parts and ink excluded; period not shown | [16](https://snitec.com.sa/store/product/5) |
| EZTech | Direct | Small and medium companies | Yearly support, networks, backup, security | Not shown | Free assessment | No public price | [17](https://eztech.sa/) |
| The Repair Code | Direct | Individuals in Riyadh | Laptop, Mac and gaming PC repair, courier pickup | 99 inspection and pickup, taken off the repair bill | Convenient pickup, 30 to 90 day warranty | Store has no products yet; company plans not shown | [18](https://the-repaircode.com/) |
| Jarir | Indirect | Individuals; corporate sales for big buyers | Store, repairs, setup, upgrades, collection | Service prices not shown | Known brand and showrooms | IT service contracts not shown | [19](https://jarir.com/sa-en/afs) [20](https://www.jarir.com/sa-en/corporate-sales) |
| Soum | Indirect | Individuals buying and selling used devices | Listings, pickup or shipping, payment within 24 hours of delivery | Fees not shown on the pages read | Scale and trust in used devices | Repair and company support not shown | [21](https://soum.sa/en/sell) |
| Ajeer (home services app) | Indirect; model for partners | Homes, and maintenance firms as partners | Partner stores, technician app, payouts | Partners pay 3,000 a month plus 8% on app orders or 3% on their own link | Proves partners can be asked for a subscription and a commission | Focus is home maintenance | [22](https://www.iajeer.com/en/stores) |

**Typical prices for single fixes:** a guide covering Riyadh, Jeddah and Dammam puts Windows formatting with programs at
SAR 100 to 200 and a home visit at SAR 50 to 150 extra [23]. An individual on Haraj, in Makkah, advertises formatting at
SAR 50 [24]. The platform cannot beat individuals on price, so it should compete on trust, invoice and warranty.

Feature comparison (✓ shown, ~ partly, – not shown):

| Feature | Us (planned) | Satmz | Barq | Repair Code | Jarir | Soum |
|---|---|---|---|---|---|---|
| Company support plans | ✓ | ✓ | ✓ | – | – | – |
| Fixes for individuals | ✓ | – | – | ✓ | ✓ | – |
| Project quotes | ✓ | ✓ | ✓ | – | – | – |
| Device store | ✓ | ~ | – | ~ | ✓ | ✓ |
| Buys or trades in used devices | ✓ | – | – | – | ~ (2022 offer) | ✓ (between users) |
| Paid help by chat | ✓ | – | – | – | – | – |
| Partner job market | ✓ | – | – | – | – | – |
| Public prices | ✓ | ✓ | ✓ | ~ | – | – |

## 5. Personas
These are **assumptions** built from the Idea Brief and the market pages. They need checking in interviews.

### Persona 1 — Office manager, company of 10 to 40 people (primary)
- Goals: staff keep working; one number to call; a proper invoice
- Pains: no IT employee; a different shop for each problem; unclear prices
- Current tools: a technician they know, WhatsApp, a nearby shop
- Buying trigger: a breakdown, a new hire, an office move
- Objection: "Will you still be there when we need you?"

### Persona 2 — Private school administrator
- Goals: a working computer lab before term starts; budget approved once
- Pains: many quotes to compare; old devices pile up; data left on them
- Current tools: suppliers they know, quotes by email
- Buying trigger: a new school year, a lab too old for current software
- Objection: needs references and a written warranty

### Persona 3 — Individual with a slow or broken laptop
- Goals: a fast fix at a known price without losing files
- Pains: fear of being overcharged, privacy, travel to a shop
- Current tools: Haraj, a local shop, Jarir
- Buying trigger: an exam, a work deadline, a crash
- Objection: "Why pay before it is fixed?"

### Persona 4 — Independent technician or small IT shop (partner)
- Goals: steady paid work without marketing
- Pains: empty days, late payment, customers who bargain
- Current tools: classifieds, WhatsApp, repeat customers
- Buying trigger: sees real jobs during the free month
- Objection: will not pay a subscription if there are few jobs

## 6. Customer journey (primary persona)
```mermaid
journey
  title Office manager gets a printer and three laptops fixed
  section Discover
    Searches for IT support in Riyadh: 3: Manager
    Sees prices and warranty: 4: Manager
  section Request
    AI guide picks the right form: 4: Manager
    Sends one request for all devices: 5: Manager
    Waits for acceptance and quote: 2: Manager
  section Fix
    Approves quote and pays: 4: Manager
    Technician visits: 4: Manager, Partner
  section Stay
    Gets invoice and warranty record: 5: Manager
    Is offered a monthly plan: 3: Manager
```
The weakest moment is waiting for a reply, so v1 should show working hours and an expected reply time.

## 7. Pricing & business model options
The model itself is approved. These are starting points for setting amounts in phase 03, not decisions.

**Company plans**

| Option | Description | Pros | Cons |
|---|---|---|---|
| A. Per device or user | Like Satmz and Barq | Grows with the customer; easy to compare | Invites direct comparison with larger firms |
| **B. Packages with limits (recommended)** | A set number of requests and visits a month, then pay per request | Matches the approved model; protects a small team | Needs a clear usage counter |
| C. Unlimited support | One price | Simple to sell | Risky for a small team |

Entry prices found range from SAR 645 a month (Barq, 5 users) to SAR 1,269 (Satmz, 20 laptops), so a first plan inside or
just below that range would look normal to buyers.

**Partner fees**

| Option | Description | Pros | Cons |
|---|---|---|---|
| A. High subscription, low margin | Close to Ajeer's SAR 3,000 a month | Steady income | Ajeer brings an existing customer base; a new platform does not yet |
| **B. Low subscription, small margin (recommended)** | A small fee after the free month, plus the margin | Easier to join; income grows with jobs | Little income at first |

We found no published figure for what independent technicians in Riyadh would pay. Ask at least five.

**Reaching SAR 5,000 a month (illustration, not a forecast):** 4 company plans at SAR 900 = 3,600, plus 4 fixes at
SAR 125 = 500, plus SAR 900 from device sales profit, projects and partners. **About four paying plans matter more than
reaching 50 companies quickly.** These are amounts before costs.

**Payment costs**

| Method | Published or reported cost | Note |
|---|---|---|
| mada online | 1% [25], or 1.75% + SAR 1 [25] | Two providers' offers |
| Visa and Mastercard online | 2.5% to 2.75% + SAR 1 [25] | Same two offers |
| Apple Pay | No Apple fee; the card fee still applies [25] | |
| Tabby | About 3% to 8% + SAR 1, reported, not official [26][27][28] | Rate is set per merchant |
| Tamara | About 4% to 7%, reported, not official [26][27] | Rate is set per merchant |

On a SAR 1,000 laptop, a 6% instalment fee is SAR 60. Extra charges for paying with Tamara are not allowed [29], so the
fee must fit inside the normal price.

## 8. Rules that shape the product

| Topic | What we found | What it means for the platform |
|---|---|---|
| **VAT registration** | Required above SAR 375,000 a year in taxable sales; optional from SAR 187,500 [30] | The full price of devices counts, not the profit. That is about SAR 31,250 a month, so one large lab order can bring it close. All sales of the same business count together |
| **E-invoicing** | Integration with the tax authority's system is being extended to businesses above SAR 187,500 in any year from 2022 to 2025, by 1 February 2027 [31] | Pick an invoicing method that supports it from the start |
| **VAT on used devices** | Tax on profit only is limited to eligible used cars; the authority confirmed in June 2026 that phones are excluded [5][6] | Example: buy at SAR 800, sell at SAR 1,150 with VAT. VAT is SAR 150, leaving SAR 200. With a profit-only rule it would leave about SAR 304 |
| **Consumer Protection Law** | Published 27 November 2026, in force after 180 days, with up to a year to adjust [3][4][32] | Covers online sales, services and used products. Replaces the E-Commerce Law |
| **Warranty** | At least 2 years on products, 1 year on services; used products may be agreed at 1 year or more [4] | Every fix needs a clear written scope. Partners must stand behind their work. Used devices need testing before sale |
| **Cancelling** | 7 days for online purchases; completed services are excluded [4] | Ask the customer to confirm when a service is complete |
| **Who is protected** | People and organisations buying outside their business activity [4] | Purchases a company makes for its work appear to be outside this law, so contracts should set the terms |
| **Data protection** | Notify the authority of harmful breaches within 72 hours; answer personal data requests within 30 days; fines up to SAR 5 million [33] | Needs a privacy notice, consent for marketing and a deletion process |
| **Hosting abroad** | Sending personal data outside the Kingdom needs a permitted purpose and safeguards [33][34]. A draft change from October 2026 would require personal data to be stored inside the Kingdom; its final outcome was not found [35] | Hosting is chosen in phase 04. Compare options with servers in Saudi Arabia, and check the draft's status first |
| **Payments to partners** | Collecting and pooling payments for others is a licensed service [7]; operating without a licence is punishable [36] | Our reading: if the platform sells the service itself and pays partners as suppliers, the money is its own. **Confirm with a lawyer.** Licensed providers such as Moyasar also offer split payments and payouts [37] |
| **Partner technicians** | Non-Saudi staff of another firm working at a customer's site need documentation on the government Ajeer platform (not the app of the same name) [38] | Partner conditions should require valid registration and work permits |
| **Buying used devices** | We found no special licence for trading used computers, but could not confirm there is none. Jarir's 2022 trade-in took the seller's ID and refused locked devices or unreadable serial numbers [8] | Record the seller's identity and the serial number, and refuse locked devices. Ask the Ministry of Commerce |
| **Tabby and Tamara approval** | A review and business documents are required [27][28]. Tamara bars digital items such as software codes and gift cards [29] | No used-goods or repair-service ban was found, but neither confirms them. Ask both in writing |

## 9. Points to confirm with a professional
1. Accountant: VAT registration timing, and VAT on used devices and partner jobs.
2. Lawyer: paying partners as suppliers without a payments licence.
3. Lawyer: warranty wording for fixes and used devices under the new law.
4. Tabby and Tamara: written rates, and whether used devices and services are accepted.

## 10. SWOT
| Strengths | Weaknesses |
|---|---|
| One provider for fixes, plans, equipment and projects | New name without public reviews |
| Serves companies and individuals | Small team facing a wide launch scope |
| The owner checks every request, which protects quality | The owner's approval can slow replies |
| **Opportunities** | **Threats** |
| No checked competitor shows the full combination | Satmz and Barq already publish prices and have established teams |
| Private schools with ageing labs | Individuals on classifieds charge less |
| Early compliance with the new warranty rules as a selling point | Warranty and VAT costs on used devices |

## 11. Risks & unique value
| # | Risk | Type | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| 1 | Companies keep using the technician they know | Market | High | High | Interview five, and run a trial before launch |
| 2 | Launching everything together delays launch and spreads effort | Delivery | High | High | Build the simplest version of each part; test services first |
| 3 | Too few jobs, so partners leave after the free month | Market | High | Medium | Admit few partners at first; match numbers to real demand |
| 4 | Used devices lose money after VAT and warranty | Financial | Medium | Medium | Buy only tested, resaleable models; set a minimum profit |
| 5 | Free repeat work under the one-year service warranty | Legal, financial | Medium | High | Fixed list of fixes with written scope; partner covers its own work |
| 6 | Slow replies because every request needs approval | Operations | Medium | High | Show working hours and reply time; alert the owner |
| 7 | Payment set-up needs a licence or is refused | Regulatory | Low | High | Sell directly; use a licensed provider; ask before building |
| 8 | Customer data leaks from chat or a used device | Technical, legal | Medium | High | Limit data kept; wipe and record every device |
| 9 | Partner deals with the customer privately | Market | Medium | Medium | Contract terms; keep warranty and invoices on the platform |

**Unique value proposition:** *One trusted place in Riyadh to fix, maintain, buy, sell and renew your computers, with a
clear price, a written warranty and one provider responsible for the result.*

"Online" and "all in one" are not enough alone. The proof customers can check is the price, the warranty and the single
responsible provider.

## 12. Recommendation
**Go, with conditions.** The market is large compared with the goal, competitors prove that companies pay monthly, and the
full combination was not found elsewhere. The main uncertainty is not market size, but whether companies will switch.

Conditions:
1. Before phase 04 ends, speak to at least five companies or schools and five technicians (section 14).
2. Confirm the four points in section 9 before the related parts are built.
3. Write phase 03 requirements to the new Consumer Protection Law, not the law it replaces.

**Proposed v1 scope:** everything approved in the Idea Brief, each part in its simplest useful form, plus warranty records,
VAT-ready invoices and privacy tools (features 12 to 14).

**Against the Idea Brief:** nothing found contradicts it, so no change request is needed.

## 13. Sources
1. Satmz, [pricing](https://satmz.com/pricing), quarterly billing, no date shown
2. Barq, [managed IT](https://barq-tech.com/en/managed-it), no date shown
3. Baker McKenzie, [new Consumer Protection Law](https://www.bakermckenzie.com/en/insights/saudi-arabia-adopts-a-new-consumer-protection-law), 2026
4. Umm Al-Qura, [Consumer Protection Law, Arabic text](https://www.uqn.gov.sa/decisions-and-regulations/4002491), 27 November 2026, Articles 1, 37, 38, 45, 47, 49, 76
5. ZATCA, [retail sector VAT guideline, Arabic](https://zatca.gov.sa/ar/HelpCenter/guidelines/Documents/Guideline-For-Retail-Sector-under-VAT-Provisions.pdf), 2026
6. Jehat News, [profit margin limited to used cars](https://jehat.net/?act=artc&id=137819), 24 June 2026
7. SAMA, [Implementing Regulations of the Payments Law](https://rulebook.sama.gov.sa/en/implementing-regulations-payments-and-payment-services-law), Articles 1, 6, 7
8. Jarir, [laptop trade-in terms](https://jarir.com/sa-en/laptop-trade-in), offer of November 2022
9. IMARC, [Saudi IT services market](https://www.imarcgroup.com/saudi-arabia-it-services-market), 2025 figure
10. Qoyod, [Saudi SMEs 2026](https://www.qoyod.com/en/reports/saudi-smes-2026/), June 2026
11. Alraedah Finance, [SME report 2026](https://alraedah.sa/en/insights/saudi-sme-growth-report-2026/), 2025 figures
12. Alpha Consultancy, [private schools data](https://alphaconsultancy.sa/en/saudi-company-statistics/sectors/schools-kindergartens), 16 September 2026
13. GASTAT, [Establishments ICT statistics 2025](https://www.stats.gov.sa/documents/d/guest/establishments-ict-access-and-usage-statistics-2025-en-pdf)
14. Mubasher, [Soum sales](https://en.sharikatmubasher.com/media-hub/news/21462945/Soum-sales-surpass-SAR-300-mn-with-100%25-CAGR?lang=ar), 16 January 2025
15. Satmz, [IT support in Riyadh](https://satmz.com/it-support/riyadh), no date shown
16. Snitec, [Silver package](https://snitec.com.sa/store/product/5), no date shown
17. EZTech, [home page](https://eztech.sa/), no date shown
18. The Repair Code, [home page](https://the-repaircode.com/), no date shown
19. Jarir, [after-sales services](https://jarir.com/sa-en/afs), no date shown
20. Jarir, [corporate sales](https://www.jarir.com/sa-en/corporate-sales), no date shown
21. Soum, [selling on Soum](https://soum.sa/en/sell), no date shown
22. Ajeer, [partner stores](https://www.iajeer.com/en/stores), launch offer, no date shown
23. Ajhizah, [repair prices 2026](https://ajhizah.com/articles/repair-prices), market estimates
24. Haraj, [laptop formatting advert, Makkah](https://haraj.com.sa/en/11108137475/%D8%AE%D8%AF%D9%85%D8%A9_%D8%AA%D8%B7%D9%88%D9%8A%D8%B1_%D9%88%D8%B5%D9%8A%D8%A7%D9%86%D8%A9_%D9%88%D9%81%D9%88%D8%B1%D9%85%D8%A7%D8%AA_%D8%A7%D9%84%D9%84%D8%A7%D8%A8%D8%AA%D9%88%D8%A8%D8%A7%D8%AA_%D8%A7%D9%84%D9%82%D8%AF%D9%8A%D9%85%D8%A9_%D9%88%D8%A7%D9%84%D8%AC%D8%AF%D9%8A%D8%AF%D8%A9/), December 2026
25. Ijjad, [payment gateway fees](https://www.ijjad.com/payment-gateway-fees-saudi-arabia-2026), 4 December 2026
26. Saudi Seller Hub, [Tabby and Tamara fees](https://saudisellerhub.com/tabby-tamara-fees-sellers/), 24 October 2026
27. Middle East Ecom, [Tabby vs Tamara](https://middleeastecom.com/payments/bnpl/tabby-vs-tamara/), 26 October 2026
28. Tap, [Tabby FAQs](https://support.tap.company/en/support/solutions/articles/153000140167-tabby-faqs-%E2%81%89%EF%B8%8F), no date shown
29. Tamara, [merchant terms](https://tamara.co/en-sa/merchant-terms-and-conditions), clauses 3.6 and 4.3
30. ZATCA, [VAT registration](https://www.zatca.gov.sa/en/eServices/Pages/eServices_002.aspx), no date shown
31. SJB, [e-invoicing wave 25](https://www.sjb.sa/en/blog/%D8%B1%D9%88%D9%89-sjb-13/zatca-e-invoicing-wave-25-who-must-integrate-with-fatoora-by-1-february-2027-215), 2026
32. Al Shathri Law, [Consumer Protection Law](https://alshathrilaw.com/en/blog/consumer-protection-law/), 2026
33. Recording Law, [Saudi data privacy laws](https://www.recordinglaw.com/world-laws/world-data-privacy-laws/saudi-arabia-data-privacy-laws/), 2026
34. Clyde & Co, [data protection law becomes enforceable](https://www.clydeco.com/en/insights/2024/09/saudi-arabia-s-personal-data-protection-law-become), September 2024
35. Clyde & Co, [draft amendments](https://www.clydeco.com/en/insights/2026/10/sdaia-publishes-draft-amendments-to-the-pdpl), October 2026
36. MISA, [Law of Payments and Payment Services](https://misa.gov.sa/app/uploads/2025/08/Law-of-Payments-and-Payment-Services.pdf), Articles 4 and 12
37. Moyasar, [platforms and marketplaces](https://moyasar.com/en/solutions/platforms-and-marketplaces/), no date shown
38. Mondaq, [Ajeer programme rules](https://www.mondaq.com/saudiarabia/outsourcing/1738708/new-mhrsd-rules-on-outsourcing-non-saudi-labour-through-the-ajeer-program-implemented-as-of-26-january-2026), 2026

## 14. Open questions
| # | Question | Owner | Status |
|---|---|---|---|
| Q1 | How do target companies get help today, how often, and at what cost? (Q5 in the Idea Brief) | Moaaz, through interviews | Partly answered: market prices found, real customer spending not known |
| Q2 | What would technicians in Riyadh pay each month, and for how many jobs? | Moaaz, through interviews | Open |
| Q3 | The four points in section 9 | Moaaz, with a professional | Open, needed before the related parts are built |
| Q4 | Plan prices and limits, partner fee and margin | Moaaz | To decide in phase 03 |

**Short interview guide**

Companies and schools:
1. What was your last computer or printer problem, and who fixed it?
2. What did it cost, and how long did you wait?
3. How many times did this happen in the past year?
4. What do you do with old devices?
5. Would you pay a monthly amount for a set number of visits? What amount feels fair?

Technicians:
1. How do you find customers today, and how many free days do you have in a month?
2. How many jobs a month would make a subscription worth it?
3. What monthly fee and share of each job would you accept?
4. Would you cover your own work for a year?
