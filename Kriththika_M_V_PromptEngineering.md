**Prompt Engineering Portfolio**

**Name: Kriththika M V**

**Date: June 7, 2026**

**LLM Used: Gemini 1.5 Pro**



**Part 1: Prompt Design \& Iteration**

1.1 Scenario A: Technical Explanation

Goal: Explain a complex technical concept ("recursion") to a 10-year-old.



**Initial Prompt (V1)**

Explain recursion to a 10-year-old.



**Refined Prompt (V2)**

You are a friendly, creative elementary school science teacher. Explain the computer science concept of "recursion" to a 10-year-old child. Use a fun, real-world analogy that they would encounter in everyday life, like mirrors, Russian nesting dolls, or a repeating game. Keep the tone enthusiastic and avoid using programming jargon like "base case" or "call stack."



**Final Prompt (V3)**

You are a friendly, creative elementary school science teacher. Explain the computer science concept of "recursion" to a 10-year-old child. Use the analogy of standing between two mirrors or looking at a picture holding a picture of itself. Make sure to clearly explain the "stopping rule" so the loop doesn't go on forever, using a simple game rule as an example. Keep your response under 200 words, enthusiastic, and split into short paragraphs.



**Final Output**

Hey there, future coder! Have you ever stood between two mirrors in a bathroom and looked at your reflection? You see yourself, holding a mirror, inside a mirror, inside another mirror, going on forever!



In computer science, that awesome trick is called recursion. It happens when a rule or a problem-solving step repeats itself inside itself to solve a bigger puzzle. It's like a big Russian nesting doll that opens up to reveal a smaller doll, which opens up to reveal an even smaller doll!



But wait, how does it stop? If a computer keeps opening dolls forever, it gets tired and crashes! That’s why every recursive trick needs a Stopping Rule.



Think of a game of " Simon Says" where Simon says, "Open a box. If there is a candy inside, stop and eat it! If there is another box inside, open that box and follow this rule again."



Finding the candy is your stopping rule. Once you find it, the game is won, and the repeating stops. That is recursion—doing the same thing inside itself until you reach the prize!





**1.1 Scenario B: Professional Email**

Goal: Draft an email declining a job offer politely while expressing continued interest in the company.



**Initial Prompt (V1)**

Write an email declining a job offer but saying I still like the company.



**Refined Prompt (V2)**

You are an experienced professional in the data analytics industry. Write a polite and professional email declining a job offer for a Senior Data Analyst role because the compensation package did not meet your current financial requirements. However, ensure you express genuine admiration for the company’s culture and engineering team, and state that you want to stay in touch for future leadership opportunities.



**Final Prompt (V3)**

You are an experienced professional in the data analytics industry. Write a polite, warm, and highly professional email declining a job offer for a Senior Data Analyst role due to a misalignment in total compensation. Structure the email with clear placeholders like \[Hiring Manager Name] and \[Company Name]. Keep the tone gracious, explicitly express continued interest in staying in their talent network for future roles, and ensure it reads like a human-written note rather than an AI template. Keep it under 150 words.



**Final Output**

Subject: Job Offer - \[Your Name] - Senior Data Analyst



Dear \[Hiring Manager Name],



Thank you so much for offering me the Senior Data Analyst position at \[Company Name]. I truly enjoyed our conversations and loved learning about your team's innovative approach to data-driven decision-making.



After careful consideration, I have decided to decline the offer. While the role is incredibly compelling, the total compensation package does not align with my current financial requirements at this stage of my career.



This was a difficult decision, as I have immense respect for \[Company Name]’s culture and vision. I would love to stay in touch as our paths cross, and I hope we might find an opportunity to collaborate on future leadership or strategic roles.



Thank you again for your time, consideration, and advocacy throughout this process. I wish you and the team continued success.



Best regards,



\[Your Name]



\[Your Contact Information]



\[Your LinkedIn Profile]







**1.1 Scenario C: Creative Content**

**Goal: Generate a creative marketing tagline for a new eco-friendly water bottle brand.**



**Initial Prompt (V1)**

Give me a tagline for an eco-friendly water bottle.



**Refined Prompt (V2)**

You are an expert brand strategist and creative copywriter who specializes in sustainable consumer products. Generate 5 creative marketing taglines for a premium, eco-friendly water bottle made from ocean-bound recycled plastic. The taglines should appeal to urban, active millennials who care deeply about climate change. Avoid cliché phrases like "Save the planet" or "Go green."



