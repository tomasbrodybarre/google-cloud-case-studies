\# Using AI to Decode User Intent from Unstructured Search Queries



\### The Challenge: Understanding the "Why" Behind a Black Box of User Behavior



Our Security Operations (SecOps) platform features a powerful and flexible search language that is central to the user experience. Security analysts use it for everything from threat hunting to incident response. However, this flexibility created a major analytics challenge: we knew \*that\* users were searching, but we had no scalable way to understand \*what\* they were looking for or \*why\*. The raw search queries were a black box of complex, unstructured, and highly domain-specific text.



Traditional methods like keyword counting or regex were insufficient; they could tell us which fields were used, but not the underlying \*intent\* of the user. This gap in our understanding made it difficult to:



\* \*\*Improve the default search experience:\*\* We wanted to build on recent AI improvements that allowed for natural language search with a modular "query builder" (lego blocks for searches) and a more helpful search homepage with out-of-the-box searches, but we were just guessing at what would be most useful.

\* \*\*Measure user sophistication:\*\* We couldn't distinguish between a simple search and a complex, multi-step investigation.



We needed to move beyond syntax and start understanding semantics.



\### My Role \& Approach: A Novel, AI-Driven Methodology



As the lead data person, I saw an opportunity to apply a novel methodology that was impossible before the recent advancements in Large Language Models (LLMs). Instead of trying to manually parse thousands of queries, I designed a multi-stage process to have AI do the heavy lifting and translate raw code into human-understandable concepts.



1\.  \*\*AI-Powered Abstraction:\*\* I took a large, representative sample of tens of thousands of raw user search queries. I then used the same internal LLM-powered tool we used for natural language query generation to process each raw query and generate a simple, natural language \*\*explanation\*\* of what the query was intended to do. This was the critical, innovative step—transforming an obscure query language into English, making it accessible for other standard tooling.

2\.  \*\*Thematic Analysis at Scale:\*\* With a clean dataset of thousands of natural language descriptions, I used a second AI-powered clustering tool to perform a thematic analysis. This process grouped the descriptions into distinct, coherent themes based on their semantic meaning. A query for finding a specific `principal.ip` and another for a `network.ip` might be grouped under a single theme like "Investigating IP Address Activity," something a simple keyword analysis would miss without bespoke and time consuming hard coding.

3\.  \*\*Rigorous Human-in-the-Loop Validation:\*\* An AI-generated taxonomy is useless if it doesn't reflect reality. To ensure the validity and business relevance of these themes, I designed a rigorous validation process:

&nbsp;   \* \*\*Expert Review:\*\* I partnered with senior members of our Managed Defense team—our internal power users and domain experts—to review the AI-generated themes. Their feedback confirmed that the themes were not just coherent, but represented real-world security analyst workflows.

&nbsp;   \* \*\*Quantitative Validation:\*\* I conducted a formal inter-rater reliability study where I asked these experts to match raw queries to the correct AI-generated theme. The high level of agreement gave us strong statistical confidence that our AI-driven taxonomy accurately captured user intent.



\### Impact: A Taxonomy of Intent that Shaped the Product Roadmap



This project successfully cracked the "black box" of user search behavior, creating the first-ever taxonomy of user intent for our product. This was not just an academic exercise; it had an immediate and direct impact on product strategy.



\* \*\*De-risked the AI Roadmap:\*\* The analysis revealed that a handful of core themes—centered on investigating \*\*users, hosts, and IP addresses\*\*—accounted for a third of all search activity. This gave the "AI Query Gen" team a clear, data-driven mandate to prioritize building capabilities around these core concepts first.

\* \*\*Informed a User-Centric Redesign:\*\* The findings provided a concrete blueprint for the search homepage redesign. Instead of generic examples, we could now confidently surface out-of-the-box searches that we knew addressed the most common user intents.

\* \*\*Validated the Query Builder Strategy:\*\* The analysis showed that while the queries were diverse, the underlying \*intents\* were concentrated. This provided the business case to move forward with a query builder, as we now knew which common query patterns could be templatized to provide the most value to the most users.

