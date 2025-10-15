# Measuring the Causal Impact of Auto-Extraction on Customer Support Load

### Challenge: High Customer Friction and Support Costs for a Core Feature

**The Business Problem:** Businesses use Security Information and Event Management systems (SIEMs) to centralize all of their security relevant-logs into a single centralized repository so that they have visibility into all risks across the organization. In order to achieve this birds eye view they need to ingest all of their logs and then parse them to follow a standard schema, so that the same detection logic can be applied to events from all different sources. Thus efficient parsing is a critical prerequisite to get value from a SIEM. However most customers lack the inhouse expertise to build their own parsers, and due to the sheer variety and complexity of customer log data, building and maintaining parsers for every data source is unsustainable for the Google engineering team. This gap between customer needs and our capacity to deliver resulted in a major source of customer friction: users would file parser support tickets that often had long resolution times, leading to frustration.

**The Intervention:** To address this, we launched "auto-extraction," a new feature designed to automatically extract fields from log sources, providing a self-service alternative to filing a support ticket.

**The Research Question:** As the quantitative user experience researcher, I was tasked with answering the critical business question: Did the launch of auto-extraction have a causal impact on reducing parser support tickets? Answering this would validate the feature's strategy and quantify its value in reducing both customer friction and internal support costs.

### My Role & Approach: An Iterative Causal Analysis

I designed and executed a multi-stage causal analysis using a quasi-experimental "natural experiment" approach, comparing customers who adopted the feature (the treatment group) with a similar group of customers who did not (the control group). The analysis was iterative, with the findings from the first stage informing a more robust methodology in the second.

**Stage 1: Initial Pre-Post Comparison (April 2025 Analysis)**
My initial approach was a direct comparison of the adoption and control groups' support ticket volume before and after the feature's launch.

* **Initial Findings:** The results were promising. The adoption group saw a marked decrease in the average number of support cases submitted, while the control group's submissions remained flat or increased slightly. A Mann-Whitney U test confirmed this difference was statistically significant.
* **Identifying Limitations:** While promising, I identified critical limitations with this initial analysis that challenged a purely causal interpretation.
    * **Selection Bias:** The early adopters were "power users." They had significantly higher product usage (more searches, more new data ingestion) and a much higher baseline rate of submitting support tickets than the control group. This indicated a strong selection bias that a simple comparison couldn't account for.
    * **Data Sparsity:** A large majority of customers in both groups did not submit any parser tickets during the study period, which reduces statistical power and makes it harder to detect true effects.

Based on these limitations, I concluded that a more sophisticated model was required to isolate the feature's true impact from the confounding behavior of power users.

**Stage 2: A Refined Regression Model (May 2025 Analysis)**
A month later, with more data available, I designed a more robust analysis to address the weaknesses of the initial approach.

* **Stricter Definitions:** I refined the definition of an "adopter," requiring multiple consecutive months of feature usage to ensure the analysis focused on customers who had truly integrated the feature into their workflow. This flipped the sample composition, with the adopter group now being larger than the non-adopter group.
* **Controlling for Confounding Variables:** I moved from a simple group comparison to an Ordinary Least Squares (OLS) regression model. This more powerful statistical framework allowed me to predict the number of support tickets while controlling for the key differences between the groups, such as the number of new data sources they set up and their overall activity levels.
* **Isolating the Causal Mechanism:** The key to the analysis was modeling an interaction effect. My hypothesis was that setting up new data sources increases the likelihood of needing support, but that this effect would be mitigated for customers using auto-extraction. The regression model was specifically designed to test this interaction.

### Results: Auto-Extraction Mitigates the Need for Support Tickets

The OLS regression model from the May analysis returned three statistically significant predictors:
1.  There was a slight month-over-month decline in parser tickets across the entire sample.
2.  As expected, the more new data sources a customer set up in the previous month, the more likely they were to submit parser tickets in the current month.
3.  Crucially, there was a statistically significant negative interaction effect between data source setup and using auto extraction.

This confirmed my hypothesis: the positive relationship between setting up new data sources and needing support was significantly weakened for customers who used the auto-extraction feature. In less formal terms, the model provided strong evidence that **customers who set up new data sources support fewer support tickets if they used the auto-extraction feature**.

### Impact & Next Steps

This iterative analysis provided the first quantitative, causal evidence that the auto-extraction feature was successfully achieving its primary goal of reducing customer friction and reliance on our support organization.

* **Business Impact:** The findings gave Product Managers the data needed to validate their strategy and justify further investment in the feature. For Customer Success and Support, it highlighted a clear path to reducing ticket volume by driving adoption of auto-extraction.
* **Future Work:** While the regression model provided stronger evidence, the underlying data sparsity remained a limitation. My recommendation was to continue monitoring this trend and re-validate the findings with a larger sample size in subsequent quarters to further increase confidence in the result.