## Problem Background
Our main architectural constraints fell into two categories. The first category is the ever-present availability, which becomes especially important in a healthcare context, when people need it the most at odd and sometimes dangerous times. The second category revolves around hardware constraints. This includes uptime and server admin access. An outlier constraint is the time constraint, as we had several deadlines related to and not related to the codebase itself.

### System Overview
The Mister ED system is designed to help those who are unsure what level of healthcare they need access appropriate care, freeing up Hospitals to focus on more serious patients, reducing wait times, and freeing up time of Triage Nurses and other healthcare workers. It does so by asking the questions needed about current symptoms, relevant medical history, and allowing for patients to be less anxious as they can track the status of their prescriptions, where they can pick them up, and reassurance that their health is in the best and most appropriate hands possible.

### Context
Software architecture set up the guidelines and basis for all actual code, as well as what external components were used to aid the website along. It is the groundwork laid before the first line of code has even thought about. So far, that looks like having planned how pages, different user types, and all software and hardware should work together before we begin working on the implantation. One example of how patients, caregivers, and Mister ED work together is available for viewing below, or in more detail [here](https://github.com/SENG-350-2024-fall/Team-11/wiki/Activity-Model).

![Activity-model](https://github.com/SENG-350-2024-fall/Team-11/blob/28601155bb34884f5475693142627f621d978673/Milestone2/EDActivity.png)

As the Mister ED system grows, we will have to plan for scaling up. This will not be done until the initial project is complete. This can look like scaling up the database, changing how symptom inputs are processed, having multiple servers running to balance the load, or so on. This will be significantly less planning as to how the systems will interact and more to do with planning for failure of different components, such as having backup databases and having multiple servers where the Mister ED website will be hosted.

### Driving Requirements
This section lists the functional requirements quality attributes and design constraints. It may point to a separate requirements document.

<br>

## Solution Background
The sub-parts of this section provide a description of why the architecture is the way that it is, and a convincing argument that the architecture is the right one to satisfy the behavioural and quality attribute goals levied upon it.

### Architectural Approaches
This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

### Analysis Results
This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

### Mapping Requirements to Architecture
This section describes the requirements (original or derived) addressed by the software architecture, with a short statement about where in the architecture each requirement is addressed.

## Extras
Please find all references, glossary terms, and acronyms at the pages below:<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Referenced Materials](https://github.com/SENG-350-2024-fall/Team-11/wiki/SAD-References)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Glossary and Acronyms](https://github.com/SENG-350-2024-fall/Team-11/wiki/SAD-Glossary)