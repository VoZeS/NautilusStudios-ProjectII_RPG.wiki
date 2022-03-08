# Index
* [QA Plan](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan)
   * [Workflows](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#workflows)
      * [Pre-Production](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#pre-production)
      * [Production](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#production)
   * [Milestone Delivery Protocol (MDP)](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#milestone-delivery-protocol-mdp)
   * [Bugs Report](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#bugs-report)
      * [Step 1: QA Testing](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#step-1-qa-testing)
      * [Step 2: Bug Report](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#step-2-bug-report)
         * [Github Issues](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#github-issues) 
         * [Bug Report Template](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#bug-report-template)
         * [Labels](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#labels)
      * [Step 3: Bug Fixing](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#step-3-bug-fixing)
   * [Process for Quality Testing](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#process-for-quality-testing)
      * [Internal QA](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#internal-qa)
      * [External QA](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#external-qa)
         * [QA Test](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/QA-Plan#qa-test)

[<< Return Home](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki)

# Workflows
## Pre-Production
During this stage, we distribute all tasks (Design, Audio, Art, QA, UI, Management...) needed to prepare our videogame, which includes the Game Design Document (GDD), the Tech Design Document (TDD), the Art Bible, the Audio Bible... Once these are distribute, each member (or mini-team) from each task begin to work. Although we work with free schedule, we decided to have weekly meetings leaded by the Team Lead to revise all work done and to do, so no one stays back. When previous tasks are completed, we focuse on prepare a Pitch presentation for investors.

**Workflow**
* Weekly Meetings

## Production: Vertical Slice, Alpha & Beta
Once we overcome the Pre-Production phase, we enter to Production. In this stage we start coding, so weekly meetings to discuss what is done and what is needed to be done is not enought, so QA is required. Our QA Team will get together after the weekly meeting to test all new additions in the game in order to find new bugs, crashes or glitches inside the game. 

**Workflow**
* Weekly Meetings
* Weekly QA Testing:
  * Bug, Crash & Glitch Reports 

# Milestone Delivery Protocol (MDP)
During _Pre-Production_, there is plenty of time to work on all documents and tasks, so our MDP is less strict. Of course, we have a due date, and all work have to be done for that date, but each members is free to follow their own schedules. Even so, weekly meetings are done to control all members work.

During _Production_, it changes. Tasks are more and more demanding, so our team follows a weekly sprint calendar, managed with [HacknPlan](https://hacknplan.com/). Our "weeks" start and finish on Friday, when our meetings are carried out. We meet every Friday at 11.00h, so by Thursday night all sprints should be done, so that at the meeting we could discuss about them. After all members talked about their apportations that week and once the meeting is finished, QA members should begin their testing. Once they finish, they will inform the other members of the team about the bugs, crashes and glitches they found, so it can be fixed. For that, our team will have all weekend to fix all problems of our game, if there is anyone. If not, or if is a minor bug that can be fixed quickly, the weekend will be used for working on the next sprints, so tasks could be delivered succesfully in time.

# Bugs Report
## Step 1: QA Testing
All errors that might be in our game should be detected in QA Testing sessions. This sessions will take place all Friday after the Team Meating in order to test all new mechanics and code incorporations. So, if a bug is found, is needed to be reported.

## Step 2: Bug Report
### Github Issues
Our QA Team will report any bug, crash or glitch using [Github Issues](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/issues).
This github section allows us to report bugs easily. For that, though, we might use a Bug Report Template in order to avoid chaotic explanation and to be clearer.

### Bug Report Template
**Title:** Short and clear description of the bug. Few words as possible.

**Step By Step:** Reproduce _step by step_, as descriptive as possible, the actions that take to the bug.

**Expected Behaviour:** State what is _supposed_ to happen in the game.

**Real Behaviour:** State what _really_ happens in the game.

**Frequency:** State how often does the bug occur.
  * Always
  * High
  * Medium
  * Low

**Priority:**
  * Urgent
  * High
  * Medium
  * Low

**Version:** Version of the game the bug occurs.

![Bug Report Template](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/bug_reports_template.png)
### Labels
Labels are simple tags to be putted on every bug report to easily recognise which type of it is.

**Types:**

![Bug Report Labels](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/bug_reports_labels.png)

## Step 3: Bug Fixing
If the bug encountered is small and it can be fixed easily, it should be done quickly and start working on the remaining features of the game once fixed. Otherwise, if the bug is big, programmers will have three days to work on that (Friday-Saturday-Sunday). It should not take more than that to fix the bug. However, if that situation occurs, only the specialist in that land should focus on the bug. The other members will continue working on the project.

![QA Workflow](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/qa_workflow.png)
# Process for Quality Testing
## Internal QA
Our QA Team have weekly meetings for playtesting. Every Friday, after the Team Meeting, will begin the play test, in order to check all new mechanics implemented during all week and find posible bugs. This QA Team is formed by 3 members: the QA Manager and two QA Testers, all three members of [Nautilus Studios](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki). Although QA Testing Sessions will have varaible duration (depending on the implementations added during the week) it should take around 30 minutes to take the test.

## External QA
Due to the fact that we are a small team, external QA Sessions will be exclusive for special occasions, such as the deliver of the Alpha, the Beta and the final game versions to ensure the player is playing the way he should do and find new bugs. For these, our team will turn to friends which have some videogame expirience (or not) to play the game.

### QA Test
All external QA Tests will be supervised by a QA Internal Member, and will follow the following structure:
1. **Presentation** (2 min)

2. **Pre game questions** _(5 min)_

* Which is their favourite genre?
* Do they like or play RPG videogames?

3. **Core playtest** _(20 min)_

* Thinking aloud method will be the one used (the tester speaks what they think while playing the game).
* The tester is observed by the test holder.
* The test holder will have minimum (or none, is possible) interaction with the tester.
* Test holder takes notes.

4. **Post game questionnaire** _(10min)_

* What the tester thinks about the game?
* What they would improve about the game?
* What they would keep?

5. **Thanks and send off** _(2min)_