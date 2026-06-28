[REDACTED] My local-LLM Report writing tool

From workflow frustration to internal AI tool: how I designed and built a security report automation system


**The problem I was trying to solve**

Working as a SOC analyst in a managed security services environment, one of the most time-consuming tasks I faced each month was the actual responding to incidents and tuning alerts. the other thing that would hit for one week was report writing week . Monthly customer reports, generated from raw data exported out of Microsoft Sentinel and SentinelOne, were taking around 1-1.5 hours. The process was largely manual: pull the data, interpret the numbers, write structured commentary that communicated what happened across the monitoring period, then peer review, edit, and this would go on a few times before release.

When writing reports, I want dedicated focus time. Blinds down, thinking music on. In a SOC you don't have this luxury as you are always context switching. While writing there are alerts firing, or you're checking the queues in general. Each customer receives their monthly report that's bespoke to them. Charts in a specific format, certain metrics commented on in a specific way. 

When I took over writing reports for customers from someone else, I had to get into that style. The customer needed consistency and I knew what that meant. Writing monthly vulnerability reports for Tenable  taught me this. Customers value consistency overall.

I knew there was a better way to achieve this consistency and quickly for the entire team so I decided to build it myself.

**Starting with the "why" before touching any code**

Before I got into the vibe coding of the whole thing, I spent time working through the problem properly. This wasn't going to be vibe coded at all. For something that delivered a customer facing deliverable it needed to be well planned. The kind of structured thinking a business analyst would bring to a project before handing anything to a developer.

The first question I forced myself to answer honestly was: what are these reports actually for?

That sounds obvious, but it's not. On the surface, a monthly security monitoring report is a record of events. But that's not how customers read it. Customers who outsource their security monitoring aren't reading reports to audit the data. This is a reassurance to provide to the board or senior leadership that there's ROI for outsourcing a security function, and it's a catchall in case there were incidents during the month that were missed.  

The second thing I worked out early was that the report needed to serve two completely different delivery contexts. Sometimes the report lands in a customer's inbox and has to stand alone.  The analyst isn't there to fill in gaps. Other times, the analyst delivers it in person and can provide verbal context on the spot. These two scenarios have genuinely different content requirements. A report you present in a meeting can be lighter on detail; a report that arrives via email needs to do more work. Treating them the same was one of the subtle quality problems with reports written the old way.

These two insights became the design requirements of the whole tool.

**Defining requirements before writing code**

Once I was clear on the purpose, I approached the feature scoping the way a BA would. For every significant piece of functionality, I wrote it up as user stories with explicit acceptance criteria before any implementation began. From my existing AI research I knew that being explicit with the LLM would avoid
significant rework later. Work on volsink the 2 years prior had demonstrated that trying to use an LLM to write code without strict boundaries and requirements left too much room for interpretation. The end result is a mess with features that are half-baked and non-functional. 

**The core workflow I designed for the tool looked like this:**

A user uploads a CSV export from the SIEM. The tool automatically analyses the data:

- incident counts
- alert trends
- closure notes

