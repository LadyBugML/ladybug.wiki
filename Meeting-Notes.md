## August 28th, 2024

### Agenda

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

### Notes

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

### To Do

- [ ] Read research paper
- [ ] Get into slack channels
- [ ] Investigate github bots and potential backends (with python and github bot API)
- [ ] Replicate on our machines

## September 4th, 2024

### Agenda

- Go into depth on research paper and answer any technical questions

### Notes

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

### To Do

 - [ ] Map out the components of the project and email it to them before next week's meeting

## September 11th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- [ ] Task updates
- [ ] Agree on MVP
- [ ] Discuss general components of what people will work on

### Notes

- Everyone is in agreement of the MVP that Terry and Patrick explained
- User stories solidified on GitHub board
- Figured out general roles and areas of investigation/work
- Potential MVP could also be just text-retrieval based methods (or just a stepping stone "prototype")

### Initial Roles

- **Camilo and Samar** - Get the bot up and on a server
- **Terry and Patrick** - GUI data processing
- **Darren (maybe James)** - Replicate research and adapt code to work on server

### Meeting with Moran

- ~~The screenshot caching method is not recommended since its difficult, inaccurate, and a totally different paper~~
	- Screenshot caching and comparison is "easy"
- So the only two methods of retrieving GUI data are:
	- Developer (user) reproduces bug on their end and sends the bot the GUI information
	- Run an emulator on the server and have the bot reproduce the bug
- Super minimum MVP is no screenshots and just pure bug report, so just text based bug localization
- Goal is to use the GUI information
- Moran and Junayed agrees with the 3 technical components proposed by Terry
	- We have to modify the BL code if the developer sends in both a trace and a screenshot
- Developer will be using AVT to obtain the trace
	- Put trace into Trace Replayer that extracts the XML
- Junayed advice
	- Upload just the trace and have it write the bug report for you
### Whiteboard Session

- Having an emulator running on a server is the hard part of automating the GUI running part
	- After that it "should be easy"

**Method 1: Developer Does the Work**
1. Developer reproduces the bug on their own machine and obtains screenshots (.png) and .xml files
2. Developer submits bug report
3. Server receives a .zip with the screenshots, xml, and bug report and begins localizing the bug
	1. If there is trace and screenshots in the .zip, use the GUI-enhanced BL (BL needs modification)
	2. If there is trace and no screenshots, use the less effective GUI-enhanced BL technique
	3. If there is no trace and no screenshot, use TR-BL

**Method 2: Developer Does Less Work**
1. Developer send in a .apk file

## September 16th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- Research Project Replication
- Next Steps / Roles / Moran Meeting Agenda
- TA Checkin Signups (09/25/24 12:40pm)

### Notes

- Message Junayed about replication issues
- TA check-in is next Wednesday at 1pm. No meeting. Be on time.
- TRBL version should be done by the end of this semester
- MVP will use GUI information
- Migration to Jira this Wednesday
- Meeting with Moran will be a formal discussion of requirements

### Scrum Discussion

- This Wednesday will be a sprint planning day
- New roles:
	- James will continue running the meeting and moderation
	- Terry wants to discuss progress and get feedback from Moran and Junayed, writing product backlog, etc.
	- Camilo will be bot guy
	- Darren will be research guy

## September 18th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- [ ] Decide on migration to Jira
- [ ] Roles

### Notes

- Roles/Interests
	- Camilo - backend + bot + flex
	- Darren - research adaptation
	- Terry - GUI processing
	- Samar - Setting up text-retrieval + bot
	- Patrick - Automation 
	- James - Image similarity matching
- Unanimous decision to switch to Jira
- Darren, Terry, Camilo, James will attend 3pm meeting today with Junayed going over research replication
- Sprint planning later today at 5:15pm with Moran

### To Do

- [ ] James - short writeup for TA check-in
- [ ] Sprint planning
- [ ] Set up product backlog

### Meeting with Junayed

