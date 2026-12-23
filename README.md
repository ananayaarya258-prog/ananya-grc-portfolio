# ananya-grc-portfolio
Governance, Risk and Compliance (GRC) is a structured way to align IT with Business Goals while managing risks and meeting all industry and government regulations.. This repository brings together my hands-on GRC and security projects, supported by a technical background in cyber security.
# What is GRC?

Governance, Risk and Compliance (GRC) is a structured way to align IT with business goals while managing risk and meeting industry and government regulations.

## Why do we need GRC?

Imagine a city with no traffic rules. Drivers choose their own side of the road, ignore junctions and drive at any speed they like. The result is accidents, traffic jams and constant confusion.

Traffic rules fix this. Everyone knows what is allowed, the risk of accidents falls and someone checks that the rules are followed.

An organisation works the same way. It needs clear rules, a way to spot danger early and checks to confirm that everyone complies. That is what GRC provides.

| On the road | In an organisation |
|---|---|
| Authorities set the traffic rules | **Governance** sets policies and responsibilities |
| Sharp bends and busy crossings are identified and made safer | **Risk management** identifies threats and reduces them |
| Police check that drivers follow the rules | **Compliance** checks that laws and standards are followed |

## The three parts of GRC

### Governance
The rules, policies, roles and processes that a company uses to direct its work, assign accountability and achieve its business goals.

### Risk management
The process of identifying risks, assessing how likely and how serious they are, and deciding how to handle them: reduce, transfer, avoid or accept.

### Compliance
The act of following laws, regulations, standards and contractual requirements, and keeping evidence to prove it.

> **In one line:** Governance sets the direction, risk management finds what could go wrong, and compliance confirms that the requirements are met.

## Example: an Indian IT company and the GDPR

An Indian IT company has the people, processes and technology to serve a European client. The work involves personal data of people in Europe, which is protected by the **General Data Protection Regulation (GDPR)**.

1. **Governance:** Management appoints a Data Protection Officer (DPO) to advise on GDPR and monitor compliance. Management approves the data protection policies and remains accountable.
2. **Risk assessment:** The company, guided by the DPO, checks how personal data is collected, stored, accessed and transferred, and where it could be exposed.
3. **Treatment:** Gaps are fixed with controls such as access restrictions, encryption and a breach response procedure.
4. **Compliance:** The company signs the required data processing and transfer agreements, keeps records and reviews its controls regularly.
5. **Awareness:** Employees do not need to be GDPR experts, but everyone who handles personal data needs training on their responsibilities.

*A DPO is mandatory only in certain cases under Article 37 of the GDPR, though many organisations appoint one voluntarily.*

## Case study: the Equifax data breach (2017)

### Background
Equifax is one of the largest credit reporting agencies in the United States. It holds sensitive financial and identity data on hundreds of millions of people.

### Timeline

| Date | Event |
|---|---|
| March 2017 | A critical flaw in Apache Struts (CVE-2017-5638) is disclosed and a patch is released. Equifax is alerted but fails to patch an affected system, its online dispute portal. |
| May 2017 | Attackers exploit the flaw and enter the network. |
| May to July 2017 | They remain undetected for about 76 days, find stored usernames and passwords, move into other databases and steal data. |
| 29 July 2017 | Equifax renews an expired certificate on a traffic monitoring device and notices suspicious traffic. |
| 7 September 2017 | Equifax announces the breach. |

### Impact
- About **147 million people** were affected, mostly in the US, with some in the UK and Canada.
- Exposed data included names, dates of birth, Social Security numbers, addresses and, for some people, driving licence and payment card numbers.
- The CEO, CIO and Chief Security Officer left the company.
- In 2019, Equifax agreed to a settlement of at least **US$575 million**, potentially up to US$700 million.
- The UK Information Commissioner's Office fined it **£500,000**.
- In 2020, the US Justice Department charged four members of China's military over the attack.

### What went wrong

| GRC area | Failure |
|---|---|
| Governance | Unclear ownership; security policies were not properly enforced |
| Risk management | Incomplete asset inventory and weak patch management left a known critical flaw open |
| Security controls | Poor network segmentation and passwords stored in readable files |
| Monitoring | A certificate expired for about 19 months, so encrypted traffic was not inspected |
| Compliance | Internal audit findings on patching were not adequately followed up |

### Lessons learned
1. Give every system and risk a named owner.
2. Keep a complete inventory of IT assets.
3. Patch critical flaws quickly and verify that the patch worked.
4. Segment networks and protect stored credentials.
5. Track certificates and monitoring tools.
6. Follow up audit findings until they are closed.

A US House Oversight Committee report concluded in 2018 that the breach was entirely preventable.

## References
- US House Committee on Oversight and Government Reform, *The Equifax Data Breach* (December 2018)
- US Government Accountability Office, GAO-18-559 (August 2018)
- US Federal Trade Commission, Equifax settlement announcement (July 2019)
- Regulation (EU) 2016/679 (GDPR)
