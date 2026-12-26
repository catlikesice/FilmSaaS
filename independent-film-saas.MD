Independent Film Distribution SaaS --- Discovery Brief
Status: Concept / pre-validation · December 2026
1. Objective
Develop a collaborative B2B SaaS product that helps independent film producers and distributors find commercial partners, reduce acquisition friction and generate revenue. Avoid debt collection, adversarial royalty auditing and enforcement as core activities.
2. Primary problem hypothesis
Independent distributors spend excessive time identifying, evaluating and acquiring suitable films, while producers struggle to reach relevant buyers. Existing marketplaces may not adequately serve smaller companies. This is a hypothesis, not a verified market gap.

Initial customer: Independent distributors and sales agents acquiring feature films in the UK. Producers are the supply-side users. European expansion is a later hypothesis.

Value proposition: Find acquisition-ready independent films that match your commercial requirements, with less manual searching and administration.
3. Alternative problems to test
  Problem                             Possible solution                                   Buyer
  Unsold territorial rights           Rights availability and licensing matching          Producers / sales agents

  Incomplete film delivery packages   Delivery readiness checklist and asset management   Distributors

  Risky theatrical releases           Advance demand validation                           Cinemas / distributors

  Fragmented release marketing        Shared campaign management                          Distributors
Limited exhibition opportunities    Alternative screening marketplace                   Rights holders / exhibitors
Prioritise the problem with demonstrated frequency, financial impact, inadequate alternatives and willingness to pay.
4. Competitor research backlog
- [ ] Filmhub --- digital distribution and revenue reporting: https://filmhub.com
- [ ] RightsTrade --- film licensing marketplace: https://rightstrade.com
- [ ] Kinema --- alternative exhibition: https://kinema.com
- [ ] GATHR --- demand-led screenings: https://gathr.com
- [ ] Eventive --- screening infrastructure: https://eventive.org
- [ ] Investigate UK Independent Cinema Office: https://www.independentcinemaoffice.org.uk
Verify current offerings, pricing, eligibility, buyer workflows, customer reviews and gaps. Do not assume a missing feature means unmet demand.
5. Customer discovery
Target 15 distributors/sales agents and 15 producers initially. These are proposed targets, not completed interviews.
Interview questions
1. Walk me through the last film you acquired or attempted to sell.
2. Where did you find the counterparty? What tools did you use?
3. Which step took longest, and what did it cost in time or money?
4. How often does this problem occur?
5. What information is typically missing when assessing a film?
6. What existing software or services do you pay for? What is inadequate?
7. What happened the last time an acquisition or sale fell through?
8. Who approves software purchases and what budget is available?
9. Would you test a manual matching service with a real project?
10. What would need to happen for you to pay for it?
Record role, company size, acquisition frequency, actual examples, current spending, quantified pain, alternatives and pilot commitment. Obtain consent before recording interviews.
6. Concierge pilot (before building software)
- [ ] Recruit three distributors with explicit acquisition requirements.
- [ ] Recruit ten producers with available films and permission to share metadata.
- [ ] Create a private catalogue using a spreadsheet or simple database.
- [ ] Match films manually against buyer requirements.
- [ ] Arrange introductions with mutual consent.
- [ ] Measure relevance, time saved, qualified enquiries and willingness to pay.
Proposed go/no-go criteria: at least five distributors independently report the same recurring pain; three agree to a pilot; at least two indicate credible paid demand (ideally a paid pilot); manual matching generates qualified enquiries. Revisit thresholds based on interview evidence.
7. MVP scope (only after validation)
Producer workflow
- Company registration and basic verification.
- Film profile: title, synopsis, genre, runtime, language, completion status, country, year, trailer and secure screener link.
- Declare available rights by territory, medium and period; identify authorised rights holder.
- Receive and respond to qualified acquisition enquiries.
Distributor workflow
- Company registration and verification.
- Specify acquisition criteria (genre, territory, language, format, release window).
- Search, filter and shortlist matching films.
- Request access to screeners and initiate commercial enquiries.
- Track acquisition pipeline and notes.
Administration
- Review listings and verification requests.
- Manage access, reports, disputes and audit logs.
- Track matching and conversion metrics.
Out of scope initially
Streaming infrastructure, automated legal contracts, escrow, royalty collection, debt recovery, payment processing, AI revenue predictions and public ticketing. Commercial agreements and payments can remain directly between parties during the pilot.
8. Technical starting point
Suggested stack, subject to developer preference: Next.js/TypeScript, PostgreSQL, managed authentication and private object storage for permitted assets. Use external secure screener links initially. Implement role-based access, server-side validation, access logs, backups and deletion workflows.

Core entities: organisations, users, films, rights_availability, acquisition_requirements, matches, enquiries, shortlists and audit_events. Rights records should distinguish territory, medium, exclusivity, start/end dates and verification status. Self-declared availability is not proof of ownership.
9. Commercial model
Test buyer subscriptions first, with free basic producer listings to reduce supply friction. Illustrative pricing experiments: £49, £99 and £199 per distributor per month, depending on workflow value. These are unvalidated prices. Avoid transaction commissions until deal tracking, contractual responsibilities and customer acceptance are understood.

Metrics: time to qualified match, qualified enquiries per active buyer, enquiry-to-deal conversion, repeat usage, paid pilot conversion, retention and acquisition cost. Do not confuse catalogue size with commercial traction.
10. Legal and operational considerations
- Verify authority to list films and share screeners; avoid representing unverified rights as guaranteed.
- Protect confidential screeners and commercial information; obtain appropriate permissions.
- Assess UK GDPR obligations, privacy notices, retention and data processing agreements.
- Obtain specialist legal advice before facilitating binding licensing contracts or handling funds.
- Define intermediary role, liability, complaints and takedown processes.
11. First 30 days
  Week   Deliverable
  1      Competitor matrix, interview script, prospect list
2      Initial interviews and evidence-based problem ranking
3      Remaining interviews and manual matching pilot recruitment
4      Pilot results, pricing feedback and go/no-go decision
12. Decision log
  Decision                                                 Status
  Collaborative rather than adversarial positioning        Confirmed preference

  Distributor acquisition matching as initial hypothesis   Proposed

  UK-first geography                                       Proposed

  Subscription-first revenue model                         Proposed

  Product name                                             Undecided
Build MVP                                                Pending validation
13. Immediate next action
Create a list of independent distributors and sales agents, contact the first ten for discovery interviews, and document actual acquisition workflows before writing production code.
