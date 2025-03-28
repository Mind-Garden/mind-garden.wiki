<details>
<summary><h3>January 14, 2025 (12:45pm → 2:00pm)</h3></summary>

**Project Ideas:**
- Discussed various feasible project ideas, leaning towards a **habit tracker**.

**Tech Stack:**
- Gained an understanding of:
  - What tech stack to use
  - Each member's familiarity with different technologies.

**Task Assignments:**
  - Set up the GitHub repository.
  - Brainstorming initial core features
</details>
<details>
<summary><h3>January 20, 2025 (5:00pm → 6:00pm)</h3></summary>

- Making sure we can setup a local llm with llama and ensure it can run on everyones pc
- Decoupled stack or coupled? Deciding to go with coupled
- Decided AI would be used to breakdown tasks when doing speech to text, maybe for analyzing and giving advice based on habits?
- Discussing more features such as interactive graphs, changing colors of trackers based on if they stick to their habits
- Badges, gamification, streaks
- If we get AI working, we can do like summaries like week at a glance
- Discussing database schema for user accounts and journal entries.
- To do tasks assinged:
  - Colm will make a rough draft, jimin will take a look before next meeting
  - Block diagram -> jimin
  - User stories -> manisha and caroline
  - Accounts user stores -> aiden
  - Hassan look into authentication with supabase
</details>
<details>
<summary><h3>January 23, 2025 (3:30pm → 4:30pm)</h3></summary>

- Jimin and hassan emailed the prof for info on load test for the AI
    - They were able to get over 200 reqs per minute with 40 sec response
    - The model will work for summarizing tasks AND advice AND the todo lists
- Proposal presentation on tuesday
    - Powerpoint draft done by saturday
    - Go over talking points on sunday
    - Introduce project + go over features in the presentations + architecture  + technologies
- Set 6 features as of now (go into details about ones we are sure about):
    - Data intake (daily habit tracker)
    - Journalling
        - Adding questions for a more guided journalling
    - Visualization of data / data analytics
    - Accounts
    - Voice made daily tasks
    - Badges/streaks/levelling system
    - Dynamic UI based on user input
- Went over database draft schema
- Create a basic UI design for both presentation and for later use
- Coding standards
    - 2 or 4 spaces for tabs?
    - Can fix the linting rules on initial commit
    - Branch name standard ideas
        - Initials/summary-of-user-story
        - Issue #1: Colm Ukrainec
            - cu/1/brief-description-of-branch-purpose
        - No issue associated:
            - cu/fix/brief-description-of-branch-purpose
</details>
<details>
<summary><h3>January 26, 2025 (2:00pm → 2:50pm)</h3></summary>

- People who wrote user stories add “so that” to each one and acceptance criteria https://rubygarage.org/blog/clear-acceptance-criteria-and-why-its-important
- Presentation flow:
    - Intro - Colm
        - Our vision, introduce the app concept
    - Features:
        - Daily data intake feature - Colm
        - Journaling - Caroline
        - Voice Made Daily Tasks - Hassan
        - Account Creation - Caroline
        - Data Visualization - Manisha
            - UI Drafts - Manisha
        - Achievements/Badges for user progress - Aiden
    - Technology - Hassan
    - Architecture - Ji Min
- Colm (and whoever else if they have time) will attempt to add some more design to the slide
- Manisha will update the UI drafts to match the colour of the working logo
- Everyone will take some time to draft what they will talk about for their presentation parts and record how long they are able to talk for
</details>
<details>
<summary><h3>February 1, 2025 (3:00pm → 3:45pm)</h3></summary>

- go over sprint 2 rubric
    - ci/cd pipeline must be set up
    - 3 features to finish
    - regression tests - 10/core feature
        - use jest framework for testing
- database initialization
- finish accounts before allocating the rest of the tasks
    - couple people on accounts feature
    - rest set up ci/cd, graphs, github actions, etc.
