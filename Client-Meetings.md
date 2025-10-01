### Table of Contents
- Meeting Template
- Sprint 1
  - [Week 4](#1303)
  - [Week 4 (With Mark)](#1303-1)
  - [Week 5](#2003)
  - [Week 6](#2703)
- Sprint 2
  - [Week 7](#1704)
  - [Week 8 (With Mark)](#2303)
  - [Week 8](#2404)
- Sprint 3
  - [Week 10](#0805)
  - [Week 11](#1505)
  - [Week 12](#2205)
- Sprint 4
  - [Week 1](#2407)
  - [Week 2](#3107)
  - [Week 3](#0708)
- Sprint 5
  - [Week 1](#1408)
  - [Week 2](#2108)
  - [Week 3](#2808)
- Sprint 6
  - [Week 1](#1809)
  - [Week 2](#2509)
  - [Week 3](#0210)

 ***
<details><summary><strong> Meeting Template </strong></summary>

#
**Date**: --

**Location**: --

**Attendance**: --

## Agenda
- []
- []
- []

## Discussion points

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

# 13/03

**Location**: HIVE

**Attendees**: Catherine, Joe, and whole team

## Discussion points

### Q&A about admin matters

#### Access to GPU and training resources

- Murph raised concerns about access to GPU and computing resources.
    
    ⇒ Action: Joe said the team needs to consult the university regarding the possibility of uploading everything to a large computational server (need to follow up)
    

#### End Users of the Program

- The software is intended for users analyzing knee functions, including engineers and surgeons, who may have some knowledge of knee anatomy but lack technical expertise in coding or technology.
    
    ⇒ Implication: The program flow must be intuitive to accommodate non-technical users.
    

#### Project Expectations

- The goal is to apply modern machine learning techniques to improve efficiency compared to Mark’s previous work, there is no expectation about the exact speed or efficiency
- Catherine suggested focusing on a specific section of the project.
- Joe noted that the MATLAB codebase is disorganized, lacks comments, and is difficult to understand.

#### Team Composition & Workflow

- The team has the flexibility to propose its own composition and workflow.
- Joe inquired whether team members have discussed individual skills and interests (yes)
- Catherine emphasized the importance of maintaining a single source of truth
    
    ⇒ Action: a landing page
    
- Murph asked whether the data should be stored locally or on the web. The decision was to keep it **local**.

#### Sprint Planning & Task Breakdown

- Punit requested guidance on dividing tasks into sprints.
- Catherine advised defining the program’s features and tackling one section per sprint.
    
    ⇒ Action: The team should finalize the feature list and work plan by the end of the day to confirm with Mark.
    

#### Segmentation Documentation

- Punit inquired about existing documentation for segmentation.
- References include Mark’s research papers.
    
    ⇒ Action: Look at CT scans to familiarize with bone structure.
    

### Flow of the program


Aung successfully installed the program and requested guidance on usage.

1. Data
    - Import the 3D thing (CT, MRI, etc.), the 2D thing and calibration grid
    - Find the group
        - Healthy
        - OA
        - Total knee replacement
    - Get the patient number
2. Segmentation
    - Remove non-relevant elements from the dataset
    - Processing time varies based on dataset quality:
        - Good CT scans: ~30 minutes.
        - Poor-quality images: Longer processing time.
3. Calibration
    - Calibration grid got from the fluoro → distances and distortion
4. Defining an origin and a reference system (axes and coordinate system) - not necessarily done by the team
    - Define origin, axes, and coordinate system.
    - Multiple approaches available.
5. Overlay the 3D CT onto the 2D video 
    - Align 3D and 2D images to achieve the best match
6. Calculate the motion from the previous projection
7. Visualize the motion of the bone relative to one another ⇒ useful for clinical procedure

## Action items

|Action |Responsible |
|------ |----------- |
|Research on 3D Slicer |Hanna, Roxy, Zhiyuan |
|Research on Simpleware |Punit, Avery, Aung |
|Develop the landing page |Murph |
|Finalize team composition and work plan |Everyone |

***

# 13/03
 
**Location:** Online - Microsoft Teams

**Attendance:** Joe, Mark and whole team

## Agenda

1. Current codebase
2. Is there any existing documentation on OrthoVis operation that we can look over
3. Team composition → how should we integrate with the backend work currently being done?
4. Catherine and Joe have sort of broken up the project into ‘modules’ for us and have recommended getting started with the GUI and Image segmentation - should the team set up our own repository for this with the aim of integrating more complex back-end work a bit further down the line?
5. Image segmentation - 3D Slicer, Simpleware… any recommendations?
6. Training ML models → do we need to get access to equipment at the ANU to aid with this?

## Discussion points

### Codebase & Documentation

- Codebase Access: Joe will provide access to the current codebase.
- Documentation: Mark will check for any existing documentation on OrthoVis operation.

### Team Composition & Workflow

- Mark confirmed that some team members can contribute to the backend algorithm, while the rest focus on the GUI.
- AI & Machine Learning Training:
    - The training will be conducted using Mark’s machine, which has a GPU.
    - No immediate need for additional university resources.

### Image Segmentation & Tools

- Next week, the team will investigate 3D Slicer and Simpleware.
- Insights from Mark:
    - 3D Slicer is built on Python, so reviewing its source code for segmentation would be beneficial.
    - The existing segmentation algorithm is already trained to differentiate parts, making it valuable for the next steps.

### Project Management & Communication

- Development Approach (Mark):
    - The team should start by refining the GUI design, focusing on user interfaces and inputs.
    - More complex backend integration can follow later.
- Repository Setup:
    - Joe will create a shared repository for centralizing materials.
    - The team will share project progress with Mark via Git.
- Communication with Mark: Thursdays are suitable for check-ins.

## Action Items

|Action |Responsible |
|------ |----------- |
|Share access to the current codebase |Joe |
|Check for available documentation on OrthoVis |Mark |
|Begin reviewing 3D Slicer and Simpleware |Team |
|Set up a shared repository for materials |Joe |
|Finalize GUI structure and segmentation testing approach |Team |

***

# 20/03

## Agenda (please record - voice memos)

**Location**: HIVE

**Attendance**: Joe, Catherine, Aung, Avery, Zhiyuan, Roxy, Murph (leaving early for appointment)

**Absence**: Punit (university commitment), Hanna (work commitment)

- Project Update, progress and challenges
    - Personas, scenarios, user stories, features
- Notion → Documents, minutes, task progress etc.
    - Demonstration
    - Do Joe and Catherine want access?
- MVP → establishing the feature set
    - Saving data in OrthoVis 2.0 → should we implement login/authorisation + cloud storage for saving user project files, or should we rely solely on users saving project files locally?
    - Clarification → do we want to retain groups etc. for patients
- Inputs and outputs → Map out data inputs and outputs between each module
    - Clarification from Joe on supplied data

***

# 27/03

**Location**: HIVE

**Attendance**: Joe, Roxy, Avery, Murph, Punit, Aung, Hanna

**Absence**:Zhiyuan (medical reason)

## Agenda

- Project update - Sprint review
    - Report findings about CT segmentation tools:
        - [CT Image Segmentation Tools](https://github.com/sdpunit/OrthoVis/wiki/CT-Segmentation-Tools)
    - Initial GUI story-boarding - ask for feedback
        - [https://www.figma.com/design/uXwJnKzy2dTSG4ZkMkYiNC/OrthoVis-2.0?node-id=0-1&t=RAx2eEp2Rm9ZVCZF-0](https://www.figma.com/design/uXwJnKzy2dTSG4ZkMkYiNC/OrthoVis-2.0?node-id=0-1&p=f&t=RAx2eEp2Rm9ZVCZF-0)
    - Software engineering practice outcomes as previously discussed → Vision, personas, scenarios, user stories, features, product backlog
- Questions:
    - SimpleWare has detailed landmarking for its auto-segmentation (points within tibia, femur, patella) - How detailed should our segmentation be? (only the 3 bones, or landmarks within each bone?)
    - Do you want different views by anatomical planes (coronal, sagittal, axial) in our visualization?
    - What do you mean by “local database”?
    - Direction for next sprint and outcomes understanding.

## Discussion Points

### Sprint 1 Summary

- Murph updated Joe on progress made during Sprint 1 and key milestones achieved.


### CT Segmentation Tools Discussion

**Led by Murph and Avery**

- Tool Evaluation:
    - Avery: Hanna and Punit tested 3D Slicer using various extensions—results were mixed, but the team is currently leaning towards 3D Slicer.
    - Avery also presented a document outlining pros and cons of each tool.
- Licensing & Integration:
    - Murph: Inquired whether segmentation tools can be embedded within the team’s software, considering licensing requirements.
    - Joe: Clarified that the goal is to extract and improve the segmentation aspect of OrthoVis, not to replicate it entirely.
        - Only auto-segmentation is needed.
        - Using Simpleware is unnecessary and overly complex for this purpose.
- Technical Clarifications:
    - Joe:
        - CT data is 3D, and full 3D segmentation is necessary.
        - Landmarks are required to define anatomical axes.
        - It's important to find a tool that allows importing segmented CT data back into OrthoVis.
    - Avery: Asked whether just identifying bones is sufficient or if detailed anatomical landmarks are required.
    - Joe: Confirmed that landmarks are essential.

### GUI & OrthoVis Integration

**Presented by Murph**

- Shared a prototype of the user interface, emphasizing a simple design to reflect OrthoVis’s minimal workflow (compared to tools like Simpleware and 3D Slicer).
- Discussion Points:
    - Joe: Asked if the team has managed to run OrthoVis code on MATLAB.
        - Aung: Tried to explore the code but didn’t fully understand it yet.
    - Joe:
        - Suggested implementing options to save individual components (e.g., hips, femur, tibia).
        - Mentioned that fluoroscopy calibration involves aligning grids per-pixel.
        - Confirmed that CT and fluoro data need to be calibrated together.
        - Noted that registration is currently missing and is a critical step.
        - Praised the visualization ideas—multiple graphs, separate views and angles, downloadable outputs, and plotting movement data in flexible ways.
        - Estimated there will be 7 types of graphs, though not all were specified.

### Data Organization

- Aung: Asked whether all data for a single patient should be stored in one folder.
    - *Joe:* Confirmed.
- Aung: Proposed that this structure could eliminate the need for a full database—file system interaction might suffice.

### Next Sprint Planning

- Murph: Asked for clarification on the team’s direction for Sprint 2:
    - Should the team handle segmentation themselves or continue using third-party tools?
    - How should the backend be structured in Python?
- Joe: Concluded that the team now has a solid understanding of OrthoVis and is in a good position to make forward progress.


***

# 17/04

**Location**: HIVE

**Attendance**: Joe, Roxy, Avery, Murph, Punit, Aung, Hanna, Zhiyuan

## Agenda

- Project update
    - Start of sprint 2 - sprint deliverables, tasks and milestones, new GitHub projects page
        - Interactive GUI prototyping
        - UML diagrams
        - Segmentation visualisation
- Still having issues with original OrthoVis application
- Segmentation proof of concept demonstration

## Discussion Points

***

# 23/04

**Location**: Online - Teams (Meeting Recorded)

**Attendance**: Joe, Roxy, Avery, Murph, Punit, Aung, Hanna, Zhiyuan

## Agenda (Meeting with Mark):

- Talk about our progress (mention that mark is invited to github)
- Share 3d slicer findings

## Discussion points:

- **Mark** : 
  - Asked to send email (if we have any questions) and he'll be responsive relatively quickly
  - Validated the findings from Avery regarding 3D slicer, talked that he's also added threshold in his current version of orthovis
  - Talked about vtk and pyQT libraries, and how they are super useful even in the industry (using in his current job) for 3D rendering
  - Might need mathematical knowledge to display 3D in flouro. Asked to research if vtk library provides such option.
  - Happy to sit down and talk about matlab code if needed

*** 

# 24/04

**Location**: HIVE

**Attendance**: Joe, Catherine, Roxy, Hanna, Zhiyuan, Aung, Murph (online)

## Agenda
- project updates
    - what we have done: segmentation proof of concept, interactive GUI
- clarify UML
- feedback on GUI
- Is the “reference system” a module that we don’t need to do and is it included in the registration part?


## Discussion points:

### Project Updates

- Avery is working on a segmentation proof of concept, exploring the VTK library.

- Work on the GUI is ongoing.

- The segmentation performance has improved significantly — much faster now (Joe).

### Input Options Discussion

- Murph suggested allowing both unsegmented and pre-segmented DICOM as input. 

- Catherine agreed with this idea to streamline importing segmented DICOMs directly.

### Prototype Demonstration

- Murph explained the opening and general data visualization windows.

- Ruohua demonstrated the interactive flow

- Joe's Notes:

    - For fluoroscopy imports, both the video and calibration grid must be saved together.

    - The registration feature will require a significant redesign of the frontend because the one in the backend is different from what the team is currently being used in the GUI.

- Feedback:

    - ✅ Integration of video and plot in one window enhances understanding (Joe).
    - ❔ Link video playback with plot movement (Catherine).
    - ✅ Workflow looks clean (Joe and Catherine)
    - ✅ Logo is well-received (Joe and Catherine
    - ❔ Suggestion: Add color coding to steps when completed (Catherine).

### Reference System Discussion

- A reference system is necessary for plotting but is not strictly part of registration (Joe).

- Current axis and point selection is rigid; improvements are possible.

### Updated Workflow Steps

- Import data 

- Segmentation 

- Calibration 

- Reference System (skipped for now)

- Registration

- Visualization

### UML Diagram Clarification

- The UML diagram was mistakenly included in the agenda.

- Aung needs further input from the team to refine the UML diagram.

### General Discussion

- Catherine asked about the previous week's presentation outcomes.

- Catherine emphasized the importance of starting project documentation early.

## Action Items

|Action |Responsible |Due Date |
|------ |----------- |--------- |
|Investigate and test VTK library for segmentation visualization |Avery, Punit | Next meeting
Plan for dual input support (unsegmented and segmented DICOMs) | Murph, Catherine | Ongoing
Redesign the registration frontend | GUI team | TBD
Implement video-plot synchronization feature in visualization window | Development team | Future sprint
Add color coding to workflow steps when completed | Development team | Future sprint
Provide input to Aung for refining UML diagram | All team members | Before next UML review

# 08/05

**Location**: HIVE

**Attendance**: Joe, Catherine, Roxy, Hanna, Avery, Aung, Murph (online)

## Agenda
- Project updates
    - Sprint 3 goals
    - Team composition
    - VTK segmentation updates and asking about desired features
    - Updates on the UML diagrams and backed coding
    - GUI updates and asking about desired colors and design

## Discussion points
- Team Composition: GUI, Backend, and Segmentation teams
- Aung showed the UML diagram and sequence diagrams for the modules
- Hanna showed the demo opening page and got feedback from Joe and Catherine
    - Catherine wants the buttons to be gold with black text
    - The left panel is fine, but the ratio shoulld be ~1:3 
    - They want a different font, the same as the one used in Figma
- Avery showed the improved segmentation work in 3D Slicer
    - Catherine and Joe agreed that it looks pretty good and much better than the previous one
    - There is a problem that it is still including a bit of another bone or missing a little bit of the segmented bone, which needs to be fixed
- Avery showed the visualization of the segmentation in VTK
    - Joe: what is the purpose of this window?
        - Avery: it is to show the segmentation and the 3D rendering of the bone
    - Joe: having the 3D model of the segmentation, with all the slices and its masks, is a good idea
    - Joe: it's good to have the slicer to zoom in and out
- Sprint 3 goals
    - Getting the segmentation renderer working and running
    - Implement the design pattern and make sure the code is sustainable and maintainable
    - Skeleton GUI
- Joe: The team needs to work on the calibration module with Mark
- Catherine: I don't think the calibration module add too much value to the project, but it is fundamental to the end result
- Joe: The calibration module should allow you to set the calibration if you want to

## Action Items
| Action | Responsible | Due Date |
| --------------------------------------------------------------------- | ------------ | -------------- |
| Update button styling to gold with black text                         | GUI team        | End of sprint |
| Adjust left panel layout ratio to \~1:3                               | GUI team       | End of sprint |
| Change GUI font to match Figma design                                 | GUI team        | End of sprint |
| Refine UML and sequence diagrams if needed                            | Backend team         | End of sprint |
| Fix segmentation to exclude extra bone and capture entire target bone | Segmentation team        | End of sprint |
| Include masks and slice views in 3D model visualization               | Segmentation team        | End of sprint |
| Get segmentation renderer working and running                         | Segmentation team         | End of sprint |
| Implement design pattern for maintainable code                        | Backend team        | End of sprint |
| Build out the skeleton GUI                                            | GUI team        | End of sprint |
| Begin calibration module development with Mark                        | Team w/ Mark | End of sprint |
| Allow manual calibration setting in calibration module                | Team         | End of sprint |

# 15/05
**Location**: HIVE

**Attendance**: Joe, Catherine(online), Hanna, Aung, Murph, Zhiyuan, Punit

**Absence**: Avery, Roxy

## Agenda
- GUI programming coming along well -> bit of a learning curve involved with our tooling etc
- Backend programming (state management) also progressing in parallel to GUI work
- Work continues with utilising VTK to visualise segmentation -> we are nearly there

## Discussion points
- Murph updated on the GUI progress
  - The GUI is coming along well, but there is a learning curve with the tools being used
  - The team got the complete homepage for the application
- Murph asked about the feature to scan and get the exact file when importing data instead of user having to go through the file system
  - Joe: It is hard tell which file is which and the CT includes a lot of files, so it is better to let the user choose the file
- Aung updated on the progress of the backend team
  - Went through the flow of the application
  - Explained the state design pattern
- Punit explained that to run the applicaiton on a laptop, many libraries need to be installed
   $\rightarrow$ suggesting using Docker
   - Joe: the key thing i that someone without any coding knowledge can run the application
- Murph went through the segmentation progress on behalf of the segmentation team
  - The segmentation is coming along well, but still woring on how to combine all views together to improve the visualization
- Punit asked for suggestions on milestones
  - Joe: it is hard to complete all the modules, maybe go with segementation, calibration
  - Catherine: uploading the right file is important and hard
  - Joe: there are soem big blocker, like getting the calibration code working in python and the actual machine learning aspect (having the fluro registered to the CT)
  - Punit: is the algorithm of finding axis just the same as the one in the matlab code?
  - Joe: we might twist it a bit
  - Catherine: one milestone could be to get the coordinate system right, before moving on to the registration

## Action items
| **Action Item** | **Responsible** |
| --------------- | --------------- |
| Continue developing the GUI | GUI Team |
| Decide final method for file import (auto-scan vs. manual selection) | Team |
| Continue refining application flow and implement state design pattern | Backend Team | 
| Investigate Docker setup for easy app deployment on laptops | Punit | 
| Define and prioritize realistic milestones for the project | Team | 
| Clarify and adapt the axis-finding algorithm (from Matlab to Python) | Segmentation Team?  | 

# 22/05
**Location**: Online - Teams
**Attendance**: Joe, Catherine, Aung, Murph, Punit, Zhiyuan, Hanna, Avery, Ruohua

## Agenda

## Discussion points
- Murph and Hanna showed the progress on the GUI (Opening page, New project page, and Segmentation page)
  - Joe: The GUI is looking good, we can modernize the design later
  - Joe: We would like to keep editing the project after created, like adding more description or imports
  -
- Avery showed the segmentation progress (the 3 combined views)
  - Joe: The cross is good, to show the position where we are viewing
  - Joe: Where is the next step of viewing?
- Catherine's feedback: It looks nice, clean and easy to use, so that's very good


# 24/07
**Location**: Online - Teams

**Attendance**: Joe, Catherine, Aung, Murph, Ruohua, Zhiyuan, Hanna, Avery

**Absence**: Punit (exam)

## Agenda
- Project updates and goals for the sprint
  - Saving project data, imports and metadata -> titles, descriptions, timestamps
  - Bringing the UI together -> segmentation pipeline updates
- Goals for the semester ahead -> revisiting the MVP for end of year
  - We should be able to get started on calibration shortly after finalising importing and data saving

## Discussion points
- Joe expressed optimism about the project, especially with Mark now available to support the team.
- Mark mentioned he has already rewritten the 3D translation and rotation code in Python using PyQt and Matplotlib, which the team can now use.
- Mark also noted the importance of resolving cross-platform mouse tracking, which remains a technical challenge.
- Joe emphasized that integrating this functionality will require significant development effort.
- Murph outlined the current sprint goals:
  - Focus on the segmentation pipeline
  - Clarify the project structure
  - Implement data importing
- Avery reported strong progress: segmentation using 3D Slicer is functioning well and completes in under 5 minutes.

# 31/07
**Location**: HIVE

**Attendance**: Joe, Catherine, Aung, Murph, Ruohua, Zhiyuan, Avery, Mark (joined online via Teams)

**Absence**: Hanna (sick)

## Agenda
- GUI demonstration, with a focus on the file system: project creation, adding a name/description, data import and saving. 
- Research on fluoroscopy calibration 
- Updates from the segmentation team: visualising the segmented masks on top of original CT scans, and progress in backend integration. 

## Discussion points
- Murph outlined the current sprint goals:
  - Delivering a running pipeline from data importation to visualisation of segmented masks from the GUI. 
  - Integration of backend with segmentation and GUI. 
  - Starting research on fluoroscopy calibration.
- GUI team:
  - Murph presents the GUI, walks through the creating a project and saving a project.
  - Mark approves of the GUI aesthetic; Murph confirms that the look will continually be modernised in later iterations. 
- Backend team:
  - Aung asks where metadata is stored in CT files. Joe and Mark reply that there are Python packages that handle reading of metadata. 
  - Aung asks if CT files and folders are structured similar to the test data we are given, i.e. 1 CT slice per DICOM file. Joe notes that file format of CT files is different for every sample: e.g. could be 1 CT slice per DICOM file, or as 1 .mha file. Joe confirms that it is up to user to identify correct files and folders for every import. 
- Segmentation team:
  - Avery and Ruohua report recent progress of visualising segmentation masks on top of original CT slices. Mark thinks this is sufficient to move on to calibration, and that the translucency of segmentations is a good to check if they align well with CT. 
  - Avery asks if toggle on/off buttons and 3D rendering of slices is needed or a nice-to-have. Joe and Mark say that they are not necessary for visualisation of segmentation masks. 
  - Joe and Mark advise that the feature to manually remove and add pixels to segmentation masks is a nice-to-have. 
  - Joe will send a hip scan to test the reliability of auto-segmentation.
- Punit asks how to divide workload among team. Mark suggests that at most 1-2 people work on calibration, while the rest of the team work on other modules. 

## Action items
| Action | Responsible | Due Date |
|-------| ------------ | -------- |
| Research on fluoro calibration | Everyone | 06/08 |
| Add feature to manually add/remove pixels to mask | Segmentation team | 06/08 |
| Run auto-segmentation on Joe's hip scans | Avery | 06/08 |
| Backend integration with segmentation | Backend and Segmentation team | 06/08 | 

# 07/08
**Location**: HIVE

**Attendance**: Joe, Aung, Murph, Ruohua, Zhiyuan, Avery, Hanna, Punit 

**Absence**: Zhiyuan

## Agenda
- Update on discussions with the conveners throughout the week regarding some non-value add tasks, setting boundaries for our time in the remaining two sprints
- Sprint review
  - Creating, saving and opening
  - Functional GUI pipeline
  - Updates on producing a segmented CT
- Looking ahead to next sprint -> dividing tasks as per our discussion last week.
## Discussion points
- Murph went through the goals for the sprint and what we have accomplished
- Aung: Is it better to have the user manually select the CT and the fluoro 
  - Joe: it will be easier for the backend to handle the data if the user selects the CT and fluoro 
- Murph and Avery updated Joe on the problem we encountered when integrating the segmentation pipeline with the GUI: now we only have the segmentation renderer as a pop-up window but not integrated in our GUI, which is because of various factors like the compability between the renderer and the GUI, the little time we had and the complexity of the segmentation pipeline
- Avery showed the update from the segmentation team
  - new automatically extracted legends
  - colors for the segmented bones
- Joe: Think about if the pop-up window is that bad? Because we already have a working segmentation renderer, which is good --> maybe give it another day and then move on if it is not working
- Avery: Will Mark be able to give us the source code for the calibration module?
    - Joe: He hasn't worked on the new version, so now we only have the MATLAB version, which you guys already have, in the OrthoVis codebase

# 14/08
**Location**: HIVE

**Attendance**: Joe, Catherine, Mark, Aung, Murph, Ruohua, Avery, Hanna

**Absence**: Zhiyuan and Punit 

## Agenda
- Update on our tutor situation
- Sprint planning, including goals and deliverables 
- GUI updates
- Progress on embedding VTK into the PySide application
- Starting research on Calibration
- Starting research on 3D-2D projection

## Discussion points
- Murph informs clients of tutor changeover, with positive outlook of reduced non-value-add workload and more hours committed to value-add work 
- Avery did a live demo of the data import and existing project process, reporting successful integration between project setup and segmentation pages
- Ruohua showed solid progress towards implementation of manual brush feature for segmentation: 
  - can switch between browse/editing mode on segmentation page by mouse click 
  - can toggle on/off selected masks 
  - Mark: interface very intuitive
- Murph seeks clarification from Mark on technical details of calibration, 3D-2D projection transforms and digital reconstruction 
- Mark: if you have access to GPU, Python code for the calibration module can be shared to the OrthoVis team

# 21/08
**Location**: HIVE

**Attendance**: Joe, Catherine, Mark, Aung, Murph, Ruohua, Avery, Hanna

## Agenda
- Updates for the 3D-2D projection team -> simple 3D display demo, 6 DoF manipulation, plan going forward
- Questions and concerns from the calibration team -> technical aspects of the calibration process
- Demonstration of the segmentation pipeline & updates on the manual brush feature

## Discussion points
- Punit asked some questions from the calibration team

# 28/08
**Location**: HIVE

**Attendance**: Joe, Catherine, Aung, Murph, Ruohua, Hanna, Punit

## Agenda
Project updates, end of sprint wrap up:
- Calibration: Research undertaken, work to continue during the mid term break
- Registration: Extracting frames from Fluoroscopy, next step to flatten and pull in CT masks
- Segmentation team: 
  - Implementing feedback points
  - GUI updates: pipeline pretty much complete
- Looking ahead to the final sprint starting in week 7

## Discussion points
- Murph demonstrated the progress from the Registration subteam (Murph and Hanna): first frame of fluoroscopy integrated into the view, the 3D model can be manipulated in real-time to match the fluoroscopy image
  -> Feedback: looks nice, got the needed features, maybe hide the instructions using a question mark icon or something (make it collapsable) but just leave it for now
- Ruohua and Avery showed the progress on the brush cursor and ROI in Segmentation
  -> Feedback: looks good, keep up the good work and move on!
- Punit and Zhiyuan gave updates on the calibration reasearch

# 18/09
**Location**: Online - Teams
**Attendance**: Catherine, Aung, Murph, Avery

## Agenda
- Addressing feedback on registration page
- Team composition for Sprint 6
  - Continuing and completing calibration
  - Registration components
  - Flattening bone masks
  - Applying transforms
  - Testing our code
  - Possibly polishing GUI elements
- Handover period after this sprint
  - Will the project be part of Techlauncher next year?

## Discussion points
- Updates from Previous Feedback

  - Registration Page: now improved by directly indexing frames from the DICOM, users can scroll through frames normally and see which frame they’re on, aligning with old system functionality and helps when bones are faint or out of frame.
  - Helper: Added a cleaner, less wordy interface with helper guidance that can be toggled on/off.

- Next Steps for Development

  - Replace the placeholder cube with an actual bone mask and register it to the correct bone.
  - Focus on calibration and extracting the mathematical transform to apply to masks in the registration process.

- Two main workstreams for the sprint:

  - Calibration
  - Registration
  - Additional tasks:
    - Implement code testing to support project handover.
    - Polish the GUI.

- Technical Clarifications

  - Calibration uses a perspex box with bead layers for alignment.
  - Fluoroscopic images are taken in 2D (sagittal view); CT scans remain the 3D reference.
  - Box positioning was aligned approximately with the knee during imaging, though some beads have fallen out over time.

- Additional Notes

  - Joe will be absent for the whole sprint due to travel (Rome conference and Canada).
  - Catherine emphasized the non-trivial complexity of recalculating projections when rotating bone masks in 2D.

# 25/09
**Location**: Online - Teams
**Attendance**: Catherine, Aung, Murph, Avery, Hanna, Ruohua, Zhiyuan

## Agenda

- Calibration side of things, hopefully some demos of our work so far
- We’ve made some progress on flattening
- Finalising the final sprint next week, handover work to begin

## Discussion points

- Project updates
  - Progress made on displaying CT bone masks for use in the 2D/3D projection page.
  - Initial issue: masks were too smooth, missing bone detail.
  - Solution: Extract bone regions from CT using the mask, then apply edge detection → results now capture finer bone details for matching to fluoroscopy frames.
  - Next step: flattening (currently a sum without projective transform). Applying the transform should be straightforward with the existing pipeline.
- Goals for Next Week
  - Flattening Team: be able to call the flattening function within the app, import flattened masks into the registration page, and enable movement of the flattened object, enable movement of the flattened object.
- Calibration Team: aim to derive a usable projective relationship for registration.

Go back to [Top ⬆️](#table-of-contents)