- Run experiments via virtual environment
- Running all config will take a lot of time
- Start with unixcoder
- Lucene and bug locator takes the most time
- Running everything takes 10 to 21 horus
- Unicoder and sentencebert take 5 hours each to run
- You can run the experiments with just one test case
- Unixcoder and sentencebert will take longer if you don't have GPU support
- For other methods, we give bug report as input and get ranking of files as output. We still need to figure out where the bug is in that ranking
- For BugLocator, takes in a list of files. It provides the rank of the file you gave it as input.
- No need for GPU support for Lucene
- Docker is only good for deployment
- It is not suggested for now to use Docker on the server

### Running the Experiments

- Run the `environment.yml` file to get all the dependencies
- `conda` is a Python package manager, environment, etc.
- `/PreprocessedData` contains queries (BugLocator specifically), bug reports, source code that are the result of running preprocessing scripts listed in the README
- `/PreprocessedContents` and `PreprocessedTitles` are only for BugLocator
- `title` and `description` are processed differently from the other 

### Lucene

- No preprocessing needed, just use the preprocessed data available in the repository
- Install dependencies using `environment.yml`
- Run the `small` script to get the rankings of the files.
- No metrics
- No need to preprocess the code each time
- Filtering with GUI states, there is nothing you can do with boosting
- We can configure how "big" the dataset
	- Modify the shell script and remove sections 
	- Separate the different methods into different files
- Modification of the source code is required if we just want to implement just baseline without query reformulation
- Use dummy GUI and ignore the reformulation results
	- Initially, use one screen 
	- Delete line 30 - 45 and 63 - 118 and run only the remaining.

### Modifying the Source Code

To only run the baseline:

- Delete line 213 to 216 in `/Lucene/src/main/java/MainClass.java`

### Meeting with Moran

### Notes

- Goal for SD1: Develop pre-MVP text-retrieval based bug localization bot
- Goal for SD2: Begin augmenting with GUI data and work on best configuration found in the research paper + getting the emulator working on the backend
- Moran has a linode server we could use but doesn't have much storage (44gb)
- Prototype the backend and test using Render or Vercel
- FSE '25 in Norway due January 13th
- ICSME '25 in New Zealand due in June

### To Do

- [ ] Add Moran and Junayed to project boards?
- [ ] Set up a pre-MVP demo day?

## September 23rd, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- [ ] TA check in review
- [ ] stand up bot
- [ ] updates

### Notes

- GCP and AWS as options for servers
- daily bot will send out stand up notifications the day before meetings (sundays and tuesdays)
- the github bot and lucene may be running on different backends for modularity
- daily bot will keep track of standup updates
- bot shows status of the query in a comment and edits the post when the query is complete

## September 25th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- [ ] IP Contract
- [ ] Server
- [ ] Product backlog
- [ ] Database / ERD

### Notes

### IP Stuff

- Since the paper is published and in the public domain, we could make a company and they technically could not stop us
- Let Junayed know if we take this commercially
- Cite paper and repository

### Servers

- Lucene and GUI processing shouldn't be awfully expensive
- Must be better than a Raspberry Pi
- Moran's linode should be fine but he will handle initial deployment since there are already multiple projects on it
	- No GPU (integrated graphics) so we wouldn't be able to run an emulator on the server
- Could use GCP for a demo

### Database + ERD

- DB would be helpful
- Either SQL or document-based would be fine
	- No fancy relational stuff
- Maintain persistent state of the application between startup and shutdown
- Blob: any file format that is not text
	- Can slow down the DB as usage increases
- Store file paths to source code files to prevent slow downs
	- Going back and forth between the repo and the server would be really slow
	- Copy src to database and have paths to all src files and the application it pertains to
	- Each application would have its own list of paths
	- Moran gave us potential keys - watch the recording
- Could just re-clone every time a push is made to the repo
- API calls to a DB would be a lot easier than file IO

### Product Backlog

- Will be reviewed offline by Moran and Junayed