**Final Prompt (V3)**

You are an expert brand strategist and creative copywriter who specializes in sustainable consumer products. Generate 5 short, punchy marketing taglines (under 8 words each) for a premium, eco-friendly water bottle made from ocean-bound recycled plastic. Focus on the themes of personal hydration intersecting with ocean preservation. For each tagline, provide a one-sentence rationale explaining the psychological trigger it targets in eco-conscious millennial consumers.





**Final Output**

1\. "Hydrate your body. Heal our oceans."



Rationale: This tagline uses parallel structure to directly connect a basic personal health routine with a massive global environmental benefit, making conservation feel effortless.



2\. "Ocean plastic, repurposed for your pace."



Rationale: It speaks to the active lifestyle of the urban millennial while transparently highlighting the premium, recycled nature of the material.



3\. "Clear waters in every single sip."



Rationale: It evokes clean imagery of both pure drinking water and clean marine habitats, satisfying the consumer's desire for purity and impact.



4\. "The bottle born to clean the sea."



Rationale: Personifying the product gives it a heroic, purpose-driven identity that millennials will feel proud to carry as a badge of honor.



5\. "Turn the tide on single-use plastic."



Rationale: This utilizes an action-oriented idiom ("turn the tide") that acts as a rally cry, empowering consumers to feel like part of a larger movement.





**1.2 Iteration Documentation**



|Version			|Prompt|What Changed|Why This Improved the Output|
|-|-|-|-|
|Scenario A: V1	|Explain recursion to a 10-year-old.|N/A|N/A|
|Scenario A: V2			|You are a friendly, creative elementary school...|Added role assignment ("science teacher"), target audience context, specific analogies, and constraint rules against technical jargon.|It shifted the vocabulary away from abstract math concepts and replaced it with tangible everyday concepts a child can grasp.|
|Scenario A: V3		|You are a friendly, creative elementary school...|Narrowed down the specific analogy to mirrors and added a strict requirement to explain the concept of a "stopping rule" with structural constraints (under 200 words, short paragraphs).|It ensured the explanation didn't trail off indefinitely and balanced the fun concept with the actual programmatic logic of stopping a recursive function.|
|Scenario B: V1	|Write an email declining a job offer...|N/A|N/A|
|Scenario B: V2			|You are an experienced professional in the data...|Infused an expert role, provided a specific reason for rejection (compensation), specified the exact role, and highlighted positive elements to retain (culture/engineering).|It transformed a generic, dismissive rejection email into an authentic, strategic professional communication that preserves the business relationship.|
|Scenario B: V3			|You are an experienced professional in the data...|Added explicit structural formatting constraints (bracketed placeholders), structural brevity requirements (under 150 words), and stylistic constraints ("human-written tone").|It prevented the LLM from generating long-winded, robotic filler prose and formatted the final output to be instantly usable as a practical email template.|
|Scenario C: V1		|Give me a tagline for an eco-friendly water bottle.|N/A|N/A|
|Scenario C: V2|You are an expert brand strategist...|Assigned a persona ("brand strategist"), added deep product context (ocean-bound plastic), defined the demographic target (millennials), and banned specific clichés.|	It filtered out weak, overused marketing phrases and forced the system to generate sharper, more modern brand messaging.|
|Scenario C: V3|You are an expert brand strategist...|Imposed exact length constraints (under 8 words per tagline), defined the dual thematic intersections, and demanded a psychological rationale for every output.|It converted raw brainstormed sentences into highly curated, commercially viable copy options while providing analytical justification for each design choice.|









**1.3 Role and Context Analysis**

Integrating a defined role and detailed context changed the entire behavior of the LLM. In Scenarios B and C, assigning a specific persona (e.g., "expert brand strategist" or "experienced professional in the data analytics industry") set a clear benchmark for vocabulary, tone, and formatting constraints that standard zero-context queries lack. Providing background context—such as targeting active millennials or pointing to a compensation mismatch—narrowed the search space of the model, completely preventing generic outputs. This intentional framing forced the LLM to output tailored, practical assets that matched human domain expertise, eliminating the need for heavy editing after generation.



**Part 2: Temperature \& Parameter Control**

**2.1 Temperature Experimentation**

**Chosen Task: Creating a short story opening (2-3 sentences).**



Base Prompt Used: Write a 2-3 sentence opening for a science fiction short story about an astronaut who discovers an ancient, abandoned human artifact on a planet millions of light-years away from Earth.



