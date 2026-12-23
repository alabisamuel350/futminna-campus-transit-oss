# Business Model: FUTMinna Campus Transit OSS

## 1. Project Summary

FUTMinna Campus Transit OSS is an open-source shuttle tracking API and mobile client. It started at the Federal University of Technology, Minna, and is designed to be deployed across Nigerian universities. This document evaluates two ways to sustain the project financially while protecting its intellectual property (IP) and keeping the trust of its community.

## 2. The Nigerian Market Context

- **Tight university budgets:** Most public universities have limited IT budgets and long procurement processes, so expensive licenses are hard to sell.
- **Naira pricing risk:** Foreign-currency subscription prices become unpredictable when the exchange rate moves, so pricing should be in naira.
- **Unreliable power and data:** The mobile client must work on low bandwidth, and the platform should tolerate outages.
- **Data protection:** Student location and travel data is personal data, so deployments must follow the Nigeria Data Protection Act 2023.
- **Skills gap:** Many universities lack staff to host and maintain software themselves, which creates demand for managed services and support.

## 3. Strategy A: Open-Core

**How it works:** The core platform (shuttle tracking API, basic mobile client, map view) is released as open source. Advanced features for institutions are sold under a commercial license, such as single sign-on (SSO) with the university portal, analytics dashboards, audit logs, multi-campus management, and SMS notifications.

**Strengths**
- Universities can try the core for free, which removes the biggest barrier to adoption.
- Students and developers contribute to the core, which improves quality at no cost.
- Revenue comes from institutions that need advanced features, not from individual students.

**Weaknesses**
- Deciding which features are "core" and which are "paid" can upset contributors if useful features are moved behind a paywall.
- The project must maintain two feature sets.
- Universities with weak budgets may never pay and simply use the free core.

**IP protection:** The core is released under AGPLv3, so anyone who runs a modified version as a network service must share their changes. The paid modules are kept in a separate private repository under a commercial license. Contributors sign off their commits (Developer Certificate of Origin), and the project name and logo are protected as a trademark policy, so forks cannot pretend to be the official product.

**Community trust:** The project publishes a clear promise that existing core features will not be moved behind the paywall, and it lists what is core and what is paid in the README.

## 4. Strategy B: Managed SaaS and Support

**How it works:** The entire software stays open source. Revenue comes from services: hosting the platform for each university, providing a support agreement with response times (SLA), staff training, custom integrations with existing student portals, and onboarding new campuses.

**Strengths**
- Matches the market's biggest gap, which is the lack of staff to run the software.
- No feature is hidden, so trust with the community is high.
- Revenue is recurring (monthly or per-term fees in naira).
- Universities that prefer to self-host can still do so for free.

**Weaknesses**
- Revenue grows with the number of customers, and hosting and support take people and money.
- Cloud costs and power or connectivity problems affect the service.
- A competitor could host the same open-source code and undercut the price.

**IP protection:** The code is AGPLv3, so competitors who host a modified version must publish their changes. The official brand, trademark and domain name stay with the project, so customers can tell the official service apart from copies. Customer data is stored only in agreed locations and handled under data protection rules.

**Community trust:** All code stays open. Pricing is published, and universities can leave at any time with a full export of their data.

## 5. Comparison

| Factor | Open-Core | Managed SaaS and Support |
|---|---|---|
| Main income | Paid advanced features | Hosting, support, training |
| Fit with Nigerian universities | Good for institutions with larger budgets | Good for universities lacking IT staff |
| Community trust | Medium (risk of paywall disputes) | High (all code open) |
| IP protection | License split plus trademark | AGPLv3 plus trademark |
| Cost to run | Lower (maintain two feature sets) | Higher (servers and support staff) |
| Revenue stability | Medium | Higher (recurring fees) |

## 6. Recommendation

Start with **Managed SaaS and Support** (Strategy B). It fits the main need of Nigerian universities, which is that they want a working system without the staff to run it, and it keeps the project fully open, which builds trust with student contributors. After the project has several paying campuses, add **open-core modules** (Strategy A) for institutions that need advanced features such as SSO and analytics, with a public promise that the core stays free.

## 7. Risks and Next Steps

- Run a pilot at one campus and collect feedback.
- Publish pricing in naira.
- Add a privacy policy and data handling notes before collecting student location data.
- Review the license and trademark plan with a lawyer before accepting paying customers.