### Pseudocode

**Initialization (run once)**
1. Connect bot to repo
2. Bot clones repo to server
3. Bot (program) goes through all files
	1. Calculate embeddings
	2. Save embeddings as files
	3. DB holds src file name, embedding file name, and associated app

**Upon Submitted Bug Report**
5. Bot uses API to read text of bug report
6. Save bug report as text file on server and DB
7. Calculate embedding of bug report
8. Run similarity comparison between bug report embedding and all embeddings of src
9. Return most similar with optimizations 

## September 30th, 2024

### Attendance 

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- Professor Check in on Wednesday
- Database Architecture / User Stories
- Diagramming Application Architecture
- Dockerizing
- Does everyone need to replicate Lucene?
- 15 page accountability

### Standup Updates

**Camilo:** Implemented pulling source code and caching it

**Patrick:** Sat in the meeting with Darren and Terry. Will try to get Anaconda working this week

**Darren:** Attempted to get Lucene running on Windows but failed. Switched over to WSL and helped Terry get it running

**Terry:** Worked with Darren to overcome blockers replicating research experiments. Got Lucene and SentenceBERT running on WSL

**Samar:** Wrote 3 pages on server providers

**James:** Set up Epics and child user stories/issues. Attempting to replicate Lucene on macOS

### Notes

- check in
	- leiny is just looking for the same stuff as the TA
- rewatch moran meeting (9/23) and map out database architecture (how everything works with each other)
- sprint goals are almost met, further tasks will be planned for next sprint
- sprint planning after Leinecker check in
- PRIORITY: begin prototyping backend framework
- begin diagramming out use case, user flow, 

## October 2nd, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Retrospective

Patrick
- Threw down some flask code for the backend.
- Can improve by taking on more stuff.

Terry
- Great collaboration
- Reached out to advisors
- Use Jira more (rely on it more)

Camilo
- Wants to do more
- Needs an intro to Jira
- Will take time out to focus on this project
- Wants to help with reproduction

Samar
- No roadblocks
- Did research
- Wrote 3 pages
- Would like to code
- Wants to do more backend

Darren
- Wants to focus on understanding the codebase
- Breaking down each part into different modules and understand the input and output of each module
- go in on documentation

James
- Get everyone on the same page with Jira
- Breaking things down

### To Do

- [ ] Camilo: Throw down bot code in repo for the rest of the team to replicate
- [ ] Camilo: Write documentation on how the Github bot works
- [ ] Create a glossary of "buzzwords"
- [ ] Create a step by step list of how the research code is working2

## October 7th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Updates

**Terry:** Made glossary and added pages to prelim design doc
**Darren:** No updates
**Camilo:** No updates
**Samar:** Updated ERD
**James:** Looking into UniXCoder and began developing a standalone version
**Patrick:** Made server that receives request from Camilo's bot

### Notes

- James' standalone initiative
	- Using UniXCoder without GUI data created in Python from scratch
	- Eventually, let's compare James' version and the research to see if it's worth pivoting

## October 14th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

We'll be back in the full swing of things with a real standup! Patrick and I made some progress on the implementation from scratch so we can talk about that. This week will heavily be focused on everybody getting their 15 pages for the preliminary document in though, and we will take a look at the early status report.
## Updates

**Terry:** 

**Darren:** Analyzed GUI info extraction and made diagrams

**Camilo:** Went back through the paper and annotated it. Also worked on the bot, to make it deployable for multiple people. Running into the same issue as the backend: do we need to be deploying right now or stick to local dev?

**Samar:** Threw together test database and connected with Patrick's backend (committed). No structure yet.

**James + Patrick:** Worked on the paper. Peer programmed and created a new unixcoder experimental branch.

**Patrick:** 

## October 16th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Notes

- Impact of the different types of query expansion?
	- No impact
- What does `appcore` and `text-analyzer` do?
	- Taken from a collaborator
	- Only Lucene
	- No additional details lol
