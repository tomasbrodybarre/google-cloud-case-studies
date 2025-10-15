\# Driving a Product-Led Growth Strategy with Agile, Scrappy Analytics



\### The Challenge: A Sudden Strategic Pivot with No Data to Guide It



Leadership initiated a high-stakes pivot to a \*\*Product-Led Growth (PLG)\*\* strategy for one of our flagship enterprise security products, Security Command Center (SCC). The goal was to rapidly increase our cross-sell with other Google Cloud Platform products by expanding our Pay-As-You-Go (PayGo) business model to meet ambitious new revenue targets. While the strategic direction was set, the data and analytics team was caught flat-footed, since we had prioritized building infrastructure for contract customers, who at the time accounted for 90%+ of our revenue. We had no existing infrastructure to answer the most fundamental PLG questions:



\* Which in-product channels are most effective at driving new trials?

\* What is the conversion rate from a free trial to a paid customer?

\* Which user personas are most likely to upgrade?



The business needed answers immediately to inform the new strategy, but our data was siloed across front-end UI logs and back-end billing systems, with no easy way to connect them. A traditional, long-term data engineering project would be too slow. We needed to be \*\*agile, scrappy, and deliver insights now.\*\*



\### My Role \& Approach: From Zero to Actionable Insights in Weeks



I was parachuted into this initiative from a different product. I immediately took a pragmatic, iterative approach focused on speed-to-insight over perfect solutions. I recognized that "good enough" data today was far more valuable than perfect data in six months.



\*\*1. Establishing the Framework \& Scoring Quick Wins\*\*

First, to create alignment amidst the chaos, I co-authored the foundational \*\*SCC PLG Metrics Plan\*\*. This document established a shared language for the cross-functional team, defining our core measurement pillars: \*\*Discovery\*\* (entry points), \*\*Transition\*\* (upgrades), and \*\*Expansion\*\* (increased spend). Simultaneously, I dove into the messy, existing data to find immediate, high-value insights. By analyzing raw UI logs, I identified the \*\*two existing product surfaces that were generating most of the user interest in SCC Premium\*\*, making them prime candidates for our first PLG experiments. This initial analysis gave the product team a data-driven starting point while the analytics team worked on a more robust solution.



\*\*2. Building a Scrappy, Extensible Funnel Data Stack\*\*

To track our first major PLG experiment—a 30-day free trial offered through the setup flow for one of the major infrastructure products—I had to get creative. There was no single source of truth for trial conversion.



\* \*\*Conceptually operationalizing PLG:\*\* I first conceptually mapped out the events associated with the discovery, transition, and expansion steps, highlighting that the order between these steps were not necessarily fixed, showcasing a discrepancy between leadership assumptions and the real world, whilst focusing on the most likely flow, whilst making explicit that these relied on some simplifying assumptions.

\* \*\*Stitching Data Together:\*\* I built a pipeline that manually joined sparse \*\*front-end client-side events\*\* (a user clicking "start trial") with disconnected \*\*back-end entitlement and billing data\*\* (a project ID associated with a new SCC Premium charge after 30 days). This was the first time the SCC PLG working group could connect a UI action to a revenue outcome.

\* \*\*An Agile Funnel Definition:\*\* To make this process scalable for future experiments, I designed a lightweight and extensible funnel tracking system. Instead of waiting for complex engineering instrumentation, I used a simple \*\*Google Sheet to define funnel steps\*\*, which was then ingested and joined to the raw event data via SQL. This "lo-fi" approach empowered the team to define and track new PLG funnels in hours, not weeks. It had the added advantage that less data savvy people could easily manipulate the table to answer their own follow-up questions.



\*\*3. Delivering Insights that Shaped the Roadmap\*\*

This scrappy data foundation immediately began producing critical insights that directly influenced the PLG strategy.



\* \*\*Proving the Value of Free Trials:\*\* My analysis of the infrastructure product trial was the first hard evidence that free trials were a powerful conversion tool. We found a \*\*remarkably high conversion rate\*\* from trial to paid PAYG, which gave leadership the confidence to make free trials a cornerstone of the entire PLG strategy.

\* \*\*Prioritizing the Product Roadmap:\*\* By quantifying the conversion potential of different entry points, my analysis provided a clear, data-driven recommendation to the UX and Product teams: \*\*prioritize building trial experiences in the product surfaces touched by the greatest number of customers.\*\* This focused our limited resources on the highest-impact opportunities.

\* \*\*Informing Persona-Based Targeting:\*\* Further analysis revealed key behavioral differences between users who converted and those who didn't, providing the first inputs for a \*\*persona-based targeting strategy\*\* to guide future marketing and in-product nudges.



\### Impact: Data-Driven Confidence in a Time of Uncertainty



My agile and pragmatic approach provided the clarity and direction the team needed during a critical strategic pivot. By prioritizing speed and embracing "scrappy" solutions, I delivered a foundational PLG analytics framework that:



\* Provided the first-ever measurement of our PLG funnel, giving leadership immediate visibility into the performance of their most important strategic initiative.

\* Directly influenced the product roadmap, ensuring that engineering and design efforts were focused on the highest-impact customer journeys.

\* Created a scalable and agile analytics system that allowed the team to rapidly measure and iterate on new PLG experiments, accelerating our ability to learn and grow.

