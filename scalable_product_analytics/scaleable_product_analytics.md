\# Architecting a Scalable Product Analytics Foundation for Google Cloud Security



\### Challenge: Overcoming a Fragmented and Incomplete Data Landscape



When I began focusing on the SecOps portfolio in Google Cloud, the data landscape for tracking product usage was fragmented, incomplete, and difficult to navigate. Key business and product questions about the entire customer lifecycle—from ingestion and rule creation to detections and incident response—were nearly impossible to answer reliably. This fragmentation led to several critical symptoms:



\* \*\*Lack of a Single Source of Truth:\*\* Different teams relied on different, often conflicting, data sources, leading to a lack of trust in analytics and wasted effort reconciling discrepancies.

\* \*\*Inability to Track the Full User Journey:\*\* It was impossible to track a customer's activity across essential product components (that used to be different products), and the various user interfaces.

\* \*\*Blocked Strategic Initiatives:\*\* High-priority goals, such as measuring customer value and tracking the adoption of core features like case management and automation, were completely blocked by inaccessible or non-existent data.

\* \*\*Inefficient, Repetitive Work:\*\* Each new analysis required a significant, bespoke data engineering effort to stitch together disparate sources, a process that was not scalable and was fraught with errors.



The organization needed to move from ad-hoc, reactive data pulls to a proactive, scalable, and trustworthy analytics foundation.



\### My Role \& Approach: From Audit to Architecture



As the lead data professional on the team, I took the initiative to drive the solution from strategy to execution. My approach was to build a durable, long-term foundation rather than continuing to create one-off dashboards on shaky data.



1\.  \*\*Audit and Stakeholder Alignment:\*\* I began by auditing the existing data sources and meeting with key stakeholders across Product Management, Engineering, and UX. This process confirmed the systemic nature of the problem and helped build a coalition of partners who were invested in finding a foundational solution.

2\.  \*\*Strategic Vision \& Design:\*\* I co-authored two strategic documents: A vision document about what a productionized data pipeline would look like and what it would allow us to accomplish, and a formal Technical Design Document (TDD) that proposed a new, centralized data architecture that would allow us to enact the vision. The core principle was to create a set of curated, well-structured "source of truth" tables within a central warehouse. This architecture was designed not to solve every data gap at once, but to "create a universe with known unknowns," allowing leadership to reason effectively about where to invest engineering resources.

3\.  \*\*Prioritization and Phased Execution:\*\* Recognizing the scope of the project, I stack-ranked the development of these source-of-truth tables as my top priority for the upcoming quarters, prioritizing long-term value over immediate, superficial wins. The TDD laid out a clear roadmap, using a status system (Green, Yellow, Red) to track progress and blockers for each component of the user journey.



\### The Solution: A Unified Data Model for SecOps



The technical design document I co-authored served as the blueprint for transforming the SecOps data ecosystem. The new architecture organized data logically around the core user journey and established clear ownership. The key components of the solution included:



\* \*\*Centralized "Source of Truth" Tables:\*\* I designed and implemented a series of fact and dim tables in the central data mart. These tables transformed raw, messy upstream data into clean, vetted, and analysis-ready datasets structured around key \*\*Entities\*\* (including customers, environments, and users), \*\*Product Areas\*\* (including Ingestion, Rules, Detections, and Search), and \*\*Surfaces\*\* (UI and API).

\* \*\*Robust Data Pipelines:\*\* I built and managed the PLX workflows that populated these tables, creating a reliable and automated data pipeline from the engineering source tables to our curated analytics layer.

\* \*\*Clear Documentation and Ownership:\*\* The TDD served as a central, living document that mapped out data flows, identified parent tables, specified PM and Eng partners for each data area, and tracked known data source issues and bugs.



\### Impact and Outcomes: Enabling Data-Driven Product Strategy



This foundational work fundamentally shifted the organization's ability to leverage data. Instead of being a bottleneck, the data infrastructure is now an enabler for strategic decision-making.



\* \*\*Unlocked Critical Product Insights:\*\* We moved multiple core analytics areas from a "Red" or "Yellow" status to "Green," enabling reliable and systematic usage tracking for features that had previously suffered from incomplete, unreliable, or missing data. More importantly, for the first time we could track usage across the product life cycle (how long did it take this customer to start ingesting data after their environment was set up? How long did it take them to set up detections after they started ingesting data?) This allowed PMs to confidently measure the usage of core product functionality and Customer Health to systematically identify at-risk customers.

\* \*\*Created a Path to Measuring Customer Value:\*\* The architecture provided a clear plan to resolve our most critical data gap—tracking case remediation and automation. This work, previously impossible, is now a top-line goal with a clear technical path forward.

\* \*\*Established a Scalable Foundation:\*\* By investing in the data architecture, we created a reusable foundation that now supports numerous downstream analyses and dashboards, such as Customer Onboarding Health and deep dives into feature launches and strategic initiatives, including causal analyses assessing the impact of new features. This has dramatically increased the velocity and reliability of the entire product analytics function.

\* \*\*Influenced Engineering Priorities:\*\* The process of creating the TDD surfaced numerous upstream data quality bugs and missing telemetry, and identified the correct owners of these issues. By systematically tracking and enforcing data ownership, and documenting issues and their business impact, we successfully influenced engineering roadmaps to prioritize fixes and new instrumentation.

