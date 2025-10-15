\# Productizing Anomaly Detection for Data Ingestion Health



\### Challenge: Defining "Unhealthy" Data Pipelines at Scale



\*\*The Business Problem:\*\* A core value of a SIEM is its ability to ingest and analyze vast amounts of customer data. However, Google SecOps only provided customers with limited visibility into the health of their data pipelines. When a pipeline became "unhealthy"—e.g. sudden volume drops, processing delays, or parsing errors—it could lead to incomplete data, silent failures, and a loss of trust in the platform. The Product team wanted to build a "Data Health Hub" to help customers monitor and address issues with their ingestion pipeline and \*\*proactively alert customers to ingestion issues.\*\*



\*\*The Research Question:\*\* The central challenge was translating the ambiguous concept of an "unhealthy" pipeline into a set of precise, automated, and scalable statistical rules. Naive fixed thresholds would either create overwhelming "alert fatigue," or miss a lot of real concerns, since different customers and data pipelines had very different typical values. My task was to define and validate a set of adaptive alerting thresholds that were both statistically robust and meaningful to the end-user.



\### My Role \& Approach: From Heuristics to a Validated Solution



As the quantitative user experience researcher, I was responsible for the end-to-end research and development of the anomaly detection logic. I partnered closely with Product Managers and Software Engineers, to ensure my technical solution directly addressed the customer need for clear, actionable alerts. My approach was grounded in a few key principles:



\* \*\*Scalability First:\*\* I intentionally focused on \*\*heuristic, computationally efficient rules\*\* that could scale across hundreds of thousands of customer pipelines in a production environment without requiring costly or complex machine learning models.

\* \*\*A Multi-Faceted View of Health:\*\* I broke the problem down into four distinct research questions to create a holistic view of pipeline health:

&nbsp;   1.  What is a good alerting threshold for sudden \*\*jumps or drops in ingestion volume\*\*?

&nbsp;   2.  What is a good threshold for jumps in \*\*ingestion latency\*\*?

&nbsp;   3.  What is a good threshold for an jumps in \*\*parser errors\*\*?

&nbsp;   4.  What is a good threshold for a drop in the \*\*normalization ratio\*\* (the ratio of ingested to normalized events)?

\* \*\*Robustness to Real-World Data:\*\* The analysis was performed on a large and diverse sample of production data, covering millions of observations from thousands of tenants and a wide range of diverse and strategically important log types (as determined by PM). This data presented significant real-world challenges, including:

&nbsp;   \* \*\*Data Sparsity:\*\* A deep dive revealed that many customer-initiated pipelines were scheduled to run in bulk, resulting in periods with no ingestion events at all. My detection strategy had to be robust enough to handle this "lumpiness" without generating false positives.

&nbsp;   \* \*\*Cyclical Patterns:\*\* To account for natural weekly variations (e.g., lower volume on weekends), my volume anomaly model required that a day's volume be anomalous relative to \*\*both\*\* the previous day and the mean of the previous week, making the alerts more conservative and reliable.



\### Analysis: An Iterative and Visually-Driven Validation Process



The core of my methodology was to establish a unique baseline for every single pipeline and then detect deviations from it.



\* \*\*Standardization for Scalability:\*\* For each pipeline, I calculated its historical mean and standard deviation for a given metric (like latency or volume). I then transformed the real-time values into \*\*z-scores\*\*, which measure how many standard deviations an observation is from the sample mean. This was the critical step that allowed a single, universal threshold to be applied to pipelines with vastly different scales—from a few kilobytes to many terabytes per day.

\* \*\*Quantitative Inspection:\*\* To pre-empt alerting fatigue I checked for the overall alerting proportions for the different health dimensions, as well as alert volume per customer and alert volumes for different log types and ingestion methods.

\* \*\*Qualitative Visual Inspection:\*\* A purely statistical approach is not enough to guarantee a good user experience. To validate the real-world performance of the thresholds, I did not rely solely on alert rates. Instead, I split the pipelines into quintiles based on how many alerts they triggered and \*\*plotted dozens of random time-series samples\*\* for visual inspection.

\* \*\*Iterative Threshold Tuning:\*\* This visual validation proved crucial. My initial latency alerts, based on a standard 95% confidence level, performed well but seemed slightly too sensitive on certain pipelines. Based on this qualitative feedback, I experimented with a \*\*stricter threshold based on a 99% confidence level\*\*. Visual inspection confirmed this new threshold performed better, catching significant spikes while ignoring minor, less actionable fluctuations. This iterative tuning was essential for reducing alert fatigue and increasing the value of each notification. For other metrics, like the normalization ratio, I found that combining a statistical rule with an absolute drop threshold produced the most reasonable alerting behavior.



\### Impact \& Business Value: A More Usable and Trustworthy Product



This research was not a theoretical exercise; it was a direct contribution to the product roadmap.



\* \*\*Direct Product Integration:\*\* The final, validated thresholds for volume, latency, parser errors, and normalization ratio were delivered to the engineering team and integrated directly into the \*\*Data Health Hub\*\* feature.

\* \*\*Reduced Alert Fatigue and Increased Customer Satisfaction:\*\* My iterative, visually-driven approach ensured that the final alerting logic was not just statistically sound but also user-centric. By moving from noisy data to intelligent, high-confidence alerts, we empowered our customers to proactively manage their data pipelines without overwhelming them with false positives.

\* \*\*Empowered Proactive Support:\*\* These alerts enable customers to identify and fix ingestion problems—like a misconfigured firewall or a broken log forwarder—in near-real-time, increasing their trust in the platform and reducing the need for reactive support tickets.