- assign tasks
    - diagram for all core features
        - daily data intake → colm
        - accounts → aiden
        - journalling → caroline
        - daily voice task → hassan
        - visualization → jimin
        - achievements/badges → manisha
    - create tables in supabase → colm
        - all tables related to first 3 core features
        - see how to setup RLS on these tables too
    - finish up log in/sign up feature → hassan
    - documentation to run app → hassan
    - github actions / rule settings → colm
        - before hassan gets to accounts
    - ci pipeline → aiden
        - documentation for it on notion
    - skeleton for login/accounts page and home page → manisha
    - skeleton for rest of the features → caroline
    - make local llm → jimin
        - ask prof to host it on aviary
- next meeting on saturday maybe?
- hassan and jimin will meet on tues
</details>
<details>
<summary><h3>February 8, 2025 (1:00pm → 2:10pm)</h3></summary>

1. **Supabase Integration (Presented by Hassan)**
    - Explanation of Supabase integration.
    - Overview of how the UI interacts with Supabase functions.
    - Discussion on how the backend interacts with Supabase PostgreSQL.
2. **CI Integration with GitHub Actions** (Presented by Aiden)
    - Explanation of CI integration with GitHub Actions.
    - Detailed breakdown of each part of the CI and its respective functions.
    - Understanding automated builds and testing mechanisms.
    - Guidelines on where to place tests and how to link them to CI for auto-running on push/PR.
3. **Sequence Diagrams Progression**
    - All have been completed
4. **User Stories Distribution**
    - Assigned user stories to begin coding.
5. **Issue Tracking System** (Feature & Bug Tracking)
    - Introduction of the 0.5 milestone.
    - Discussion on using an issue-tracking system with appropriate tags.
6. **Test Plan Discussion**
    - Establishing a test strategy:
        - Who is responsible for writing specific tests?
        - How should tests be structured?
        - Integration of tests within the CI pipeline.
</details>
<details>
<summary><h3>February 15, 2025 (3:30pm → 4:30pm)</h3></summary>

- check in with everyone’s progress
    - daily data intake
        - progress on current intake form
        - sleep tracker → manisha
        - reminders → manisha
        - once sleep tracker and intake form is finished goals can be rediscussed
    - journal progress
        - journal entry prompt user story → caroline
            - prompts will get pulled from a pool of questions everyday
- make sure to add proper tags on each of the issues
    - features and bugs need labels
    - include tags for prs
- testing
- coding standards
    - linting isn’t working right now
- auto building, testing, coding review for sprint 2
- docker is for sprint 3
- aim to finish sprint 2 by monday feb 24
</details>
<details>
<summary><h3>February 22, 2025 (4:00pm → 4:40pm)</h3></summary>

Next steps to complete:

- Finish up test plan - caroline
- Start thinking about which things to add to technical presentation
    - AI LLM - jimin, hassan - prompt engineering for making the tasks
    - Memoization and Caching - Colm
    - Maybe how supabase works:
        - with RLS on tables, functions and triggers - caroline
        - authentication - Hassan
    - Forgot password - manisha
    - Jimin will create google slides and start on it
    - Discord webhooks for GitHub - Aiden
    - CI - Aiden
        - test.yml
        - codeql.yml
        - SonarCloud
- Finish up Reminders user story and tests - Aiden
- Moving goals user story to Data Visualization
- functions that still need testing:
    - journal functions: *journal.spec.ts*
        - saveJournalEntry - Ji Min
        - selectJournalEntries - Ji Min
        - updateJournalEntry - Ji Min
        - deleteJournalEntry - Caroline
        - getRandomPrompt - Caroline
    - generic functions:
        - updateData
        - insertSleepEntry
- Add final meeting minutes, and sequence diagrams - Colm

Plan meeting for Saturday for preparing for our technical presentation.
</details>
<details>
<summary><h3>March 1, 2025 (3:00pm → 4:00pm)</h3></summary>

- went through our work on the slides
- everyone should be going back and timing themselves to see how much content they can discuss and for how long to time everything
- format slides for monday
- talking about challenges and lessons learned
- going over sprint 3
    - split db functions - colm
    - add remaining user stories for notifications feature
    - implement remaining features
        - voice made daily tasks
        - data visualization
        - notifications (in place of achievements)
    - add prettier as a pre-commit hook
    - fixing page loading to be more clear
