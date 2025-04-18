
### Table of Contents
- [Product Vision](#product-vision)
- [Personas](#personas)
- [Scenarios](#scenarios)
- [User stories](#user-stories)
- [Features](#features)

# Product Vision

For medical researchers and clinicians who need an accurate and efficient way to visualise the movement of a patients knee joint in 3D space. OrthoVis 2.0 Is a desktop application that allows for processing of computationally dense medical images (fluoroscopy and CT scan) to create 3D reconstructions of a patients knee. Unlike the old and difficult to use OrthoVis 1.0, where processing time can be up to 18 hours, OrthoVis 2.0 is intuitive to use and processing time is reduced to a matter of seconds/minutes. OrthoVis 2.0 enables medical researchers in the field of orthopaedics and kinematics to reach their research outcomes far quicker than previous methods, in turn allowing for improved medical outcomes for orthopaedic outcomes.

# Personas

## Persona 1: Jack - Medical researcher

Jack, 40, is a medical researcher at The ANU. He studied biomechanics and human kinetics as part of his academic training. He works at a lecturer in conjuction with his research. He has been working within TORU (Trauma and Orthopaedic Research Unit) for more than 5 years. Jack’s expertise is in medical research and practice, and has limited understanding on the inner-working of software products. He uses OrthoVis to assess the motion of knee joints in clients who are either pre or post knee-replacement surgery. OrthoVis helps Jack reinforce his understanding of human kinematics, inform clinical decisions and and aids with his research in the field.

## Persona 2: Emma - PhD student

Emma, 25, is a PhD student in rehabilitation psychology. Her research involves monitoring patients’ post-surgical recovery process, assessing not only their ability to perform daily tasks - such as walking, standing, dressing up - but also reintegration into social activities and enhancing mental wellbeing after surgery. She was born and raised in regional Australia, and is a caring person deeply attentive to her friends’ emotional needs. Emma’s strong belief in the vital role of mental wellbeing in leading a full life motivated her to pursue a Bachelor’s degree in psychology. 

As part of her PhD research, Emma was given access to OrthoVis to understand the biomechanics of movement during trauma recovery. Emma has little programming experience, so she feels overwhelmed with the steep learning curve with OrthoVis’ features. She wishes to have a more intuitive, self-explanatory UI with detailed instructions on generating visualizations of movement cycles. 

## Persona 3: Michael - Engineer

Michael, 35, is an engineer at CSIRO, dedicated to leveraging technological innovation in the medical field. His research focuses on clinical and functional knee tests, utilizing medical imaging to diagnose diseases, and developing predictive models for knee osteoarthritis. His work aims to create an "early warning system" that can identify early signs of osteoarthritis, improving patient outcomes through early detection.

With a strong academic background - including a Bachelor’s and PhD degree in Electrical Engineering, and multiple graduate certifications in health research and human movement - Michael integrates interdisciplinary knowledge into his work. He actively explores the potential of AI-driven models through OrthoVis, aiming to enhance diagnostic accuracy and provide personalized assessments for patients at risk of osteoarthritis. 

## Persona 4: Jenny - Orthopaedic surgeon

Jenny, 55, is an experienced orthopaedist working in a large metropolitan teaching hospital in Sydney, Australia. She practises as an orthopaedic surgeon and supervises PhD students in the field of orthopaedics. Jenny graduated medical school in Sydney during her 20’s and has been specialising in orthopaedic practice for nearly 30 years. Jenny is looking for an application to both aid her work, and her students’ research into orthopaedic surgical solutions and post-operative recovery. She is particularly interested in alignment of the tibia and fibula following orthopaedic intervention in the knee. While Jenny is aware that some applications may be a useful addition to her workflow (like OrthoVis), analysis is currently too slow and inefficient for clinical requirements. 

# Scenarios

## Scenario 1: Jack - Medical researcher

Jack has been contacted by a top medical equipment company to consult on issues in knee alignment for patients that have undergone knee replacement procedures. As a medical researcher with a strong interesting in human movement and kinematics, Jack has worked with several products throughout his career and is well placed to present his opinions, backed by quantitative results. Jack has worked with OrthoVis for almost 15 years, and has a large dataset to pull from to demonstrate the impacts of different knee implants on patients. 

Jack meets with the company. They are very impressed with the results, and ask Jack to use OrthoVis to perform some modelling with patient data they have acquired from trails with a new and innovative product. While Jack would have loved to continue to help the company further, OrthoVis is simply not efficient enough for Jack to provide the company with the answers they are looking for in a timely manner. Jack thinks that if he had access to a program that was easier to use and more efficient, he could increase his impact on the field of medical research and clinical solutions. In addition to this, if OrthoVis was more intuitive and easier to use, Jack would be more than happy to teach other researchers and industry professionals how to use it for the betterment of patient outcomes.

## Scenario 2: Emma - PhD Student

Emma has been asked by her supervisor to collaborate with another student on a project which tracks the recovery of a knee replacement patient who has experienced significant troubles with osteoarthritis. The patient’s condition was so severe that they had developed a significant bow leg, stemming from the troublesome knee. 

Emma knows that a knee replacement on a patient with severe osteoarthritis like this will likely have large structural effects on the patient’s knee (including ligaments and muscles), and thus will impact their daily activities and social life. Emma worries that these adverse effects will impact on the patients mental wellbeing. Emma begins learning to use OrthoVis to monitor alignment of the knee joint, and the surrounding bones, as the patient undertakes their recovery. Emma struggles with the learning curve associated with OrthoVis, and becomes frustrated with the UI and inefficiencies of the image processing - with some operations taking hours to complete. 

## Scenario 3: Michael - Engineer

Michael is working to develop a predictive model for identifying patients at risk of knee osteoarthritis. To support training his machine-learning model, he finds great value in videos of movement cycles and relative bone movements generated by OrthoVis. He needs to go to his office everyday to run the software on a Windows computer, since OrthoVis is currently not supported by the MacOS environment that his personal laptop operates in. On top of this, his research progress is not optimal since OrthoVis takes far too long (>18 hours on average) to generate a full video of movement cycle.  To fix this problem, Michael wants to speed up the image processing algorithm of OrthoVis by leveraging latest machine learning advances for image segmentation. 

As someone from an engineering background, Michael cares deeply about a streamlined user experience. Currently, the running of OrthoVis is buggy and is non-responsive when loading and generating large amounts of image data. Michael thinks there is much space to optimize the frontend and backend for more transparent error communication between the software and user. 

## Scenario 4: Jenny - Orthopaedic surgeon

Jenny, an experienced orthopaedic surgeon and supervisor, has just performed a knee realignment operation on a patient. As part of post-operative care, she schedules monthly check-ups to monitor the patient’s recovery and joint function by taking CT and X-ray scans. 

During each check-up, she imports the patient’s CT and X-ray into OrthoVis, which generates a 3D visualization of the knee’s movement. This allows her to better observe the knee motion and the patient to understand his knee condition more easily. Each patient is assigned a unique patient number, enabling her to track recovery trends, compare different patients, and detect any signs of complications early.

However, Jenny quickly encountered a major challenge: OrthoVis takes too long to process the data. Every time she imports a new dataset, she has to wait about 12-18 hours before she can see the results. This delay prevents her from providing real-time feedback to the patient, making it difficult to adjust rehabilitation plans on the spot or give immediate treatment recommendations. She often has to review the results later and follow up with the patient separately, disrupting the efficiency of her workflow. While OrthoVis holds great potential, she needs a faster, more responsive system to fully integrate it into her clinical decision-making process.

# User stories

## Jack - Medical researcher

- As a medical researcher, I want to store every patient’s data securely so that their privacy is ensured.
- As a medical researcher, I want a clean and intuitive GUI so that I can efficiently teach my colleagues how to operate the software effectively.

## Emma - PhD student

- As a psychologist, I want to know the specific data type of files I can import so that OrthoVis does not stop responding when the incorrect selection is made.
- As a psychologist, I want to obtain a clear image of the CT scan so that I can make a better assessment on the patient’s knee.
- As a psychologist, I want a detailed summary of what the software does so that I can understand how it works.
- As a psychologist, I want to create different groups of patients so that I can better understand the recovery of each group.

## Michael - Engineer

- As an engineer, I want the software to return an error message when it is lagging so that communication about its status is transparent.

## Jenny - Orthopaedic Surgeon

- As a surgeon, I want the software to process the data more quickly so that I can provide feedback or diagnosis for patients in time.
- As a surgeon, I want to have a reliable estimate for how long a full video of movement cycle can be generated so that I can use my time more effectively.
- As a surgeon, I want the software to produce highly precise joint motion visualisation so that I can rely on it to make informed clinical decisions.
- As a surgeon, I want the software to have an intuitive UI so that I can easily use it without spending too much time learning.
- As a surgeon, I want the software to have a feedback portal so that I can report issues and give feedback to improve the software based on my user experience.
- Help Option
- As a surgeon, I want the software to adhere to data security regulations so that my patients’ data is protected.
- As a surgeon, I want to be able to save the output video for later use.

# Features

Punit

- Delete User
- History of Users
- New User
- Help section
- Hover over buttons to know what they do (input they take)
- Login
- Documentation for the software (CONSTANT REFINEMENT!!!)

Murph

- Segmention button (allows for automated segmentation of medical images, extracting Knee joint bones from CT and Fluroscopy scans.)
- Progress window (estimated the programs processing time and show the different stages, expanded on startup and collapsible)
- Assess Motion button (feature that allows for 3D motion simulation)
- Upload button (feature that allows for easy upload of CT and Fluroscopy data)

Hanna

- Submit feedback button ( portal to allow users to report issues and suggest improvement)
- Download button ( allow users to save output video to local device)
- Hover over button to get the input file type A feature to validate imported file type and generate message about incompatible

Zhiyuan

- User guide Button
- Creating different group of patients..
- Autosave so avoid unexpected loss of progress

Aung

- 3D to 2D projection
- Data visualization of the 3D motion simulation

Ruohua

- A monitoring system ensuring transparency about software status
- Auto save drafts
- Customize keyboard shortcut support

Avery 

- Real-time message and status bar that shows backend status (”Processing <task>”, or detailed error message with potential fix)