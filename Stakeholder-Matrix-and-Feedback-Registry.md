## Stakeholder Matrix
<img width="792" height="795" alt="image" src="https://github.com/user-attachments/assets/db17faae-3c7e-4460-9d9a-b62080603212" />

Joe and Catherine - Clients  
Peter - Tutor for Sem 2  
Mark - Developer of OrthoVis 1.0

***
## Feedback Log Register (**Pre-Sprint-3 Artifact**)
**NOTE: To streamline the team's internal documentation process, we decided to move away from this manual feedback-logging system on Wiki from sprint 3 onwards. Starting from sprint 4, we are directly converting feedback into action items in our product backlog. This decision is logged in the registry [here](https://github.com/sdpunit/OrthoVis/wiki/Decision-Registry). **

This log captures stakeholder, user, and team feedback, documenting concerns, suggestions, and improvements over time. It ensures continuous improvement, alignment with stakeholder needs, and enhancement of project outcomes.

| Feedback Received | Provided By | Date Provided | Action Required | Action Items | Status | 
| --- | --- | --- | --- | --- | --- |
| The team should integrate an internal formal stand up at the start of Scrum meetings. | Erika | 26/03/2025 | Yes | Integrated Scrum internal stand-ups into work day protocol. | Closed | 
| The team should break down milestones so that more fine-grained progress can be tracked. | Erika | 26/03/2025 | Yes | 1. Added milestones for workflow protocol; <br> 2. Broke down image segmentation and GUI milestones to proof-of-concept/prototype and final implementation stages. | Closed | 
Continue to refine user stories and feature set as development unfolds. | Erika | 26/03/2025 | Yes | Added as backlog item for every sprint. | Closed | 
| The output segmentations of TotalSegmentator have a localization precision too low for downstream tasks (registration of CT to fluoroscopy), where the edges of masks are pixelated/jagged and have noticeable regions of false positives. | Joe | 17/04/2025 | Yes | 1. Contacted Jakob Wasserthal (developer of TotalSegmentator) for suggested solutions to this conceivably common issue. 2. Evaluated all potential solutions in terms of available resources and feasibility within timeframe; logged findings in feedback/decision registries. | Closed | 
| There is no easy solution to improving TotalSegmentator's segmentation precision and classification accuracy on higher-resolution (<1.5mm) CTs, since its model is trained on >1.5mm CTs: <br> 1. Best solution is to fine-tune the model for higher-resolution CTs. <br> 2. If resources unavailable, try thresholding mask voxels by intensity - this is simplest solution since bones have high HU value. | Jakob Wasserthal (Developer of TotalSegmentator), by email. | 22/04/2025 | Yes | 1. Confirmed with Joe and Catherine that CT scans are NOT available for model fine-tuning. <br> 2. Implement thresholding on segmentation masks and received feedback from Joe. | Closed | 
| The number of CT datasets (<20) accessible to us is NOT sufficient to fine-tune model to working standards. (NB: deployed models are typically trained on >1000 CT datasets)| Joe | 24/04/2025 | Yes | Performed thresholding the TotalSegmentator output masks to comparable performance with Simpleware's automated CT segmentation output. <br>  | Closed |  
