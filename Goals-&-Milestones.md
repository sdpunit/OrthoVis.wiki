### Table of Contents
- [Minimum Viable Product](#minimum-viable-product-mvp-description)
- [Goals](#goals)
- [Milestones 1](#milestone-1)
- [Sprint 1](#sprint-1)
    - [Sprint Deliverables](#sprint-deliverables)
- [Sprint 2](#sprint-2)
    - [Sprint Deliverables](#sprint-deliverables-1)
- [Sprint 3](#sprint-3)
    - [Sprint Deliverables](#sprint-deliverables-2)
- [Sprint 4](#sprint-4)
    - [Sprint Deliverables](#sprint-deliverables-3)
- [Sprint 5](#sprint-5)
- [Sprint 6](#sprint-6)

# Minimum Viable Product (MVP) Description

The OrthoVis 2.0 2025 Student team defines the Minimum Viable Product (MVP), which is to be delivered at the end of the 2025 academic year, as follows. 

1. **A functionally equivalent application to OrthoVis 1.0**. The new application should be able to perform all functions that the legacy application was able to perform. This includes;
    - Creating new projects
    - Importing medical imaging files (CT and Fluroscopy)
    - Image segmentation
    - Image calibration and defining axis
    - 2D/3D image registration
    - 3D joint movement visualisation
    - Bone relative movement graph visualisation.
2. **Enhanced performance and usability.** OrthoVis 2.0 needs to operate much more efficiently than OrthoVis 1.0, with desired processing time a matter of minutes, compared to up to 18 hours previously. The application needs a clean and intuitive design which helps the user step through operation to reach final output quickly and easily.
3. **An application which is platform agnostic.** OrthoVis 2.0 should run on most systems, not just windows.
4. **A an effective user guide.** The team will develop and deliver a comprehensive public-facing user guide which will be uploaded to the project’s GitHub page, at a minimum.

# Goals

# Milestone 1

1. Workflow protocol established ✅
2. Feature requirements ✅
3. CT segmentation (proof-of-concept) 
4. GUI prototype implementation 
5. Functional GUI implementation

# Sprint 1

Sprint 1 focuses on project set up and defining the scope of the project. In the first sprint the team also investigates the capabilities of 3D segmentation programs while creating initial GUI story-boards.

## Sprint Deliverables

1. Project Setup
    - Personas 
    - Scenarios 
    - User Stories 
    - Defined feature set
2. Proof-of-Concept CT Segmentation 
    - Test 3D Slicer, Simpleware and TotalSegmentator on data to demonstrate processing time for each program
3. Initial (static) GUI Prototype
    - Digital story-boarding

# Sprint 2 
Sprint 2 focuses on developing the higher-level design of our software, aligning our clients' vision with the software's technical requirements. We make more concrete the idea and prototypes sketched out from the last sprint, by translating the functional requirements at hand into technical modules/classes/functions, and map out their dependencies. 

## Sprint Deliverables
1. Interactive GUI Prototype in Figma 
2. UML diagrams 
    - Design patterns
    - User case diagram
    - Class diagram
    - Sequence diagram     
3. Visualisation of CT segmentation masks
    - Improve precision of TotalSegmentator's segmentation masks by thresholding 
    - Develop renderers in 3 split views (axial, coronal, sagittal)

# Sprint 3
Sprint 3 aims to refine and finalise the back-end framework of our application, as well as starting to build the skeleton framework for the first part of the GUI. As the application is linear in its operation, the team will focus on initial developments of the beginning parts of the application... start up, project creation, segmentation. The segmentation team will also work on creating visualisations using the VTK library.

## Sprint Deliverables
1. Complete back-end project design including UML diagrams
2. Produce initial interactive VTK visualisation for raw and segmented CT
3. Finish skeleton framework for first 3 GUI pages -> Welcome, project setup and segmentation

# Sprint 4
Sprint 4 focuses on completing the pipeline of the first part of the application. After this sprint, we should be able to start the application, create a new project (or open an existing one), import CT data, and segment the raw CT. After this sprint we want to move forward from project setup and segmentation and further modules of the application.

## Sprint Deliverables
1. Integrate VTK 3D CT visualisation into current GUI
2. Create project, save project, and open existing projects
3. Save a segmented CT to a project
4. Undertaking and delivery of a body of research regarding the way forward with fluoroscopy calibration for next sprint

# Sprint 5

# Sprint 6