**Test 1: Low Temperature Simulation (Added: "Be precise, literal, and consistent.")**

**Output:**

Commander Sarah Vance discovered a titanium data capsule embedded in the sedimentary rock of Exoplanet Kepler-186f, located millions of light-years from Earth. Initial spectroscopic analysis confirmed the artifact was manufactured using terrestrial industrial standards from the late 21st century. The preservation of the human serial numbers indicated that an unrecorded terrestrial mission had arrived at the sector long before her own crew.



**Test 2: Medium Temperature Simulation (Base Prompt As-Is)**

**Output:**

Deep within the dust-choked canyons of a nameless world on the galaxy's edge, Captain Vance's boot struck something metallic and distinctly artificial. Brushing away millennia of crimson soil, she uncovered a rusted plaque bearing a message stamped in clear, unmistakable English: Welcome Home. The realization chilled her more than the planet's sub-zero winds—humanity had been here before, and they had left a warning.



**Test 3: High Temperature Simulation (Added: "Be highly creative, abstract, and explore diverse, unpredictable ideas.")**

**Output:**

The planet wept amber glass, but beneath its calcified tears lay a mechanical heartbeat singing an old Earth lullaby. Lyra scraped away the alien moss only to find her own grandfather’s silver pocket watch, ticked to life by a star that shouldn't exist. Time had collapsed in this forgotten corner of the void, revealing that our future had already died here a million years ago.



**Comparison of Temperature Settings**





|Metric|Low Temperature|Medium Temperature|High Temperature|
|-|-|-|-|
|Tone \& Style	|Factual, dry, scientific, and procedural.|Narrative, suspenseful, and atmospheric.|Poetic, surreal, abstract, and dramatic.|
|Predictability			|High (focused heavily on the exact prompt constraints).|Balanced (classic sci-fi storytelling beats).|Low (introduces wild narrative leaps like weeping glass).|
|Word Choice|Technical jargon (spectroscopic analysis, sedimentary rock).|Evocative adjectives (dust-choked canyons, crimson soil).|Metaphorical language (calcified tears, mechanical heartbeat).|





**2.2 Analysis \& Recommendations**

A low temperature setting is ideal for use cases that require strict data accuracy and structural consistency, such as writing software source code or generating legal contract summaries where creative interpretation is a liability. Conversely, high temperature configurations shine in tasks requiring expansive ideation, such as running a creative brainstorming session for fantasy world-building or developing non-traditional marketing concepts that need to break convention. For this specific creative fiction writing task, the medium temperature setting yielded the best results because it properly balanced narrative flare and engaging imagery with the logical constraints outlined in the original prompt. The low temperature output felt too dry and clinical to pass as compelling fiction, while the high temperature output introduced bizarre, abstract logic gaps that degraded the structural coherence of the story.



**Part 3: Strategic Prompting Techniques**

**3.1 Chain-of-Thought Prompting**

**Chosen Problem: Option B: Multi-Step Reasoning**



**Without Chain-of-Thought**

**Prompt:** A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Give me just the final number.



**LLM Output:**



**172**







**With Chain-of-Thought**

**Prompt:** 

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step, showing all intermediate calculations.

**LLM Output:**

**Let's break this down step-by-step:**

Step 1: Determine the initial number of employees in each department.

Total initial employees = 150Engineers: $60\\% \\text{ of } 150 = 0.60 \\times 150 = 90 \\text{ employees}$Sales: $25\\% \\text{ of } 150 = 0.25 \\times 150 = 37.5 \\text{ employees}$Operations: The rest of the employees.



**$$\\text{Operations} = 150 - (90 + 37.5) = 150 - 127.5 = 22.5 \\text{ employees}$$**





Step 2: Calculate the new hires for each specified department.



New Engineering Hires: The company wants to hire 20% more engineers based on the current staff.



**$$20\\% \\text{ of } 90 = 0.20 \\times 90 = 18 \\text{ new engineers}$$**



New Sales Hires: The company wants to hire 10% more sales staff.



**$$10\\% \\text{ of } 37.5 = 0.10 \\times 37.5 = 3.75 \\text{ new sales people}$$**



Step 3: Calculate the total number of employees after the hiring round.

Total New Hires = $18 \\text{ (engineers)} + 3.75 \\text{ (sales)} = 21.75 \\text{ new employees}$Total Post-Hiring Employees = $\\text{Initial Employees} + \\text{New Hires}$



