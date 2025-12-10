# 1. Final Artifacts
## 1.1 Final Abstract
Our project, The Virtual Classroom, aims to provide teachers in training with an easy, accessible, and interactive way to practice giving a lesson. Many young and inexperienced teachers are seeking ways to improve their teaching abilities, outside of the opportunities they may receive in their schooling or other teaching pathways. This project simulates a classroom environment using voice recognition and artificial intelligence. The teacher is able to practice their lesson while receiving real time interactions from an AI-powered "student." This student responds to teachers’ prompts and asks and answers questions. The student's behavior and speech adjust based on the user-selected grade level and language, offering flexible and diverse practice scenarios. After the mock lesson is complete, a transcript is created and the teacher is provided with an AI-generated report analyzing their teaching performance and giving them areas to improve upon.

## 1.2 Final Poster
[Poster](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/3bae60ffc92abdeebcf6455bb315481c947a9ec5/poster/TheVirtualClassroom_Poster.jpg)

## 1.3 Lightning Talk
[Lightning Talk](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/3bae60ffc92abdeebcf6455bb315481c947a9ec5/lightning-talk/TheVirtualClassroom_LightningTalk.pptx)

## 1.4 Project Management
[Project Management](https://github.com/orgs/CSC4790-Fall2025-Org/projects/17)

## 1.5 Final Demo Video
[Demo Video]...

# 2. Requirements
## 2.1 Key User Stories
| User Story | Status |
|------------------|------------------|
| As a teacher, I want to have real-time feedback/questions from students during the lesson so that it mimics an actual classroom environment. | Met *Shallow Trench   |
| As a teacher, I want to receive a graded report at the end of a lesson so that I know what to improve on. | Modified: Feedback report is generated, but it is not "graded." |
| As a teacher, I want my audio lessons, notes/presentations, and personal information to be encrypted so that my work/info is not made available to the public. | Removed |
| As a teacher, I want to be able to change the age/grade of the students on the website so that I can tailor my lessons to the correct audience. | Met  |
| As a teacher, I want to upload lesson plans and other supporting materials before class so that the AI can integrate them into the session. | Deferred: Decided not to focus on this in our scope for this semester. |
| As a stakeholder, I want to optimize the storage of lesson recordings so that cost and efficiency remain manageable. | Removed |
| As a teacher, I want to record my lessons and have them stored on the app so I can see the improvements I am making over time. | Met |

## 2.2 Requirements Analysis Artifact
[Wireframe](https://www.figma.com/proto/yxi88rdHrcXVbGuYMvlosV/The-Virtual-Classroom?node-id=15-78&t=tGTxs6meuI7i5cah-1)

# 3. Scope Adjustments
At the beginning of the semester, we were extremely ambitious in our goals for this project, but, as we soon learned, there was just not enough time to get everything done. There were two major decisions we made in terms of cutting back our scope. First, we decided to give up on our initial idea to allow the user to upload lesson plans and other supporting materials before beginning the lesson with the AI student. This would have been an interesting and helpful feature to include, but we decided that it would be more valuable for us to spend our time ensuring that the interaction with the AI student was fully functional. The real-time interaction with an AI student was set out as the main capability of our application, so we felt it was a better source of our efforts. The second decision we made was to give up on creating multiple AI students. We attempted this up until the end of release 3, but we were not satisfied with any of our results. Before our final presentation, we determined that it would be more beneficial to center our focus on perfecting a singular AI student, rather than wasting time on creating multiple AI students. 

# 4. Risks
[Risks](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/wiki/Risk-Mitigation)

# 5. Design
## 5.1 Design Narrative
For our final design diagram, we updated our initial marketecture to reflect the updates we've made to our project throughout the semester. Our diagram displays how the Virtual Classroom web application integrates its core pages, features, and components to deliver an immersive classroom experience. The application begins with the user navigating between the Home, Login, Classroom, and Profile pages in our React frontend, which also sends session requests, audio data, and user inputs to our backend hosted through Firebase. The backend manages user authentication, stores recorded lessons, generated transcripts and feedback reports, and user information in Firestore. It also assists in the connection to the ChatGPT OpenAI Realtime API. During a lesson, the backend generates the required routing logic, allowing the model to receive the user's audio, generate the AI-student's responses, and return them to the frontend for real-time interaction. When the lesson is over, the backend saves the transcript and feedback report to the database so users can review their performance. 

## 5.2 Design Diagram
[Diagram](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/wiki/Diagram)

# 6. Implementation
## 6.1 Development Environment
[Tech Stack](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/wiki/Tech-Stack)

## 6.2 Implementation Challenges
Early in the project, one of the biggest technical obstacles we faced was getting the OpenAI Realtime API to function reliably within our application. Even once we had got it working as we added additional APIs to do transcription and report generation. Another issue we had was with our AI Early versions of the AI student felt very robotic and often did not even act as a student. The tone, pacing, and phrasing didn’t resemble real classroom interactions, which reduced the usefulness of the simulation. This is why we added detailed AI prompting and allowed the user to change the grade level for a more realistic student interaction.

...
## 6.3 Code Samples
Code used to prompt the AI based on the selected grade level

```
  // AI student instructions
  function getStudentInstructions(grade: string, language: string) {
    const langPrefix = language !== "English" ? `Respond in ${language}. ` : "";

    switch (grade) {
      case "Elementary":
        return `${langPrefix}You are an enthusiastic elementary student. Keep answers short and curious.`;
      case "Middle":
        return `${langPrefix}You are a middle school student, curious and learning.`;
      case "High":
        return `${langPrefix}You are a respectful high school student who thinks critically.`;
      case "College":
        return `${langPrefix}You are a college student who speaks thoughtfully.`;
      default:
        return `${langPrefix}You are a curious, attentive student. Respond briefly and politely.`;
    }
  }

```

pull request that merged in the initial API connection the OpenAI realtime API
[pull request](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/pull/37)


## 6.4 User Interface
Home Page
<img width="5000" height="1800" alt="image" src="https://github.com/user-attachments/assets/6b3bccc6-2f60-43cd-b392-b8bd2e25c49a" />

Login Page
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/01b5360f-28c0-4b7d-8559-f46ecd89b5b9" />

Profile Page
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/414656a5-e62f-4b79-846b-2a42819a7385" />

Classroom page
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/1bb3484f-3b8b-4f00-a960-b3a0f2b1ac14" />


# 7. Testing
## 7.1 Test Scenarios
[Test Scenarios](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/wiki/Test-Log)

## 7.2 Alpha Test Results
[Alpha Tests](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/wiki/Alpha-Test-Results)

## 7.3 Known Issues
[Classroom Page Access Bug](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/issues/79)
[Recordings Disappearing Bug](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/issues/77)
[Profile Picture Max Size Bug](https://github.com/CSC4790-Fall2025-Org/senior-project-virtual-classroom/issues/76)

# 8. Future Plans
Like we mentioned in our scope adjustments section of the report, we began this project with a lot of ambitious goals. We believe it would be cool to see all of our initial creativity and ideas to be fully developed in our application. For this reason, we plan to continue on this in our spare time as a hobby project. Some of our future plans for the project would be to add multiple AI students and to allow teachers to upload class materials that the AI can interact with, such as slideshows or worksheets. It would also be interesting to add a grade along with the teacher's feedback report. For example, if a teacher presented their lesson well would receive their detailed feedback as well as an A grade. This would make analyzing progress over time much easier.

# 9. Project Retrospective
## 9.1 Reflection
- What went well: As a whole, we believe this project was very successful. In the beginning, we had a lot of ideas and didn't know how far we would get, but we are ultimately satisfied with the working software we were able to produce this semester. We worked well as a team and had good communication whether over text messaging or in person. The work was split well, and everyone got quality work done on time. 
- What could be improved for a future project: Although we got our work done by deadlines, there were times where we could have spaced out our work better. On some occasions, we left too much work to be done closer to the end of deadlines, leaving us rushing to complete tasks more than we would have needed to if we had simply frontloaded our tasks.
- What "lessons learned" will you carry forward with you from this experience: We learned how to work as a team and how to plan and get work done with strict deadlines. Additionally, we learned how to communicate well and divide our work so we could all contribute evenly. Another important lesson that we learned is to try and not push back our work until the end of a deadline, but rather work in increments every day.

## 9.2 Curriculum
- Most useful topics: The software engineering course was definitely the most useful for this project. Learning about proper practices for the software engineering cycle allowed us to create working software in such a short amount of time. We had a good understanding of doing sprints, using the kanban board properly and using an incremental approach to build our app. Other courses helped us to develop both our front and back end. Not only did these courses teach us about some technologies or languages that we may have used in our project, but it taught us how to go about finding and learning new technologies which was a major part of creating this brand new project.
- additional topics for inclusion in the course: From our experience, some of the most frustrating work we did was connecting to the different APIs we used. I felt that before this none of us had a great grasp on how this process works, and learning a more formal way of how to do this may have been helpful. A lot of other project used APIs as well so this may be a good topic to go over towards the beginning of the course.

## 9.3 Advice
- I think a lot of people will give the advice to manage your time wisely and to communicate effectively with your teammates, which are both good points, but our main piece of advice is to take advantage of the creative freedom you are given in this course. Our project was so much more enjoyable because the topic of our project was something we found interesting, something that was meaningful. Because of this, we were a lot more committed and dedicated to putting the work in and producing a successful project.