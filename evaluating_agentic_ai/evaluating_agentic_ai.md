\# From Black Box to Business Value—A Metrics Framework for AI Agent Performance



\### Challenge: How Do You Measure the "Goodness" of an AI Security Analyst?



We were developing a new \*\*AI Triage Agent\*\* for our Security Operations platform. The agent's purpose was ambitious: to automate the initial, time-consuming investigation of security alerts, enriching them with context and providing a preliminary verdict ("benign," "escalate") to human analysts. While the agent performed well in lab environments, we faced a critical business challenge: \*\*how do we prove its value and trustworthiness in the messy reality of live customer environments?\*\*



Because unbalanced classes (many more false positives than true positives) a simple accuracy score would be meaningless. We needed a comprehensive framework to answer the real questions our customers and stakeholders were asking:



\* Is the agent making our security teams faster and more efficient?

\* Can our analysts trust the agent's conclusions and reasoning?

\* Is this AI feature actually reducing the workload, or just creating new, different work?



I was tasked with leading the design of a metrics framework to move the evaluation of our AI agent from a theoretical "black box" to a tangible measure of business impact.



\### My Role \& Approach: A Multi-Faceted View of AI Performance



As the lead data person, I designed a multi-pillar framework to create a holistic picture of the agent's performance. My approach was grounded in the principle that a successful AI agent must excel in three distinct areas: \*\*Veracity\*\* (is the judgement correct?), \*\*Quality\*\* (is the judgement justified?), and \*\*Efficiency\*\* (does the agent improve security outcomes?).



Before any metrics could be calculated, however, I first had to solve a foundational data engineering problem. The agent investigated alerts, which in turn were grouped into cases, the security tickets that human analysts resolved. These investigations, alerts, and cases, all lived in different data tables and the different keys were not easy to map. Therefore, a critical first step was to design and drive the implementation of a data pipeline that could reliably create a single, unified view, mapping `Investigation ID -> Alert ID -> Case ID`. This foundational work was essential for all subsequent analysis.



\### The AI Evaluation Framework



The framework I developed was built around three core pillars, each with specific, measurable KPIs.



\*\*Pillar 1: Veracity — Is the judgement correct?\*\*

This pillar measures the agent's accuracy not in a vacuum, but in relation to the human experts it's designed to assist.

\* \*\*Recommendation Adherence:\*\* When the agent escalates an alert, how often do human analysts agree and continue the investigation, versus closing it as a false positive? This measures the real-world trust analysts place in the agent's judgment.

\* \*\*Human-Agent Agreement:\*\* This is the North Star metric for veracity. We measure the concordance rate between the agent's verdict and the final closure reason provided by a human analyst. A high agreement rate is a strong signal that the agent's model of the world aligns with an expert's (captured by an F1 score, to account for the unbalanced classes).



\*\*Pillar 2: Quality — Is the judgement justified?\*\*

An AI's conclusion is useless if its reasoning is opaque. This pillar focuses on the utility of the agent's explanatory output.

\* \*\*Justification Quality (The "Autorater"):\*\* Sometimes models get the right answers for the wrong reasons. To address this we need to assess the investigation the AI made to justify its judgement. However, manually reviewing thousands of AI investigations is not scalable. To address this bottleneck, I championed the development of an \*\*"autorater"\*\*—a separate LLM-based model trained to evaluate the agent's investigation based on the frameworks a senior human uses to evaluate the work of a junior colleague (Do the investigation steps align with the conclusion, is the order of the steps reasonable, did the agent do any unnecessary work? This automated evaluator allows us to measure and track the quality of the agent's reasoning at scale.



\*\*Pillar 3: Efficiency — Does the agent improve security outcomes?\*\*

This pillar quantifies the agent's impact on the security team's operational tempo and workload.

\* \*\*Analyst Throughput:\*\* Are security teams with the agent enabled closing more alerts per analyst per day? This KPI measures the agent's ability to scale the team's capacity.

\* \*\*Time-to-Triage:\*\* The key outcome we care about is containing security risks, therefore we measure the median time from alert generation to final case closure for cases that a human analyst has determined is a true positive, comparing a baseline of human-only investigations to those assisted by the AI agent. A significant reduction in this metric is a direct measure of improved security outcomes.

\* \*\*Playbook Displacement:\*\* Historically, customers have been able to enrich their cases by playbooks, simple deterministic decision trees that trigger on prespecified conditions. If the agent is doing its job correctly, it should automatically enrich each case with whatever information is relevant to the investigation, making enrichment playbooks obsolete. Thus, a key success indicator is a \*decrease\* in the usage of manual enrichment playbooks, particularly by new customers.



\### Impact and Business Value



This metrics framework transformed our ability to understand and improve the AI Triage Agent.

\* \*\*Provided Data-Driven Product Guidance:\*\* Instead of relying on anecdotes, the product team now has a robust set of KPIs to identify specific areas of weakness (e.g., low human-agent agreement or justification quality on a certain alert type) and prioritize the engineering roadmap accordingly.

\* \*\*Created a Scalable Evaluation Model:\*\* By solving the core data mapping challenges and investing in tools like the autorater, we have built a durable and scalable framework that can be adapted to evaluate the performance of all future AI agents and features.

\* \*\*Built a Foundation for Customer Trust:\*\* The framework gives us a clear, quantitative story to tell our customers about the agent's value, framed in the language of efficiency and operational impact that matters to them.