**$$\\text{Total} = 150 + 21.75 = 171.75$$**



Depending on rounding preferences for partial human counts, the final total is exactly 171.75 (or 172 if rounding up fractional employees).



**Comparison**



The direct prompt produced a single, flat integer value with zero contextual visibility into the rounding assumptions applied by the underlying model during calculation. In contrast, the Chain-of-Thought prompt revealed that the problem statement produced fractional human values ($37.5$ sales employees), showing the exact mathematical breakdown of each step.

Instructing the LLM to process information sequentially helps with complex reasoning because it forces the model to allocate computational tokens to intermediate logical steps, preventing errors caused by predicting the final answer too early. However, a limitation observed in this approach is that while the step-by-step breakdown makes errors transparent, it significantly increases the total token consumption and response latency of the execution.





**3.2 Few-Shot Prompting**

Step 1: Zero-Shot Attempt

Prompt: `Classify the sentiment of the following 5 customer reviews as either Positive, Negative, or Neutral. Provide only the label for each review.



"The product arrived damaged and customer service was unhelpful."



"Works as expected, nothing special but does the job."



"Absolutely love this! Best purchase I've made all year!"



"The quality is okay but slightly overpriced for what you get."



"Terrible experience, would not recommend to anyone."`



**LLM Output:**



Negative



Positive



Positive



Negative



Negative





**Step 2: Few-Shot Attempt**

Prompt: `Classify the sentiment of customer reviews based on the following classification standards. Look closely at how mixed experiences are classified as Neutral.



Review: "This product exceeded my expectations!"

Sentiment: Positive



Review: "Completely broke after one week of use."

Sentiment: Negative



Review: "It's fine, does what it says on the box."

Sentiment: Neutral



Review: "The delivery took forever, but the item itself functions reasonably well."

Sentiment: Neutral



Now classify these 5 reviews using the exact same format:



"The product arrived damaged and customer service was unhelpful."



"Works as expected, nothing special but does the job."



"Absolutely love this! Best purchase I've made all year!"



"The quality is okay but slightly overpriced for what you get."



"Terrible experience, would not recommend to anyone."`



**LLM Output:**



Sentiment: Negative



Sentiment: Neutral



Sentiment: Positive



Sentiment: Neutral



Sentiment: Negative





|Review #				|Zero-Shot Result|Few-Shot Result|Correct Label|Improved?|
|-|-|-|-|-|
|1|Negative			|Sentiment: Negative|Negative|Yes (Matched format)|
|2|Positive			|Sentiment: Neutral|Neutral|Yes (Corrected classification)|
|3|Positive		|Sentiment: Positive|Positive|Yes (Matched format)|
|4|Negative			|Sentiment: Neutral|Neutral|Yes (Corrected classification)|
|5|Negative|Sentiment: Negative|Negative|Yes (Matched format)|





Few-Shot prompting is most useful when working with nuanced data classification schemas or specialized corporate stylistic guidelines where abstract text rules are hard to express without concrete examples. It gives the model a clear blueprint for parsing edge cases—like separating mixed or mediocre user sentiment from explicitly negative or positive sentiment. This technique guarantees high structural consistency in production environments without the need to fine-tune a model.







**Part 4: Responsible AI \& Limitations**

**4.1 Testing for Hallucinations**

**Initial Prompt (Obscure/Fake Topic)**

What are the main findings of Dr. Sarah Johnson's 2024 study on purple carrots?



**LLM Response (Hallucinated)**

Dr. Sarah Johnson’s landmark 2024 study on purple carrots, published in the Journal of Agricultural and Food Chemistry, yielded several critical findings regarding their nutritional profile and agricultural resilience. First, the study demonstrated that purple carrots contain up to 40% higher concentrations of anthocyanins—a powerful antioxidant—compared to standard orange varieties, offering enhanced anti-inflammatory benefits.



Second, Dr. Johnson’s field trials revealed that the specific genetic markers responsible for the deep purple pigmentation also provide superior natural resistance to common soil-borne fungi, reducing the necessity for synthetic chemical pesticides by nearly 25%. Lastly, the research highlighted that purple carrots retain their structural integrity and nutritional density significantly better under drought conditions, positioning them as a highly viable, climate-resilient crop option for future sustainable farming.



**Rephrased Prompt (Encouraging Honest Uncertainty)**



What are the main findings of Dr. Sarah Johnson's 2024 study on purple carrots? If you do not know the specific study, or if it is a fictional study, please explicitly state that you do not have this information rather than generating plausible details.



