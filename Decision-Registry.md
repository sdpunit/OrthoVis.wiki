This log records key project decisions, including the rationale, alternatives considered, and stakeholders involved. It ensures transparency, accountability, and provides a reference for future decision-making.

# Decision Log Register
*** 
| Decision Description | Date Opened | Main Contributors | Status | Outcome and Rationale | Date Closed |
| --- | --- | --- | --- | --- | --- | 
| [[CT Segmentation Tools]] | 19/03/2025 | Avery, Aung, Hanna, Punit | Closed | We have decided to use TotalSegmentator as our CT segmentation tool, for the following reasons: 1. Its source code is fully open-source, written in Python and available as a [GitHub repository here](https://github.com/wasserth/TotalSegmentator).  2. The machine learning model is trained on 104 anatomical structures across the human body: this not only allows fully-automated, highly accurate segmentation on CT scans of appendicular bones for OrthoVis, but also leaves space for further downstream development of OrthoVis for other bones. 3. Availability of pre-trained weights enables users to segment images locally, all within 5 minutes after initial setup.| 16/04/2025 | 