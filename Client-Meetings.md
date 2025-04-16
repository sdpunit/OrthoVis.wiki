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
        - [[CT Image Segmentation Tools](https://www.notion.so/CT-Image-Segmentation-Tools-1c24e00f2da780978cf2cad469c8c540?pvs=21)](https://www.notion.so/CT-Image-Segmentation-Tools-1c24e00f2da780978cf2cad469c8c540?pvs=21)
    - Initial GUI story-boarding - ask for feedback
        - [https://www.figma.com/design/uXwJnKzy2dTSG4ZkMkYiNC/OrthoVis-2.0?node-id=0-1&t=RAx2eEp2Rm9ZVCZF-0](https://www.figma.com/design/uXwJnKzy2dTSG4ZkMkYiNC/OrthoVis-2.0?node-id=0-1&p=f&t=RAx2eEp2Rm9ZVCZF-0)
    - Software engineering practice outcomes as previously discussed → Vision, personas, scenarios, user stories, features, product backlog
- Questions:
    - SimpleWare has detailed landmarking for its auto-segmentation (points within tibia, femur, patella) - How detailed should our segmentation be? (only the 3 bones, or landmarks within each bone?)
    - Do you want different views by anatomical planes (coronal, sagittal, axial) in our visualization?
    - What do you mean by “local database”?
    - Direction for next sprint and outcomes understanding.

