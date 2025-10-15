\# Creating a Data-Driven Framework to Measure and Improve Customer Onboarding



\### The Challenge: A High-Stakes Initiative Flying Blind



The business had launched \*\*"Project OneDay,"\*\* a major, cross-functional strategic initiative to streamline and accelerate new customer onboarding. While the goal was clear—get customers to value faster—a critical piece was missing: \*\*we had no way to measure success.\*\* The concept of "onboarding health" was ambiguous and undefined. We lacked the basic data infrastructure to answer fundamental questions:



\* How long does it take customers to complete key onboarding milestones?

\* Where are the biggest points of friction and drop-off in the onboarding journey?

\* Are the product changes we're making under Project OneDay actually improving the customer experience?



Our data was fragmented across dozens of raw, disconnected tables, making it impossible to get a coherent, customer-level view of the onboarding process. The project was flying blind, and leadership needed a data-driven framework to guide the strategy.



\### From Foundational Research to a Production Data Solution



As the lead data person on the project, I was tasked with defining, measuring, and monitoring onboarding health to evaluate the impact of Project OneDay. I designed a multi-phase project to transform our scattered data into a strategic asset that would directly inform product strategy. My approach involved extensive cross-functional leadership, partnering with Product Managers, UX, and Engineering to build consensus and drive the project from conception to launch.



\*\*Phase 1: Defining "Success" and Mapping the Data Journey\*\*

Before building anything, we first had to define what a "successfully onboarded" customer looked like.



\* \*\*Defining the North Star:\*\* I led a foundational analysis of our most mature and healthy customers to establish a data-backed definition of success. This research revealed that \*\*data diversity\*\*—ingesting a critical mass of logs from distinct categories like Cloud, Endpoint, Network, and IAM—was a key differentiator. This "diverse ingestion" metric became the North Star for the entire initiative.

\* \*\*Mapping the Data Landscape:\*\* I conducted a comprehensive mapping exercise to identify every critical milestone in the customer journey, from initial instance provisioning to first UI login, first data ingestion, and first detection. For each milestone, I worked with engineering partners to locate the corresponding raw data signals, creating a definitive blueprint of our existing data assets and identifying critical gaps.



\*\*Phase 2: Building the Foundational Data Architecture\*\*

The data map became the blueprint for a new, centralized data architecture designed to provide a single source of truth for the onboarding journey.



\* \*\*Designing a Scalable Data Model:\*\* I designed and authored the technical specifications for a suite of new tables. This included staging tables to ingest and clean the raw, event-level signals, and a final, customer-centric \*\*Time-to-Value (TTV) mart table\*\*. This mart aggregated every milestone into a single row per customer, making complex time-series analysis simple and efficient.

\* \*\*Driving Technical Implementation:\*\* I built the robust, automated data pipelines required to populate these tables. A key part of my role was navigating organizational complexity to secure engineering ownership and long-term maintenance for previously unsupported raw event-level data sources, ensuring the long-term reliability of our new data foundation.



\*\*Phase 3: Delivering Insights and Driving Action with the Onboarding Health Dashboard\*\*

With the trusted data foundation in place, I developed and launched the \*\*SecOps Onboarding Health Dashboard\*\*, the capstone of the project. This dashboard provided the first-ever holistic view of our onboarding funnel and immediately surfaced critical, previously invisible insights that drove product action:



\* \*\*Identified Critical User Friction:\*\* The data revealed a massive drop-off between customers who ingested their \*first\* data source and those who achieved \*diverse\* data ingestion (a drop of approx 50 percentage points!). This pinpointed a major area of friction and guided the Product team to prioritize improvements in the Content Hub to nudge customers toward greater data diversity.

\* \*\*Quantified a Major Pain Point:\*\* The dashboard highlighted silent failures when creating new data feeds (misconfigured feeds did not ingest data and did not raise an error). This validated long-standing qualitative feedback and provided the business case needed to prioritize engineering work on improved error handling and self-service troubleshooting.



\### Impact and Business Value



This project transformed our ability to understand and improve the new user experience, providing the data-driven guidance Project OneDay needed to succeed.



\* \*\*Enabled Data-Driven Strategy:\*\* The dashboard and its underlying data mart became the single source of truth for measuring the success of a core strategic initiative, aligning leadership, Product, and Engineering around a common set of facts.

\* \*\*Created a Durable Data Asset:\*\* The data architecture I designed was not a one-off solution. It became a scalable and trusted foundation that now supports numerous ongoing analyses of customer health, product usage, and churn prediction.

\* \*\*Directly Influenced Product Roadmap:\*\* The insights generated by this work led directly to the prioritization of new features and improvements aimed at reducing customer friction, ultimately creating a smoother and more effective onboarding experience.