The analyst then works through a short series of guided prompts on-screen, answering questions that inject their professional judgement into the generation process: what was the notable event this month? were there any customer-specific context items? The tool then passes all of that (the data, the analyst's input, and a carefully designed system prompt)  to a locally-running large language model, which produces draft commentary for each section of the report. The analyst reviews, edits if needed, and exports.

This was designed as an AI-augmented Human In The Loop report writer. The AI (even as an 8billion parameter model which is nothing compared to Claude's 200billion parameter models) could not decide what was important and what wasn't. The SOC analysts unique perspective and baseline insight is what made this work.

**The privacy decision: keeping it local**

One of the earliest and most consequential design decisions was where the AI model would run. Despite the commercial AI models having corporate plans, data-sovereignty remains a key issue for many enterprises. This is especially true for sensitive security data. For this reason, I built the tool to rely upon a local AI model using Ollama. The hardware used for the project was internal server infastructure.

What was fascinating about the process was we are all told that using a local LLM means we must be using GPU's of such an enormous capacity and memory. What I found during my development and subsequent testing was that results can be achieved by throwing more CPU's at the problem. If for example you were to run a cluster of servers with a huge amount of CPU cores, you can achieve the result of the high-powered GPU's.

Unfortunately I didn't have access to enterprise grade A100's at the time so I don't have a realworld benchmark to provide but the difference in performance was staggering. I went from 5 minute report processing time (the time it took to write all of the commentary based on the CSV upload of alerts) to approximately 50 seconds. Achieving this outcome on a local LLM was incredible and unexpected.

As the monthly security monitoring reports contain sensitive customer data. Sending that data to a cloud-based API introduces privacy, contractual, and potentially regulatory concerns that are unacceptable to many organisations. My solution was to run the language model locally on an internal Ubuntu server using Ollama. 

What I learned along the way were the variety of tools that were available and integrated seamlessly with Claude Code. The tool is built with Streamlit for the UI (fast to build, browser-accessible, no frontend framework overhead), Pandas for the data analysis layer, Plotly for visualisation, and Ollama as the local LLM running one of the Qwen models (qwen2.5:7b).


**The design decisions that came from domain knowledge**

Several features in the tool exist specifically because of my DFIR and general security domain knowledge, not generic product design instincts.

The speculative language detector. LLMs, left unchecked, have a tendency to speculate due to the well publicised fact they are probalistic instead of deterministic. In a security report, assumptions are of little value. If the model writes something like "this may indicate an attempted intrusion" when the data doesn't actually support that conclusion, an analyst could send it without catching it, and the customer reads a sentence that implies a threat that wasn't there. I built a post-generation pass that scans the output for known speculative phrase patterns and flags them for analyst review before the report can be exported.

The delivery mode toggle. This came directly from recognising the two-context problem early. The toggle is a UI control on the setup screen because it  changes what the model is being asked to produce. In-person delivery mode produces shorter, punchier sections. Report-only mode produces fuller paragraphs that can stand on their own as there is no opportunity for questions to be asked.

The customer profile module. After several months of use, a clear need emerged: customers have their own terminology. They might call an alert something specific, use their own internal system names, or have particular sensitivities around how certain things are described. The customer profile module lets the analyst upload one or two previous reports from a specific customer. The tool extracts that customer's language patterns and stores them. On future report generations for that customer, those terminology signals are injected into the system prompt, nudging the model toward language the customer will recognise and feel comfortable with. This was also backed up with a glossary that proved useful for explaining technical terms in the executive summary if needed.

**How development actually unfolded**

The build followed an iterative pattern: scope a feature in requirements first (this was a long process where I used Claude in a requirements-gathering mode before implementation), implement, test, package with a version number, then move to the next item. I tracked everything through a UAT backlog which was my numbered list of feature requests, bug reports, and enhancements that grew as I rigorously tested the tool.

**Early testing uncovered things I hadn't anticipated.**

The generated text was sometimes technically accurate but tonally wrong. It was like listening to someone who said you'd won the lottery but delivered it completely deadpan. That led to a full rewrite of the system prompt. It was rewritten from generic tone instructions to a purpose-first framing that explicitly tells the model what the report is for and who is reading it. The quality improvement was noticeable immediately.

Bugs were triaged as priority interrupts before continuing feature work. Infrastructure quirks were documented and folded into release checklists to prevent recurrence. This happened often in the early days, and until I used VSCode with a claude.md was a constant problem. New bugs would be fixed, only to break something else. Part of the development workflow was that claude code would update the claude.md with the release notes as it went along, explaining at a high level the bugs it had fixed.

This also meant there was less token usage, and overall less frustration and wasted time as Claude wasn't breaking more than it was delivering. In the early days this was the hardest part of the whole thing. 

**What I learned building it**

The whole project taught me so much about software development and it improved my way of systems thinking, AI prompt engineering, becoming articulate about resolving design issues, and finally the actual release to the broader team for testing, who had a lot of feedback about functionality they'd like to see. Getting exposure to claude code has opened many new doors for me, including the release of volsink for memory forensic automated processing as well as using claude code to get home assistant (the open source home automation platform) working and developing dashboards, in addition to several other projects like TEMPO (my day to day planner and accountability checker) and the dinner agent, that encompasses everything from growing food to sourcing ingredients, looking up external prices,planning meals, reminders and integrating with google calendar.

These projects will be up on github shortly (if not already as you're reading this). This is an internal tool and the code is not publicly shareable, but the thinking behind it the domain-driven design decisions, the structured requirements process, the product philosophy represents the vision I have for improving processes and the kind of thinking I try to bring to everything I do.