- All approaches used the same configurations
- Moran approves of creating brand new project and transplanting stuff from the research into it
	- "No right way to do it"
	- We will get a better understanding if we build it up from scratch
	- Don't be afraid to reference Junayed's code
- UniXCoder is more straightforward than Lucene
	- Also more potential for stretch goals
- We don't have to use Lucene itself
	- Python packages that implement virtually the same thing (tf-idf methods)
	- Should theoretically perform the same
- UniXCoder was pretrained in the research paper (no fine tuning)
	- Only difference from out-of-the-box UniXCoder is token optimization
	- Token optimization to combat token limit (for encoding)
	- Compress files to avoid hitting the token limit
	- td-idf has no token limits
	- Look at Junayed's code to see how he handles tokenization (pretty important!!)
- Take a look at LongCoder? The token limit is much higher than UniXCoder

- Database1
	- Storing pointers to files on database
	- Use python to fetch filenames from the database and Ladybug can use the paths to read the contents of the file
- Storing embeddings
	- Save it to file extension `.pt` and save it to database
	- Moran doesn't have experience with storing embeddings for a web application (do some research ourselves!!)
	- Store the embeddings and source code on disk (but not very efficient)
	- Check if Mongo has a data format for language model vectors or if we store it as plaintext
- Storing preprocessed code would be better
	- Depends on if we need the raw code for some reason
* Python td-idf packages
	* weka
	* gensim

## October 21st, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Updates

**Terry:** No updates
**Darren:** No updates
**Camilo:** Code updates
**Samar:** No updates
**James:** No updates
**Patrick:** Looked into GitHub Actions for CI/CD pipeline for deployment

### Retrospective

- Camilo and Terry felt more comfortable on architecture after presentation
- Made great progress on overall project timeline
- Met sprint goal

### Sprint Planning

- Preliminary design doc completed
- Finalize architecture
- More tech talks with other components of the project
	- Camilo's bot
	- Patrick and James' UniXCoder
- Begin development and assign roles (dev roles)

## October 28th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Agenda

- [ ] Discuss testing frameworks
- [ ] Bring up "two sprints left"
- [ ] UniXCoder tech talk?

### Updates

**Terry + Darren + Camilo:** Designed architecture
**Samar:** ERD
**James:** Made embeddings + UniXCoder presentation
**Patrick:** No updates

### Notes

- More in-person working meetings
- TIME TO LOCK IN BABY

### To Do

- Attempt to log into the database
	- Finished
- James to deliver presentation

## October 30th, 2024

### Attendance

- [x] James
- [x] Darren
- [x] Samar
- [x] Camilo
- [x] Patrick
- [x] Terry

### Updates

**Terry:** Finished base `preprocessText()`
**Darren:** Finished bug report preprocessing
**Camilo:** Finished git clone
**Samar:** No updates
**James:** No updates
**Patrick:** No updates

### Notes

- Add embeddings under preprocessing for-loop
- Meeting on Friday

### Questions for Junayed

1. How did you determine final states for the buggy projects?
	1. Its the last state in the trace
2. Why Java for preprocessing?
	1. Because of the libraries?
3. Any use for `stop-words-bugs.txt`?
	1. Junayed didn't use it
	2. Try to use both and test which works better
4. Stemmers vs. lemmatizers

### Meeting with Moran + Junayed

- Change normalization to preprocessing
- wordnet lemmatizer to get around lemmatization problem
- Can look into modifying preprocessing
- No need to retain old embeddings
- Edge case: issue opened on a previous commit
- Consider context window of UniXCoder
	- Break the files into shards
	- If a match is done with any of the shards, consider it a match for the file
	- One pass (with GPU) takes about few seconds
	- CPU only is 10 seconds per file
- Provide documentation to the user that initialization takes a bit
- Cache bug reports that came in but dont begin localization until initialization finishes
- Moran approves of DB
	- break files into multiple parts to handle context window
- Could parallelize calculating embeddings