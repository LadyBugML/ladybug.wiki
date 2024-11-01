## August 28th, 2024

**Agenda**

We will be focusing on a high level plan for the next two semesters. Administrative Logistics:

- How should we go about the design semester (SD1) versus the implementation semester (SD2)?
- How often should we meet, and what should be discussed?
- What are is the team responsible for versus the sponsor?
- How will we be collaborating with PhD students?

Product:
- What is our "product vision" and what would be an "minimal viable product" for turning this research project into a software tool?

Technical:
- What things should we learn?
- How can we get the results replicated on our own machines?

**Notes**
- Does this meeting time work for everyone? (wednesdays 5:15pm to 6pm)
	- samar might run late a few times since he goes home at this hour
	- moran expecting a baby in two weeks
- Dr. Moran's role in SD1
	- acting as advisor
	- help us come up with a plan and execute the plan
	- make sure scope is appropriate
	- tasks are feasible
- PHD student involvement (junayed)
	- might be involved in meetings going forward
	- will be able to answer technical questions
	- our technical advisor for implementation
- TODO: Create slack channel in SAGE Lab for SD1
	- to facilitate communication with PHD students and Moran
- SD1 vs SD2
	- go through the entire requirements engineering process (what we learned in SWE)
	- most likely we'll be able to start implementation near the end of the semester
- Next meeting 
	- go in depth on what the research was about and go over requirements
	- from there we can delegate and begin the project management part
	- moran will send guidelines to reading the research paper
	- task for everyone: read the paper in depth again
- High level overview (concept of operations)
	- take bug report, combine with GUI data and find file or class that is buggy
	- could be web app, github bot with a backend
- Where does the research end and SD begin?
	- at a basic level, we are building an application around the research project
	- different granularities of the bug localization
	- could rate the quality of the bug report
	- where does the UI information come from (manually and automatically)
	- ^^ these three require a good amount of engineering effort
	- getting the research to work in a github bot is non-trivial
	- afterwards, we can scope to add features to the bot to make developer lives easier
	- potential stretch goal: suggest fixes to the bug after the bug has been localized
		- send bug to LLM and have the LLM provide a suggestion on how to fix it
- Minimum viable product
	- UI information as input
	- triggered when new bug report is opened on a project
	- takes bug report processes text and UI
	- ranks the files
	- comments the ranks
- Next meeting
	- Go into depth on research paper and make sure everyone is on the same page
- Next-next meeting
	- Developing requirements and establishing scope

**To Do**

- [ ] Read research paper
- [ ] Get into slack channels
- [ ] Investigate github bots and potential backends (with python and github bot API)
- [ ] Replicate on our machines