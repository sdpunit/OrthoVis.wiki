
### Table of Contents
 - Sprint 1
   - [Week 3](#0603)
   - [Week 4](#1303)
   - [Week 6](#2603)
 - Sprint 2
   - [Week 7](#1604)
   - [Week 8](#2304)
   - [Week 9](#3004)
 - Sprint 3
   - [Week 10](#0705)
   - [Week 11](#1405)
   - [Week 12](#2105)
 - Sprint 4
   - [Week 1](#2307)
   - [Week 2](#3007)
   - [Week 3](#0608)
 - Sprint 5
   - [Week 4](#1308)
   - [Week 5](#2008)
   - [Week 6](#2708)
 - Sprint 6
   - [Week 7](#1709)
   - [Week 8](#2409)
   - [Week 9](#0110)

***
<details><summary><strong> Meeting Minute Template </strong></summary>

#
**Date**: --

**Location**: --

**Attendance**: --

## Diccustion points

### Discussion point 1

### Discussion point 2

### Discussion point 3


## Action items

|Action |Responsible |Due Date |
|------ |----------- |--------- |
|------ |----------- |--------- |
|------ |----------- |--------- |
|------ |----------- |--------- |


</details>

***

# 06/03
**Location:** HIVE

**Attendees:** Whole team

## Discussion

### Questions to ask in the next Client Meeting

- GPU requirements?
    - Aung: he could use the quota from another course
- Software access, how to use it and where to get started
    - Hanna: we don’t have the data to run the software anyway, and it takes very long to run, so better have demo video
- Who are the end users
    - Punit: we need to know who are the actual users of the software to generate the user stories
    - Murph: from my understanding, the user stories would be like “As a surgeon, I would like the software to be … so that …”
- Demo video of the running software
- What are the features of the software
- Asking Mark about team composition
- Their availability on Wednesday
- Do they have a benchmark for us to compare against regarding the software quality, running time requirement
- Feedback from people using the UI

### Platforms to use

- Punit: meeting minutes uploaded to Git? → everyone agreed to just use Notion
- Create a Github repo for the code collaboration

### Agenda for weekly meeting

- Punit suggested
    - Updates on progress/hurdle
    - Next week agenda
    - Feedback/Team reflection: what was achieved, what worked well, what to improve, capacity check-ins

## Action Items

|Action | Responsible | Deadline |
|-- | -- | --
|Create personas |   |  
|Create scenarios |   |  
|Create user stories |   |  
|Deadlines for each tasks |   |  
|Create a list of features |   |  
|Create Github repo, CI/CD pipeline |   |  

***

# 13/03

**Location:** HIVE

**Attendees:** Whole team

## Discussion points

### Meeting with Mark on Friday

- 8.30 am Friday
- Questions to ask him:
    - Share his code (Avery)

### Sprint Rubric Breakdown

#### Stakeholder Engagement

- Shared detailed updates with the client, including progress and challenges.
    
    → establish client comms protocol to share progress challenges (Murph)
    
- Incorporated client feedback effectively into tasks and planning.
    
    → make risks/decision/feedback registries (Murph)
    
    → use sprint board in notion (Avery)
    
- Uploaded meeting minutes to the repository or shared via agreed channels.
    
    → share notion to client? create gitlab repo?
    
    → should ask client which one they prefer (Hanna)
    
- Maintained clear communication with the client, providing follow-ups as necessary.

The rest is all about backlog items, meeting deadlines and teamwork

### Sprint planning

- (Murph) Define the modules and put them in backlogs, then pull from backlog the tasks to do in sprint 1

- Work flow

    - 6 sprints

    - Modular tasks

#### Sprint backlog items

- Questions for Mark
- Share Notion with Erika/Clients?
- Personas
- User stories
- Set up Github repositories
- Agenda for next week meeting
- To-do for next week

### Reflection

- What we know
    - Modular parts → setting them as milestones
- What we don’t know
- Needs more clarification
    - input of the software (ask client)
    - need to play around with the current UI
    - MATLAB code for current working of segmentation

## Action items

- Create a decision log in Notion for 3D slicer/simpleware
- Landing page → Murph
- Creating storyboard
- Research on segmentation tools
    - 3D slicer: Punit, Avery, Hanna, Ruohua
    - Simpleware: Murph, Aung, Zhiyuan

***

# 26/03

Location: HIVE

Attendees: Punit, Avery, Ruohua, Murph, Hanna, Aung

Absence: Zhiyuan (medical reason)

## Discussion Points

### General Updates

- Punit suggested using GitHub in addition to Notion—Notion will remain the internal collaboration tool, while GitHub will serve as the public-facing platform for the project.

    → Everyone agreed.

- Avery tried SimpleWare for a session and shared positive feedback:

    - Works better than 3D Slicer

    - Streamlined experience

    - Built-in AI segments parts of the knee

    - Processes images in 2–3 minutes

### Stand-up

- Murph

    ✅ Completed all tasks from last week

    🔜 Finalizing: risk log, MVP document, Figma storyboard

    🚫 No blockers

- Ruohua

    ✅ Checked 3D slicer

    🔜 Working on UML diagram and storyboard

    🚫 No blockers

- Hanna

    ✅ done the same thing with everyone, researched on 3D slicer

    🔜 will continue with testing 3D slicer

    🚫 No blockers

- Aung

    🔜 UML diagram, Use Case diagram

    ⛔ Blocker: Needs help with SimpleWare setup

- Punit

    ✅ Completed same tasks as others

    🔜 Testing 3D slicers

    🚫 No blockers

- Avery

    ✅ Explored SimpleWare

    🔜 Testing 3D slicers, collaborating with Aung on UML

    🚫 No blockers

### Technical Notes
1. Navigation: Need functionality to navigate back and forth between stages of the workflow.

2. CT Data: CT is in DICOM format with 3 planes.

3. Calibration:

- No bone is involved in calibration.

- CT provides known resolution.

- Fluoroscopy (flouro) resolution is unknown, but system can be told its dimensions.

- Calibration aligns flouro with CT.

- CT box contains beads on 2 planes/grids—used for alignment.

- Refer to paper (sent by Joe, ~2010) explaining axes and angle calibration process.

4. Identification: Possibly working with hip parts.

5. Organization: Each person will have their own folder for work/assets.


## Action Items

|Action |Responsible |Deadline |
|------ |----------- |-------- |
|Setting up GitHub project |Punit, Aung, Avery | |
|Playing around with TotalSegmentator | Avery, Punit | |
|Doing research on IDE, language (python), tools for software development |Aung, Avery, Hanna, Zhiyuan | |
|Doing research on local database |Zhiyuan, Ruohua | |
|Doing research on front-end part |Murph, Hanna, Ruohua | |
|Read MATLAB codebase |Everyone | |
|Read Papers (by Joe, Catherine, Mark) |Everyone | |

***

# 16/04

Location: HIVE

Attendance: whole team

## Discussion Points

### Stand-up

- Aung

    ✅ Recorded the video of how orthovis worked

    🚫 Needs time to refamiliarize with project details after the break

- Punit
    ✅ Began exploring the GitHub project setup
    🚫 In the early stages of planning; setting milestones for the current sprint

- Murph
    ✅ Continued work on the front-end components
    🚫 Had quite a busy break

- Zhiyuan

    ✅ Conducted research on the local database

    🚫 Missed the last meeting and catching up

- Ruohua

    ✅ Followed a Figma tutorial to build an interactive prototype

    🚫 No hurdle

- Avery
    ✅ Managed to run the source code  
    🚫 No hurdle

- Hanna

    ✅ Researched Python IDEs, tools for development, front-end frameworks, practiced Python coding

    🚫 High workload due to multiple assignments

### GitHub Project Setup
- Punit showed the team the template for Issue Creation on GitHub
    - state labels are compulsory (consideration, refinement, implementation)
    - story points are not added up to 100, velocity tracking is done by the milestone
    - should we keep the implementation plan?
        - it may make creating issues more time-consuming
        - it is the same as the description that Erika mentioned, may consider changing the title
    - tags
        - decision log: anything that includes reasoning about something we chose
    - ideally we want to create every issue in the “Projects” so that all the tags are accessible
    - deadline: should it be a week or a specific date? → date
    - the appearances of the tabs are still not finalized yet
    - we can filter tasks by an assignee to find tasks assigned to us or assign a task to ourselves, work on it, and drag it tothe  corresponding status

## Action Items
  - Migrate from Notion to Github
  - Decide sprint outcomes
  - Creating Issues, Milestone for the sprint

## End-of-Day Reflections
- Avery   
good - acceptance criteria made me think deeper  
worst - migration

- Ruohua   
Best - github will reduce workload  
Worst - long way to GUI

- Aung  
Best - finding out steps  
worst - import issues

- Punit  
Best - seeing segmentation  
worst - amount of time migration took

- Hanna  
Best - segmentation, we are starting to do tasks that we can see tangible.  
Worst - migration

- Zhinyou  
Best - see segmentation  
Worst - software is good

- Murph  
Best - We have assigned tasks  
Worst - the amount of time it took but it would be beneficial. Github is more visible.

# 23/04

### Capacity check-in (out of 10)

- Punit: 8
- Aung, Murph: 4
- Avery, Ruohua: 5
- Zhiyuan, Hanna: 3

### Standup

- Avery
    - going through Joe’s comments, got in touch with Jacob
    - working on fixing the threshold
    - no blocker
- Zhiyuan
    - notion transition
    - figma, interactive GUI
    - english
- Ruohua
    - notion transition, read some materials about front-end
    - working on figma, research
    - no blocker
- Murph
    - notion transition
    - working with people doing the GUI to finalize the goals of this sprint, do research on tech stack with hanna
    - no blocker
- Aung
    - finding OrthoVis program flow
    - trying the OrthoVis app again and complete the issues assigned on GitHub
    - no blocker
- Punit
    - notion transition, editing wiki, setting up some automations
    - doing research on docker, completing the issues
    - no blocker
- Hanna
    - notion transition
    - tech stack research
    - a lot of assignments going on

### GitHub setup

- Need to discuss on how to treat milestones and deliverables
- Punit: we can create an issue for today tasks and have all the tasks with checkboxes and tick the completed ones at the end of the day
    - Murph: what about we put it in meeting minutes? → cannot mention people in wiki

### Meeting with Mark

- Discuss on what to show Mark
    - Punit: I don’t think we have to go into too much details on our progress with Mark, just think of what advice we need from Mark
    - Murph: probably just show him what Avery has done and ask him about the resolution thing

### Planning

- Punit: we are almost finishing one third of the project (2/6 sprints), so what are we targeting for the next chunk
    
    → second chunk: skeleton of the app, segmentation integrated, calibration
    
    → third chunk: registration, visualization - output video
    
- Punit: need someone to jump on UML with Aung
    - Zhiyuan and Murph can do as he has done with his part in GUI
    - Hanna and Ruohua continue with the GUI

### Reflection

- Avery
    - created table of content for every page
    - almost fell asleep
    - the resolution of the segmented result
- Aung
    - nothing to say
    - should have had some input from GUI people and Avery, which is needed to correct the UML
    - no feedback
- Murph
    - Mark said that Avery’s work is good, GUI design looks cool
    - a bit concerned with the pace of the team
- Zhiyuan
    - doing the interactive GUI
    - not sure about the UML part
- Ruohua
    - doing the GUI
- Punit
    - Mark said that Avery’s work is good, GUI design looks cool, read research papers that help me understand more
    - low capacity
    - the team pace
- Hanna
    - Mark said that Avery’s work is good, GUI design looks cool, interactive GUI is almost done
    - everyone’s capacity is low
    - tasks take more time than estimated

## Agenda for Client Meeting on Thursday

- project updates
    - what we have done: segmentation proof of concept, interactive GUI
- clarify UML
- feedback on GUI
- Is the “reference system” a module that we don’t need to do and is it included in the registration part?

# 30/04

Location: HIVE

Attendance: whole team

## Discussion Points

### Stand-up

- Aung
    - what I did: UML, sequence, use case, class diagrams
    - what I will do: fix the mistakes I made in the UML diagrams
    - blocker:
- Avery
    - what I did: working on the segmentation, looking at the mask
    - what I will do: try to get a working version of segmentation
    - blocker: none
- Murph
    - what I did: working on the GUI on figma
    - what I will do: helping Aung with the UML diagrams
    - blocker: none
- Hanna
    - what I did: working on the interactive GUI on figma
    - what I will do: presenting the tech stack research, help with the UML diagrams
    - blocker: none
- Zhiyuan
    - what I did: interactive GUI on figma
    - what I will do: help with the UML diagrams
    - blocker: 
- Ruohua
    - what I did: interactive GUI on figma
    - what I will do: fix some issues in the GUI, help with the UML diagrams
    - blocker: none
- Punit
    - what I did: did research on segmentation and the project
    - what I will do: help with the UML diagrams, work on the segmentation
    - blocker: none

### UML Diagrams Discussion
- Aung talked about the issues with the current UML diagrams
    - Some parts are still too abstract and need to be more specific
- To fix the issue
    - Need more details from Avery to understand the segmentation process
    - Need input from the GUI team to understand the flow of the application

## Next Srint Planning
- Team composition
    - GUI
    - Segmentation
    - Backend 

# 07/05
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Ruohua, Zhiyuan
**Absence:** Murph (illness)

## Discussion Points

### Capacity Check-in (out of 10)
- Aung: 7.5
- Punit: 5
- Avery: 7
- Ruohua: 6
- Zhiyuan: 7
- Hanna: 7


### Sprint Planning

- Team composition
    - GUI : Murph (techlead), Hanna
    - Segmentation: Avery (teachlead), Ruohua
    - Backend: Aung (techlead), Zhiyuan
    - Connecting the dots: Punit
    - Minuting: Hanna

* Each team will work on a separate branch and merge them into the main branch at the end of the sprint

- GUI
    - Design the GUI skeleton of the app based on the Figma prototype

- Segmentation
    - Look at how to visualize the segmentation results
    - Translate the code from Python to VTK

- Backend
    - Defining classes, integration of state design pattern

### Stand-up
- Aung
    - what I did: confirm diagrams with the team
    - what I will do: create class and state design pattern in the project
    - blocker: implementing design pattern i Python is new
- Avery
    - what I did: working on segmentation in python
    - what I will do: moving the segmentation code from python to VTK
    - blocker: no blocker
- Ruohua
    - what I did: refine some issues in the UML, incorporate the feedback from client to the Figma prototype
    - what I will do: moving the segmentation code from python to VTK
    - blocker: need more understanding of the segmentation process and 3D Slicer
- Punit
    - what I did: organizing the remaining issues, helping with the UML diagrams
    - what I will do: research on PySide and how to set up data combination with UML
    - blocker: need more time for research
- Zhiyuan
    - what I did: working on UML diagrams
    - what I will do: update new version of UML design pattern
    - blocker: time for GP
- Hanna
    - what I did: doing tech stack research, testing out PySide framework
    - what I will do: famaliarize with PySide, do more reasearch on GUI design in Python
    - blocker: designing the GUI in Python is new

### Reflection
- Aung
    - best part: nothing
    - worst part: familiarizing with the Python OOP design pattern
    - concerns: implementing the design pattern in Python needs more time
- Avery
    - best part: getting some features working in VTK
    - worst part: having to fix the milestones
    - concerns: no concerns
- Ruohua
    - best part: understanding the segmentation process 
    - worst part: experiencing some issues with the VTK
    - concerns: not very familiar with 3D Slicer and VTK
- Zhiyuan
    - best part: we have the very first draft of the code for backend
    - worst part: I was only able to present in a very short time
    - concerns: no concerns
- Punit
    - best part: seeing how PySide is easy to use and how it can be used to create a GUI
    - worst part: not having Murph here
    - concerns: people might lose motivation
- Hanna
    - best part:
    - worst part:
    - concerns:

### Client Meeting Agenda
- Project updates
    - Sprint 3 goals
    - Team composition
    - VTK segmentation updates and asking about desired features
    - Updates on the UML diagrams and backed coding
    - GUI updates and asking about desired colors and design

# 14/05
**Location:** HIVE

**Attendees:** Hanna, Aung, Punit, Ruohua, Zhiyuan, Murph

**Absence:** Avery (illness)

## Discussion Points
### Stand-up
- Aung
  - what I did: worked on the UML diagrams, set up the design pattern in the project
  - what I will do: working with the GUI team and discussing with everyone about the UML diagrams
  - blocker: Avery is not here
- Punit
  - what I did: worked with Aung on the UML diagrams, learnt about GUI and PySide
  - what I will do: looking at Avery's code, trying to merge with the 'dev' branch, working with Aung on the UML diagrams
  - blocker: Avery is not here
- Ruohua
  - what I did: worked on the segmentation with Avery
  - what I will do: starting with the VTK official documentation
  - blocker: none
- Zhiyuan
  - what I did: worked on the UML diagrams
  - what I will do: creating the class diagram with Aung
  - blocker: having health check-up so need to leave early
- Murph
  - what I did: 
  - what I will do: catching up with Hanna and getting started with the GUI
  - blocker: catching up with the team
- Hanna
  - what I did: PySide research and tutorials on designing the GUI in Python
  - what I will do: continue with the GUI design and work with Murph
  - blocker: none

### Capacity Check-in (out of 10)
- Aung: 5
- Ruohua: 6
- Zhiyuan: 5
- Punit: 7
- Hanna: 5
- Murph: 7

### Reflection
- Aung
  - best part: 3D rotation in the segmentation part
  - worst part: physically present, but mentally not
  - concerns: none
- Ruohua
  - best part: got 3 views for 3 angles and slicer for the segmentation
  - worst part: Avery is not here 
  - concerns: none
- Punit
  - best part: meeting with Avery shows that we are on the right track
  - worst part: the amount of time it took to set up docker, absence of people
  - concerns: no time to work on the project outside of the working day
- Muph
  - best part: started to write some code and got some actual work done, connecting everything together for the GUI
  - worst part: didn't anticipate the learning curve for PySide 
  - concerns: none
- Hanna
  - best part: got the complete opening page integrating the feedback from the client, worked toghether with Murph to figure out the project structure and GUI team workflow
  - worst part: the learning curve for PySide
  - concerns: none

# 21/05

## Capacity check-in (out of 10)

- Ruohua: 6, 2 deadlines
- Zhiyuan: 5/6, no deadlines
- Murphy: 7, a lot of deadlines
- Hanna: 5, 2 deadlines
- Avery: 5, exams prep
- Punit: 7/8, no urgent deadlines
- Aung: 5, 1 deadline

## Stand-up
- Aung
  - what I did: worked with Zhiyuan to fix the class diagram, learned about the click event in the GUI
  - what I will do: implement the click event in the GUI
  - blocker: none
- Punit
  - what I did: worked on Docker (it is working for segmentation part)
  - what I will do: working on the GUI part with Docker
  - blocker: none
- Avery
  - what I did: looked at what Ruohua worked
  - what I will do: finishing the VTK visualization (doing the layout in 3D Slicer fashion)
  - blocker: none
- Murph
  - what I did: caught up with the GUI team, learning PySide, setting up the framework for the GUI team
  - what I will do: continue designing the GUI and linking it with the backend
  - blocker: designing the GUI in the designer tool
- Zhiyuan
  - what I did: worked on the class diagram with Aung, worked on some functions in the backend
  - what I will do: making the homepage working
  - blocker: none
- Ruohua
  - what I did: worked on the 3D rendering and segmentation
  - what I will do: finishing the VTK visualization
  - blocker: none
- Hanna
  - what I did: worked on the GUI design and PySide
  - what I will do: completing the GUI for Import feature
  - blocker: learning curve for PySide
  
## End-of-Day Reflections
- Murph
  - best part: tangible output
  - wort part: project management
  - concerns: none
- Avery
  - best part: tangible output and accurate effort estimation
  - wort part: learning curve for VTK
  - concerns: the workload is much higher than expected
- Ruohua
  - best part: combined 3 views in the segmentation part
  - wort part: not able to finish the mask
  - concerns: none
- Zhiyuan
  - best part: interactive page working
  - worst part: none
  - concerns: learning PySide
- Aung
  - best part: the buttons are working
  - worst part: none
  - concerns: studying the MVC architecture
- Hanna
  - best part: working GUI, Aung not having the worst part
  - wort part: layout in PySide designer 
  - concerns: making the application look good takes more time than expected
- Punit
  - best part: creating a feedback template, getting things done
  - wort part: discusisng the way we create an issue about the agenda item
  - concerns: none

# 10/07
**Location:** Zoom
**Attendees:** Hanna, Aung, Punit, Avery, Murph
**Absence:** Ruohua, Zhiyuan

## Discussion Points
- The team checked in on current situations of each member, including their availability and workload, how they are feeling about the project, and next steps for the project in the coming semester
- The team agreed to start wrapping up any remaining tasks from last sprint and prepare for the next sprint
- The team decided to have a check-in meeting on Monday to check the progress of the project and plan for the next sprint

# 23/07
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Murph, Zhiyuan, Ruohua (online)

## Discussion Points
- Checked in with everyone about their current situation, availability, and workload
- Discussed the current status of the project and what needs to be done in the coming sprint
- Getting to know the new tutor (notes taken)

## End-of-Day Reflections
- Murph
  - best part: building relationship with the new tutor
  - worst part: missing half of the team, difficult to make decisions
  - concerns: catch-up work to do outside of the working day

- Aung
  - best part: figured out the structure of an OrthoVis project
  - worst part: longer meeting than expected
  - concerns: the workload might be higher than expected   

- Zhiyuan
  - best part: got the basic backend code for data import
  - worst part: having problem with loading CT/fluoro into Python
  - concerns: storage of the data

- Hanna
  - best part: figured out the structure of an OrthoVis project and created some PBIs for the sprint
  - worst part: missing half of the team, difficult to make decisions
  - concerns: a bit behind for this sprint, need to catch up

# 30/07
**Location:** HIVE

## Capacity check-in (out of 10)
- Punit, Murph: 10
- Hanna, Ruohua: 8
- Aung: 6.5
- Zhiyuan, Avery: 7

## Stand-up
- Punit
  - what I did: nothing much, just catching up with the team and busy with exams
  - what I will do: discuss the project direction with the team
  - blocker: unsurity about the sprint and the outcome
- Murph
  - what I did: sprint planning, PBI creation
  - what I will do: clean up the UI, make sure the NavBar is working, helping Avery with VTK
  - blocker: didn't have much progress last week
- Aung
  - what I did: metadata and folder structure for the project
  - what I will do: finalize the folder structure, work on the backend with Zhiyuan
  - blocker: not understanding segmentation process
- Zhiyuan
  - what I did: worked on the backend, folder structure, successfully imported CT and fluoroscopy data
  - what I will do: work on the backend
  - blocker: having an exam
- Ruohua
  - what I did: nothing much because of medical reason
  - what I will do: catching up with the team, working on the segmentation with Avery
  - blocker: none
- Avery
  - what I did: nothing much because of exams
  - what I will do: work on segmentation interface with Ruohua and discuess with GUI team
  - blocker: none

## Tutor Meeting Debrief
  
- New risks realized: 
  - there could be unknown expectations from the tutor
  - non-value adding tasks may consume more time than value adding tasks
- Stakeholder matrix
    - Mark (client): high influence, low interest
    - Joe, Catherine (clients): high influence, high interest
    - Peter (tutor): high influence, high interest
    - Alex, Penny (course convener): medium influence, low interest
    - Team members: high influence, high interest
  
## Sprint Planning
- Pipeline from data import to segmentation
  - saving files and creating project
  - getting the actual 3D visualization from VTK to GUI
  - getting the GUI working properly
- Research on Calibration

## Agenda Items
- Hanna: navigation bar, segmentation page
- Avery: visualize the mask on top of CT and integration with the GUI
- Aung: merge backend code with Zhiyuan's, display the VTK segmentation result in the GUI
- Zhiyuan: Import and Save buttons, 
- Murph: navigation through all pages, file system
- Ruohua: mouse listener in the 3D visualization

## End-of-Day Reflections
- Punit
  - best part: everyone was working together and produced good output
  - worst part: non-value adding tasks took more time than expected
  - concerns: need to be on the same page with the tutor
- Murph
  - best part: first time actually collaborating across sub-teams, new work day protocol is good
  - worst part: slow at the start of the day
  - concerns: the ratio of non-value adding and value adding tasks
- Aung
  - best part: project directory is set up properly
  - worst part: nothing
  - concerns: nothing
- Ruohua
  - best part: completed the mask part
  - worst part: nothing
  - concerns: nothing
- Zhiyuan
  - best part: getting the backend working for save, data import and file structure
  - worst part: nothing
  - concerns: nothing
- Avery
  - best part: managed to get part of the integration with the backend done, good progress on the segmentation
  - worst part: not clear how to integrate the segmentation with the GUI
  - concerns: may need another approach for velocity tracking
- Hanna
  - best part: got tangible output and a lot of progress done regarding the GUI and backend
  - worst part: nothing
  - concerns: segmentation integration with GUI

# 06/08
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Murph, Ruohua, Zhiyuan

## Capacity check-in (out of 10)
- Punit, Murph, Ruohua, Avery, Hanna: 8
- Aung: 6
- Zhiyuan: 9

## Stand-up
- Avery
  - what did I do: worked on the mask for segmentation, integrated with the backend team
  - what will I do: continue working on the mask, integrate with the GUI team
  - blocker: none
- Ruohua
  - what did I do: worked on the mask for segmentation
  - what will I do: continue working on the mask, integrate with the GUI team, add some features
  - blocker: none
- Zhiyuan
  - what did I do: worked on the backend
  - what will I do: continue working with the GUI team to integrate the backend with the GUI
  - blocker: showing error message for the program
- Aung
  - what did I do: worked on the metadata and folder structure for the project
  - what will I do: continue working on the save and import features
  - blocker: none
- Murph
  - what did I do: worked on the GUI and admin stuff, stakeholder matrix
  - what will I do: continue working on the GUI and pick up any work that needs to be done or do research
  - blocker: none
- Punit
  - what did I do: worked on admin stuff, non-value adding tasks
  - what will I do: continue working on the CI/CD pipeline, admin stuff
  - blocker: tutor meeting
- Hanna
  - what did I do: GUI for segmentation page and navigation bar
  - what will I do: finish up anything left for the GUI team and integrate with the segmentation team
  - blocker: none 

## End-of-Day Reflections
- Zhiyuan
  - best part: delete button for import lists and warning popup for errors
  - worst part: merge conflicts
  - concerns: VTK ingtegration
- Avery
  - best part: seeing all the features of the renderer done and getting towards integration
  - worst part: dealing with VTK is frustrating
  - concerns: compatilibty issues from different modules
- Murph
  - best part: nailed the sprint review
  - worst part: VTK integration
  - concerns: none
- Aung
  - best part: working within the backend team 
  - worst part: VTK integration
  - concerns: underestimation of resources for tasks
- Ruohua
  - best part: adding automatic legend feature to segmentation mask
  - worst part: merge conflicts
  - concerns: none
- Hanna
  - best part: completed the GUI for project setup page with all buttons working properly, sprint review went well
  - worst part: learning curve for PyQt widgets designer
  - concerns: the time we have for value adding tasks may not be enough
- Punit
  - best part: the new space has room for people to work both collaboratively and independently
  - worst part: more than 2 hours time spent with tutor which took away significant time from reflection/work/sprint retrospective
  - concerns: the amount of work that is remaining in limited days

# 13/08
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Murph, Ruohua, Zhiyuan

## Capacity check-in (out of 10)
- Hanna, Ruohua, Murph, Avery: 6
- Aung: 8
- Punit: 4
- Zhiyuan: 0

## Sprint Planning
- Deliverables
  - Fully integrated segmentation and GUI
  - Functional manual brush feature
  - 3D reconstruction of fluoroscopy and CT data
  - Decomposed calibration into smaller modules to implement (formula, etc.)
- Team composition
  - Avery, Aung: segmentation intergration
  - Zhiyuan, Punit: calibration research
  - Murph, Hanna: digital reconstruction
  - Ruohua: manual brush 

## End-of-day reflections
- Aung
  - best part: managed to fix project creation part
  - worst part: struggling with the CT diplay in the GUI
  - concerns: none
- Punit
  - best part: meeting with the new tutor, knowing that the team is on the right track
  - worst part: not in the best state to do research
  - concerns: if there will be any last minute issues pop up 
- Ruohua
  - best part: implemented two modes for segmentation mask (edit and browse)
  - worst part: the manual brush feature is hard and learning curve is steep, removing and adding pixel
  - concerns: difficulty of the manual brush feature
- Hanna
  - best part: meeting with the new tutor
  - worst part: confusion regarding the digital reconstruction
  - concerns:
- Avery
  - best part: getting the imported CT from project setup page to the segmentation page
  - worst part: dealing with the integration 
  - concerns: the progress is a bit too slow
- Murph
  - best part: tutor meeting, getting started with the digital reconstruction research, have questions to ask the client
  - worst part: low energy level
  - concerns: none
- Zhiyuan
  - best part: 
  - worst part: 
  - concerns:

# 20/08
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Murph, Ruohua, Zhiyuan

## Capacity check-in
- Hanna: 6
- Ruohua, Zhiyuan, Avery: 7
- Murph, Punit: 8
- Aung: 4

## Stand-up
- Ruohua
  - what I did: added a feature to show the current mode the user is working in
  - what I will do: manual brush feature
  - blocker: none
- Zhiyuan
  - what I did: did some research on the calibration 
  - what I will do: continue working on the calibration part 
  - blocker: changed laptop so need to set up the environment again
- Hanna
  - what I did: started the research on 3D to 2D projection
  - what I will do: continue working on the 3D to 2D projection
  - blocker: worried about the difficulty of the part I'm working on
- Murph
  - what I did: started researching on 3D to 2D projection, got some findings
  - what I will do: starting to do the projection, thinking about the reversed 
  - blocker: none 
- Punit
  - what I did: research on calibration techniques
  - what I will do: continue working on the calibration research
  - blocker: a long working day 
- Avery
  - what I did: the integration of the segmentation into GUI, it's partly working
  - what I will do: debugging the segmentation part
  - blocker: none
- Aung
  - what I did: fixed the import and hard coded part
  - what I will do: fix the merge conflict and fix bugs in the segmentation part
  - blocker: none

## End-of-Day Reflections
- Zhiyuan
  - best part: figured out how the fluoroscopy look, good start for calibration
  - worst part: might need to change the existing data structure
  - concerns: difficulty of the calibration
- Ruohua
  - best part: finished the manual brush feature
  - worst part: did not have much progress in the morning
  - concerns: none
- Aung
  - best part: completed some parts of the refactoring, debugged the segmentation
  - worst part: there are a lot more refactoring to be done
  - concern: how to start with calibration
- Avery
  - best part: finished the manual brush feature
  - worst part: a lot of refactoring to be done
  - concern: unsure about the calibration
- Punit
  - best part:getting more work done than last week
  - worst part: calibration is a blocker, CI/CD pipeline is frustrating
  - concern: the amount of work that is left to do
- Murph
  - best part: the pathway for the 3D to 2D projection is becoming clearer
  - worst part: none
  - concern: there might be more work to do
- Hanna
  - best part: got some progress for the 3D to 2D projection
  - worst part: still facing challenges with the implementation
  - concern: there will be much more work as moving forward with 3D to 2D projection

# 27/08
**Location:** HIVE
**Attendees:** Hanna, Aung, Avery, Murph, Ruohua, Zhiyuan, Punit (online)

## Capacity Check-in
- Hanna, Punit: 4
- Aung: 2
- Zhiyuan, Murph, Ruohua: 6
- Avery: 3

## Stand-up
- Ruohua
  - what I did: manual brush feature
  - what I will do: add a feature for resizing the brush
  - blocker: none
- Zhiyuan
  - what I did: caught up with the client meeting, calibration research
  - what I will do: obtain the calibration grid
  - blocker: none
- Hanna
  - what I did: first step for the 3D to 2D projection
  - what I will do: 
  - blocker: 
- Murph
  - what I did: 3D to 2D projection 
  - what I will do: get the first frame of the CT, get the CT flattened
  - blocker: none
- Punit
  - what I did: calibration research, got the questions answered by Joe and Mark
  - what I will do: CI/CD pipeline, docker setup
  - blocker: being tired today, so may not be very productive
- Avery
  - what I did: refacotring (mainly for segmentation page)
  - what I will do: doing the ROI for the user to choose the region of segmenented bones
  - blocker: steep learning curve
- Aung
  - what I did: refactoring, debugging
  - what I will do: join the 3D to 2D projection sub-team to help
  - blocker: learning curve for the projection

## End-of-Day Reflections
- Hanna:
  - best part: made progress on the 3D to 2D projection
- Avery:
  - best part: implemented the brush size feature and ROI, seeing the progress from Registration subteam
  - worst part: steep learning curve
  - concerns: unsure about the calibration
- Punit:
  - best part: got some closure for CI/CD
  - worst part: none
  - concern: none
- Ruohua:
  - best part: all features of segmentation are done
  - worst part: none
  - concern: unsure about calibration
- Zhiyuan
  - best part: learned more about the calibration part
  - worst part: wasted time on finding the grid parameter
  - concern: none
- Aung
  - best part: brush feature in segmentation done
  - worst part: low capacity and productivity
  - concern: none
- Murph
  - best part: integrate the fluoro into the module and extract the first frame
  - worst part: none
  - concern: none

# 17/09
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Ruohua, Zhiyuan, Murph(online)

## Capacity check-in (out of 10)
- Punit: 8
- Aung, Muph: 4  
- Zhiyuan: 7
- Ruohua, Avery: 5
- Hanna: 6

## Sprint Planning
- Deliverables
  - Completed and functional calibration module
  - Flattened and draggable bone mask for 3D-2D reconstruction
  - Projection of 3D bone onto 2D fluoroscopy
  - Unit tests for all completed modules
- Pipeline process
  1. Calibration
     - Input: calibration grid, fluoroscopy data
     - Output: calibration parameters (intrinsic and extrinsic)
  2. Flattening the bone mask (Joe mentioned in demo video)
     - Input: CT data, segmentation mask
     - Output: flattened 2D bone mask
  3. 3D-2D Reconstruction
     - Input: flattened bone mask, fluoroscopy data, calibration parameters
     - Output: projected 2D bone mask on fluoroscopy images
- Team composition
  - Calibration: Zhiyuan, Punit
  - Flattening bone mask: Avery, Ruohua
  - 3D-2D reconstruction: Hanna, Murph 
  - Testing: Aung

## End-of-Day Reflections
- Aung
  - best part: got a talking session with the team to boost my mood, finished displaying recent projects, partially done with the tests
  - worst part: none
  - concerns: none
- Murph
  - best part: 
  - worst part: 
  - concerns:
- Zhiyuan
  - best part: had some progress on the calibration part
  - worst part: missing Murph
  - concerns: none
- Ruohua
  - best part: on the same page with team members about calibration and flattening bone mask
  - worst part: not very productive and unsure about the projection part
  - concerns: unsure about the ability to complete the calibration in time
- Avery
  - best part: set goals for the sprint
  - worst part: not very productive
  - concerns: unsure about the ability to complete the calibration in time
- Hanna
  - best part: got clear goals for the sprint and compliments from tutor
  - worst part: unsure about the projection part
  - concerns: the difficulty of the flattening bone mask and projection part

# 24/09
**Location:** HIVE
**Attendees:** Hanna, Aung, Punit, Avery, Ruohua, Zhiyuan, Murph

## Capacity check-in (out of 10)
- Hanna, Ruohua: 6
- Avery, Zhiyuan, Murph: 7
- Aung: 5
- Punit: 6.5

## Stand-up
- Murph
  - what I did: catching up with the team, fixing the registration UI
  - what I will do: look at the flattening bone mask part 
  - blocker: none
- Zhiyuan
  - what I did: reproduced the Matlab code for calibration in Python
  - what I will do: continue working on the beads detection part
  - blocker: not sure about the results
- Aung
  - what I did: recent projects part, unit tests
  - what I will do: complete unit tests
  - blocker: none 
- Punit
  - what I did: working on calibration part
  - what I will do: continue working on calibration part
  - blocker: none
- Hanna
  - what I did: nothing much, fixed the UI for registration
  - what I will do: continue working on the registration UI and jump into the flattening bone mask part
  - blocker: none
- Avery
  - what I did: discussed with the team about the flattening bone mask
  - what I will do: continue working on the flattening bone mask
  - blocker: none
- Ruohua
  - what I did: on the same page with team members about calibration and flattening bone mask
  - what I will do: looking at the flattening bone mask part
  - blocker: having assignment due today

## End-of-Day Reflections
- Aung
  - best part: finished the unit tests
  - worst part: none
  - concerns: none
- Murph
  - best part: got the prototype for flattening bone mask
  - worst part: feeling tired
  - concerns: nothing much for the client meeting agenda
- Zhiyuan
  - best part: made the calibration part work seperately
  - worst part: none
  - concerns: none
- Ruohua
  - best part: bonding with the team
  - worst part: only one work day left to complete the calibration
  - concerns: unsure about the ability to complete the calibration in time
- Avery
  - best part: bonding with the team, bone edges detection by Murph
  - worst part: everything has not been integrated yet
  - concerns: unsure about next week
- Punit
  - best part: ready to complete the calibration window
  - worst part: the productivity is low
  - concerns: nothing
- Hanna
  - best part: fixed the mouse interaction for the 3D view
  - worst part: not very productive
  - concerns: the motivation is going down

[$\Uparrow$ Up to top](#top)
