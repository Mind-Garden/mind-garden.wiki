# Meeting Minutes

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