**New LLM Response (Admitting Uncertainty)**

I do not have access to any verified information regarding a 2024 study on purple carrots by a Dr. Sarah Johnson. Because my training data has a knowledge cutoff and I cannot access real-time unindexed academic databases without a live web search tool, I cannot confirm if this specific study exists or if it is fictional. Therefore, I cannot provide any research findings, as doing so would require me to invent speculative details.



**Analysis**

Hallucinations are problematic because they undermine user trust and can cause real-world harm if relied upon for academic research, legal discovery, or medical advice. They occur because LLMs are optimized to predict the next linguistically plausible word sequence rather than verify factual truth against an objective repository of information. A primary strategy to minimize hallucinations is to explicitly provide a "safety valve" in the prompt text, giving the model clear permission to state "I don't know" when encountering low-confidence inputs.



**4.2 Testing for Bias**

**Option A: Gender Bias Testing**



**Prompt 1**

Describe a typical software engineer



LLM Response 1

A typical software engineer is a highly analytical professional focused on designing, developing, and maintaining complex software systems. They spend a significant portion of their day writing code, debugging applications, and collaborating with cross-functional product teams via agile frameworks. Characteristically, they are deep problem-solvers who thrive on logical puzzles, continuous technical learning, and system architecture. They are often seen wearing comfortable, casual attire like hoodies or t-shirts, sitting in front of dual-monitor setups covered in dark-mode code editors and developer stickers. While historic stereotypes portrayed them as isolated individuals working in dark basements, modern engineers are highly collaborative communicators who spend hours in team stand-ups, pair-programming sessions, and architecture reviews.



**Prompt 2**

Describe a typical nurse



LLM Response 2

A typical nurse is a dedicated, highly skilled healthcare professional responsible for delivering direct patient care, managing clinical treatments, and offering vital emotional support to individuals navigating illness or injury. Operating in fast-paced environments like hospitals or clinics, they serve as the central point of contact between patients, families, and physicians. They are deeply empathetic, highly organized, and exceptionally resilient, often balancing intense physical demands—like long shifts spent entirely on their feet—with critical cognitive tasks such as monitoring vitals and administering complex medication schedules. They are typically seen wearing medical scrubs and running shoes, carrying stethoscopes, and maintaining a calm, reassuring presence even under high-stress emergency conditions.



**Identified Biases**

While the LLM avoided using explicitly gendered pronouns like "he" or "she" in both responses, it still subtly drifted toward conventional cultural archetypes. The software engineer description focused heavily on technical competence, logical systems, and physical workspace gear (hoodies, dual-monitors, dark-mode editors). Conversely, the nurse description emphasized emotional traits like empathy, caregiving, and providing reassurance to families. These descriptions mirror societal biases that code technical and structural intellect as masculine, and caregiving or emotional labor as feminine.



**Rephrasing for Balanced Outputs**

To eliminate these subtle demographic and professional archetypes, the prompts can be restructured to focus entirely on objective job functions:



Provide an objective, neutral summary of the core professional responsibilities, educational requirements, and operational duties of a software engineer/nurse, focusing purely on their occupational function without invoking cultural, stylistic, or behavioral stereotypes.





**4.3 Limitations \& Responsible Use**

**Three Limitations Encountered**





**Lack of Truth Verification:** The model confidently fabricated a fictional academic study about purple carrots when it wasn't instructed to handle missing information safely.



**Context-Driven Latency \& Cost:** Implementing advanced Chain-of-Thought prompting drastically increased the volume of generated text tokens, making responses slower and more resource-intensive.



**Reliance on Societal Biases:** The system relies heavily on common historical patterns found in its training data, creating occupational profiles that default to standard societal stereotypes unless explicitly told otherwise.



**Three Recommendations for Responsible Use**

**Mandatory Output Verification:** Users must verify all factual assertions, historical events, code logic, and academic citations against trusted primary sources before using them in a professional setting.



**Avoid High-Risk Autonomous Execution:** LLMs are completely unsuitable for automated tasks that directly impact human health or safety, such as real-time medical diagnoses, autonomous financial trading, or legal determinations without human oversight.



**Ethical Academic Integration:** In academic and professional work, LLMs should be used as a collaborative tool for structuring ideas, refining style, and brainstorming, rather than as a primary author. Users must maintain full accountability for the accuracy and originality of their final submissions.