- Delegate 2 people to each feature
    - Data visualization - jimin, manisha, caroline
    - voice made tasks - hassan, colm
    - notifications - aiden, colm
        - reminders about daily data
        - reminders about journal
        - reminders about goals
    - Integration tests - aiden, hassan
    - Setup docker - aiden
</details>
<details>
<summary><h3>March 7, 2025 (3:30pm → 4:04pm)</h3></summary>

- Aiden setup docker stuff for the app → asked prof that we dont need to containerize the database, we can just connect to the cloud
    - Will put up pr for that soon
- Add running the app commands should be be better in readme
- Hassan look into integration testing
- Aiden will try to finish CD by Sunday, and then meet with Colm to discuss next steps with reminders feature
- Ji Min will work with Caroline and Manisha to complete feature
- Manisha will contact Colm to go over data intake logic so that it can be modified
</details>
<details>
<summary><h3>March 15, 2025 (3:00pm → 3:50pm)</h3></summary>

- Jimin is making UI changes to everything
- Need to go over deadlines to get everything done in time for sprint 3 deadline
- Need to look over Aiden’s reminders PR
- Aiden’s reminders PR contains a fix for prettier auto formatting bug
- Aiden will add email credential secrets to docker
- 3 features still need integration tests
    - Data visualization
        - Caroline and Manisha
    - Daily data intake
        - Caroline and Manisha
    - Journal
        - Hassan and Colm if Hassan needs help
- Link branches to issues to close the completed issues
    - Closed reminders issues
    - Closed outdated goals issue
- Colm has cleaned up git PRs without labels
- Colm will make clean up branch:
    - utility functions and files with unused code
    - remove redundant files
    - move magicui components to its own folder
    - move unit tests into their own folder
    - update test command to use test:seq
    - remove unnecessary console.log statements
    - put components into folders
    - update README
        - remove env stuff
        - update test instructions
- Aiden will complete sequence diagram for reminders
- AI LLM needs to work within the container
    - Aiden will look into it
- Manisha will look into reset password email being sent to invalid emails
- Need to look into redirecting logged in users to home page from login page (sprint 4)
- Need to look into making page loading faster (sprint 4)
- Acceptance tests need to be completed:
    - Reminders - Aiden
    - Tasks - Hassan
    - Daily Data Intake - Colm
    - Data Visualization - Manisha
    - Journal - Caroline
    - Account - Ji Min
- Update test plan!
- Colm will add meeting minutes in wiki
</details>
<details>
<summary><h3>March 22, 2025 (2:05pm → 2:45pm)</h3></summary>

- things to do for sprint 4
    - project release doc
        - hassan will make google doc
    - need to mention coding style and standards on github
        - colm will add to wiki
    - similar files need to be organized
        - shadcn folder, our ui components folder
    - load testing
        - on tuesday we will figure it out
        - using jmeter maybe, but can look for others
    - reset email fixed, some unit test need to be rewritten - manisha
    - use server
    - remove css classes with dark mode since we are not using it
        - clean up branch?
            - parameters need to be added to some function descriptions
    - log in page features (when you scroll)
        - change to reflect our actual features - jimin
    - black font might be too harsh, switch to the one hassan mentioned maybe?
    - clean up attributes to only have categories that are being used - manisha
    - port maps automatically when running docker - aiden
    - audio wave animation when recording voice for task manager
        - hassan will look into it
    - modify toast to match our theme - colm
    - choose colours from gradient for the rest
        - emerald
        - teal
        - sky
        - violet
    - colours for pages
        - daily data - gradient borders (match account page)
        - journal - emerald
        - sleep - teal
        - task manager - sky
        - reminders -  violet
    - don’t need only one container, there can be multiple
    - video - jimin
    - loading testing on ai
        - ask if the existing scripts are enough
    - clean up format for docker - aiden
        - sentences arent capitalized etc
    - refactor components
        - caroline will look into refactoring add habit
        - duplication on all pages for auth
        - profile page
        - make loading into it’s own components as its used a lot
</details>