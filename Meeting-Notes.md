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

## September 4th, 2024

**Agenda**

- Go into depth on research paper and answer any technical questions

## Notes

QnA session with Dr. Moran and Junayed

1. Exercised components?
	1. Each component that you interact with on the way to see the bug.
2. How does the app exploration/crawling work?
	1. With each screen during the bug reproducing phase, we collect 3 types of information on each screen. In the paper, this process was manual. Our tool would automate this process:
		1. Assume the developer can provide this information for us, through manual reproduction
		2. Automated bug reproduction from the bug report itself using an external tool (stretch goal)
		3. Screenshot comes from the issue itself
			1. Have an app crawler go thru all the screens and cache these in a database. When a screenshot comes in via an issue, we can match the screenshot and match it to one in the database using a likeness metric.
			2. Match to get the xml data
			3. Could also have the app crawler working in the background triggered on a issue submit (more complicated)
3. First steps after this meeting?
	1. Think about the components of the project and begin delegating
		1. Implementing app crawler on backend, processing info from app crawler, taking current repo and making it work on a backend server, implement image similarity matching, process all source code from github repo for the localization engine, index methods to return buggy method, chatgpt prompting for code fix suggestions (stretch), visualizations of how likely each source code file contains the bug (stretch)
4. Do we all need to get it running locally?
	1. No, only those working on the code itself
5. Combining re-ranking techniques; Why is filtering based on high amt of files and boosting on low?
	1. The erroneous action doesn't always occur on the last screen, so two screens before the buggy screen was the best performing
	2. GUI screens will correspond to the lowest number of files, components the highest, and exercised components the middle
	3. Filter out as much stuff as possible using screen components, but only boost a small number of things that will be the most relevant (GUI screens)
	4. Boosting is a subset of filtering
6. What is the worst case scenario?
	1. If the bug cannot be reproduced
	2. Swipe actions can go across multiple components so its hard to find which faulty component was triggered
	3. UI automator tools have a hard time with popups and toasts
	4. If there was a loading screen when the bug occurred since it was a dynamic screen. UI automator pauses and stops working when something is rendering. (pretty rare so "not a huge limitation")
	5. App crawling on the server can fail and we have no UI information
		1. We can resort to text based fault localization
	6. Screenshot cannot be matched to cached screenshots
		1. Resort to text based fault localization
	7. If the bug report sucks
		1. Potential stretch goal is to use junayed's other research to determine if bug report sucks
7. Use their dataset as test cases and demo cases
	1. For the demo, use the same dataset they used with the same bug reports
	2. Find popular android app, find a recent bug report, show how bot works on an issue from a week ago
8. Which text-based technique to use?
	1. Use the best combo from the paper
	2. Enable settings to allow for different techniques (stretch)

**To Do**

 - [ ] Map out the components of the project and email it to them before next week's meeting

