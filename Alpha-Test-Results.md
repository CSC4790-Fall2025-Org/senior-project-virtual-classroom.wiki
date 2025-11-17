## Alpha Test Results
### Tester 1: Jhonny C.
**About Tester:** Jhonny is a student at Villanova studying Education with a concentration in Biology, and he is an aspiring high school teacher

**Testing Date:** 11/9/25

**Time Tested:** 1 hour

**Tester Feedback:** Jhonny thought the AI student responses were fairly realistic based on the different grade levels you are able to choose from. He thought the user interface was clean and easy to use and navigate. Jhonny liked how there was a visual pulse around the avatar once it was connected; however, he believed it might be better if the visual pulse only activated when the AI student was actually speaking or interacting with the user. Jhonny also believes it would be really nice if we were able to successfully implement multiple students.

**Addressing the Feedback:** We will look into only having the visual pulse activate when the AI student is responding. We will also continue working on connecting multiple AI students at the same time.

---

Tester 2: Alfonso S.

About Tester: Alfonso is a middle school math teacher and bilingual in English and Spanish. He has years of classroom experience and teaches grades 6–8.
Testing Date: 11/10/25
Time Tested: 2 hours
Tester Feedback:
Alfonso found that the AI student responses were grade-appropriate and conversational, especially for Middle school and High school levels. He noted that while the AI performed well in English, it occasionally struggled to interpret questions with Spanish-influenced phrasing, which sometimes led to minor inconsistencies in math problem explanations. Alfonso also suggested that a language preference setting could help simulate bilingual classroom interactions more accurately.
Addressing the Feedback:
We will refine the AI instructions to account for bilingual or culturally influenced responses and consider adding a language preference option for the AI student.

Tester 3: Alex Edmonds

About Tester: Alex is a student in Computer Engineering with experience working with AI and real-time systems.
Testing Date: 11/12/25
Time Tested: 1 hour
Tester Feedback:
Alex tested the technical performance of the application, focusing on the Realtime API connection, recording, transcription, and report generation. He observed that the system was generally responsive but occasionally experienced ephemeral key failures, preventing sessions from starting and producing console errors. He suggested implementing retry logic for ephemeral key requests and improving error messaging when session connections fail.
Addressing the Feedback:
We will add automatic retry for ephemeral key requests and enhance error handling to provide clearer feedback when the session connection fails.

Tester 4: Maria S.

About Tester: Maria is a parent with no teaching or AI experience. She tested the application from the perspective of a non-technical user.
Testing Date: 11/13/25
Time Tested: 45 minutes
Tester Feedback:
Maria appreciated the clean design and found the avatar and session indicators visually helpful. However, she was unsure when the AI was listening or processing and found the pause/resume buttons slightly confusing. She also had minor difficulty navigating the transcript and report panels. Maria suggested adding hover tooltips or short guide pop-ups to explain controls and workflows, as well as a confirmation prompt before saving lessons.
Addressing the Feedback:
We will implement tooltips for recording controls, clearer session state indicators, and a save confirmation dialog to improve usability for non-technical users.