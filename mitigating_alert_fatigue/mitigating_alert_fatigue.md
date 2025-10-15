\# Taming the Noise—A Data-Driven Strategy to Combat Alert Fatigue



\### The Challenge: When More Data Creates Less Security



For any security product, the ultimate goal is to help customers identify and remediate risks. However, our Security Command Center (SCC) platform was facing a critical, and common, industry-wide challenge: \*\*alert fatigue\*\*. Our customers, particularly our largest enterprise accounts, were being overwhelmed by a massive volume of low-fidelity security alerts, known as "findings." This "finding overload" was a core customer pain point with severe consequences:



\* \*\*Inability to Prioritize:\*\* With tens of thousands—and in some cases, millions—of active findings, security teams were unable to distinguish real threats from low-impact noise.

\* \*\*Eroding Trust:\*\* The sheer volume of findings led customers to mute entire categories of alerts, creating dangerous blind spots and eroding their trust in the product's ability to surface what truly matters.

\* \*\*Increased Risk:\*\* When everything is a high-priority alert, nothing is. The risk of a genuine, critical threat being lost in the noise was unacceptably high.



The business needed to shift its value proposition from simply \*detecting\* issues to helping customers \*prioritize and remediate\* the most critical risks. To do this, we first needed to deeply and quantitatively understand the problem.



\### My Role \& Approach: Establishing a Data-Driven Foundation



As the lead data person, I initiated and drove a multi-quarter effort to diagnose this problem and influence the long-term product strategy to address it. This work was a proof-of-concept of the \*\*"Metrics that Matter" (MtM)\*\* program, a cross-product, cross-functional initiative I helped lead to establish a standardized framework for product health across the security portfolio. My approach was to move from anecdotal customer feedback to a robust, quantitative understanding that could guide engineering and product decisions.



\*\*Phase 1: Diagnosing the Problem at Scale\*\*

The first step was to build the foundational metrics and dashboards to measure the full extent of the finding volume problem. I developed a suite of analytics focused on \*\*Finding Volume\*\* and \*\*Median Time to Remediation (MTTR)\*\*. This initial diagnostic work, presented regularly to product leadership, revealed several critical insights:



\* \*\*Finding Volume is Extremely Heavy-Tailed:\*\* A small fraction of our customers were experiencing a disproportionately massive volume of findings. The median customer might see a manageable number of alerts, but our largest and most valuable accounts were drowning in them. This explained why the problem was so acute for our enterprise segment.

\* \*\*A Few "Noisy" Findings Dominated:\*\* The data showed that a handful of specific finding types were responsible for the vast majority of the total volume, often accounting for over 90% of all alerts for a given customer.

\* \*\*Customers Were Ignoring Critical Alerts:\*\* The MTTR analysis showed that while the noisiest findings were often remediated quickly (or muted), many high-severity threats had very poor remediation rates. This was hard evidence that the noise was directly interfering with our customers' ability to address genuine risks.



\*\*Phase 2: From Diagnosis to a Strategic Solution\*\*

Armed with this clear, quantitative evidence, I moved from diagnosis to prescription. I presented these findings to senior leadership, including the VP of Cloud Security, to build a business case for a multi-pronged solution.



\* \*\*Short-Term Mitigation: Intelligent Filtering:\*\* The most immediate impact came from using the data to identify the noisiest detectors. This analysis provided a clear, data-backed priority list for the engineering team to implement better default filtering, which resulted in a significant and immediate reduction in overall finding volume, especially for the critical and high severity findings.

\* \*\*Long-Term Strategy: Compound Findings:\*\* The more strategic solution was to fundamentally change how we presented risk. Instead of surfacing thousands of atomic, low-context alerts, I worked with PM to write a proposal for grouping them into "Compound Findings"—single, actionable cases that represent a higher-level threat scenario (e.g., a potential "Service Account Compromise"). I conducted a large-scale analysis on historical data to simulate the impact of this approach. The results were dramatic: this "compound finding" model had the potential to \*\*reduce finding volume by orders of magnitude (over 99%)\*\* while simultaneously increasing the fidelity and actionability of each alert. These compound findings informed a new construct in the Security Command Center, and impacted grouping strategies for adjacent products in the portfolio.



\### Impact: Shifting the Product from a Detector to a Prioritizer



This body of work fundamentally shifted the product's direction and established quantitative user experience research (product data science) as a critical partner in strategic planning.



\* \*\*Directly Influenced the Roadmap:\*\* The analysis provided the quantitative validation needed for leadership to greenlight "Compound Threats" (that over time transformed into, "Issues") as a core pillar of the long-term product strategy for Security Command Center.

\* \*\*Delivered Immediate Customer Value:\*\* The data-driven improvements to filtering provided immediate relief to customers struggling with alert fatigue, improving the product's usability and trustworthiness.

\* \*\*Established a Framework for Success:\*\* The "Metrics that Matter" dashboards became the enduring system for monitoring the health of our security products, enabling us to track the ongoing impact of these initiatives and identify new opportunities to reduce customer friction.

