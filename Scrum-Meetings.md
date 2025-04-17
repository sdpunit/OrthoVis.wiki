
### Table of Contents
 - Sprint 1
   - [Week 3](#0603)
   - [Week 4](#1303)
   - [Week 6](#2603)
 - Sprint 2
   - [Week 7](#1604)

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

Attendees: Punit, Avery, Roxy, Murph, Hanna, Aung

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

- Roxy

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
|Doing research on local database |Zhiyuan, Roxy | |
|Doing research on front-end part |Murph, Hanna, Roxy | |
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

- Roxy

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

- Roxy   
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


