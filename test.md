<p align="center"><img src="images/Sprints/Sprint2/sprint-retrospectives.png"></p> 


---


## 🗓 **Date, Time, and Platform**  
**15-Novermber-2024** | **10:30 PM** - **11:15 PM** | **Google Meet**  


---


## 📝 **Meeting Chair & Note Taker**  
`Akila Nipo (AN)`  


---


## 🔄Attendees  
`Sadia Hossain(SH)` `Umma Sumaiya Jahan(UJ)` `Tajrimin Mitu(TM)` `Trisha Sarkar(TS)`  `Rubayed All Islam(RAI)` 


---


## 📝 [Sprint 2 Evaluation Questions](https://github.com/Akila-Nipo/scrms-backend/wiki/test#-evaluation-and-analysis)
- **[What went well?](https://github.com/Akila-Nipo/scrms-backend/wiki/test#-evaluation-and-analysis)**
- **[What went wrong?](#evaluation-analysis)**
- **[How can we improve?](#evaluation-analysis)**
- **[What have we learnt?](#project-tools)**
- **[Project Tools](#project-tools)**
- **[Development Practices](#development-practices)**

---

## 📊 [Evaluation and Analysis](#evaluation-analysis)

| **WHAT WENT WELL**                                           | **WHAT WENT WRONG**                                                                                           | **HOW TO IMPROVE**                                                                                           |
|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| **Upload Files:** <br><ul><li>Successfully stored Information.</li><li>Successfully created tables in database for users and others (etc, syllabus).</li><li>Grant the valid xml and csv format files: Csv for user files and xml for syllabus info.</li></ul>|<ul><li>Problems faced during unit testing.</li><li>Some test cases are failed.</li></ul>|<ul><li>Will recheck and correct the issue for unit testing.</li><li>Will generate separate test cases for unit testing .</li></ul></br>|
| **Assign Course Teacher:** <br>Assigned Course Teacher by clicking on update button for each course in an Exam Year. Also assigned course teacher by uploading a CSV file.</br> | Problem faced while updating Exam Committee Members for each exam year.                                       | May be mapping problem. Further improvements may solve the issue.                                           |
| **Generate Routine:** <ul><li>Dynamic slot creation with lunch breaks.</li><li>Successful retrieval,mapping & manipulation of data from database i.e  assigned courses, preferred days/times of teachers, room categories and room requirements.</li><li>Lunch break conflict avoidance ensured slots were allocated without overlap.</li><li>Slots were reserved based on course type (lab sessions received double slots).</li><li>Room-specific course distribution and course distribution according to weekly counts were efficient.</li></ul> | <ul><li>Routine start delayed by one slot; scheduling began one slot later than user-defined time.</li><li>Underutilization of slots and rooms to avoid conflicts left some slots and rooms unused.</li><li>Failed JSON parsing for complex test cases with arrays of objects.</li></ul> | <ul><li>Start routine exactly at user-specified time by adjusting logic.</li><li>Refine slot and room utilization approach for better efficiency while avoiding conflicts.</li><li>Enhance JSON parsing to handle arrays of objects, ensuring all test cases load correctly.</li><li>Implement real-time conflict checks to detect and resolve scheduling conflicts.</li></ul> |
| **View Class Routine:** <br>Viewing Class Routine on clicking the search button worked smoothly.</br> | Issue encountered while fetching Class Routine data from the Database.                                        | Further recheck and improvements may solve the problem.                                                      |
| **View Personalized Dashboard:** <br>Dashboard created for all users (Teacher, Student, Staff, SuperUser). </br>|Doesn't automatically logout after some inactive days (i.e 10 days)                 | Further checks and improvements may resolve the problem.                                                       |
| **View Class Representative Information:** <br>Viewed CR’s details, such as name and contact info (email, phone number) by clicking on the CR’s Dashboard. </br>| Issues with fetching or updating Class Representative data from the Database.                                 | Further rechecks and improvements resolved the issue.                                                        |

---

## [What have we learnt ?](#what-have-we-learnt)

### [Project Tools](#project-tools)

| **Tool**                                           | **Details**                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  **Trello**                                        | <br> ✅  Managed tasks, prioritized work, and tracked progress **visually**.<br><br>✅  Improved team organization, offering a **shared view** of task statuses and deadlines. <br><br>                                                                                                               |
|  **Discord**                                       | <br> ✅  Enabled **real-time communication**, making it easy to discuss and resolve issues instantly.<br><br>✅  Facilitated **quick updates** and announcements, keeping the team in sync.<br><br>                                                                                                    |
|  **Toggl**                                         | <br>✅  Used for **time-tracking** to log work hours and manage productivity.<br><br>✅  Allowed for monitoring **time spent** on tasks, promoting efficient **time management**. <br><br>                                                                                                            |
|  **GitHub**                                        | <br> ✅  Served as the primary platform for **version control**, **code collaboration**, and **code review**.<br><br>✅  Centralized all coding activities, ensuring every team member had access to the **latest code**. <br><br>                                                                    |
|  **Git Bash**                                      | <br> ✅  Supported smooth **command-line operations**, streamlining code management tasks.<br><br>✅  Simplified **branching**, **merging**, and other **Git processes**. <br><br>                                                                                                                  |
|  **Jira**                                          | <br> ✅  Used **_Jira_** for **issue tracking**.<br><br>                                                   |

---

### [Development Practices](#development-practices)

| **Practice**                                      | **Details**                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  **Test-Driven Development (TDD)**               | <br> ✅ Followed **TDD** practices by writing tests before implementing functionality.<br><br>✅ Improved code quality and ensured modular design, reducing bugs and enhancing maintainability.<br><br>                                                                             |
|  **Continuous Integration (CI) with GitHub Actions** | <br> ✅ Implemented **GitHub Actions** for CI/CD workflows, automating tests and builds on each code push.<br><br>                                                                                                                                        |
|  **Documentation Generation**                    | <br> ✅ Used **JSDoc** for automated documentation, making the codebase more accessible. <br><br>                                                                                                                                                                          |
|  **Followed Coding Standards**                   | <br> ✅ The team followed coding standards strictly, ensuring consistent formatting, naming conventions, and code structure across the entire codebase.<br><br>✅ **Improved Readability and Maintainability**: Standards improved readability, easing onboarding and code maintenance. |<br><br>
|  **Collaborative Coding**                        | <br> ✅ Used **GitHub** for version control, branching, and team-based code review.<br><br>✅ Used **Git Bash** for seamless CLI interactions with GitHub, streamlining code pushes, merges, and pulls.    <br><br>                                                                                             |

---

### Conclusion

Sprint 2 has been successfully completed with significant progress in both **development practices** and **tool integrations**. We followed **Test-Driven Development (TDD)**, ensuring high **code quality** and maintainability. The implementation of **Continuous Integration (CI)** with **GitHub Actions** automated the testing and build process, improving efficiency. We also adhered to **coding standards** strictly, maintaining **consistent code formatting**, **naming conventions**, and **modular design**.

In terms of **project tools**, we used **Trello** for **task management**, **Discord** for **real-time communication**, and **Toggl** for **time-tracking**. **GitHub** facilitated version control and collaboration, while **Jira** was employed for **issue tracking**, helping us to stay on top of tasks and progress.

Overall, Sprint 2 was productive, with smooth collaboration and process improvement, setting a solid foundation for the next sprint cycle.