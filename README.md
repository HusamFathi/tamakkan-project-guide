# Tamakkan: how to start a software project

A handbook for any website or app, from the first idea to delivery.
It works for a client or for your own idea, alone or in a team.

## About and credit

This handbook comes from what I learned in the **Tamakkan** course, *Web Development with AI*, Cohort 1 (Tanmia 360).

- **Teacher:** Mosab Omaer ([mosabsomaer](https://github.com/mosabsomaer))
- **Original course repo:** [mosabsomaer/tamakkan](https://github.com/mosabsomaer/tamakkan)

This is my own summary in simple words, not an official course document. The "Working with AI" rules follow the 4Ds from Anthropic Academy, *AI Fluency: Framework and Foundations* (Dakan, Feller and Anthropic, CC BY-NC-SA 4.0).

## How to use this book

Every step has the same parts:

- **Why:** what the step protects you from.
- **For you:** what the human does and decides.
- **Prompt:** copy it to your AI agent. Replace the words in `[brackets]`.
- **Done when:** how you know you can move on.

The agent helps, and **you decide**. Read what it writes before you accept it.

## The path

**Idea → Questions → PRD → Proposal → Design → Setup → Build → Test → Secure → Launch → Hand over → Maintain**

For a small personal project, keep each step short. Skip the proposal if there is no client.

## Start every session with this

```text
You are helping me build [project name]: [one sentence about it].
Before you do anything, read README.md, PRD.md and design.md if they exist.

Rules:
- Use simple, clear language.
- If something is unclear, ask me. Do not guess.
- Work in small steps and stop after each one.
- Before a big change, show me your plan and wait for my yes.
- Do not read .env or any file with passwords or keys.
- Do not delete files, push, or publish anything unless I ask.
- At the end, tell me what you changed, how you checked it,
  and what is still not done.
```

---

## 1. Idea

**Why:** a good solution to the wrong problem is wasted work.

**For you**

- Write the problem before you think about the solution.
- Talk to at least one person who has this problem.
- Ask what they do today, and what is slow, hard or expensive.
- Decide how you will know the project helped, with a number if you can.

**Prompt**

```text
I have this idea: [describe it].
Do not suggest features or tools yet.
Ask me one question at a time until you understand:
who has the problem, what they do today, why it hurts,
and how we will measure success.
Then write the problem in two sentences and list
the assumptions that we have not checked.
```

**Done when:** you can say the problem in two sentences.

## 2. Questions

**Why:** every first request has gaps. A guess found late is expensive.

**For you**

- Write your own list of gaps first, then ask the agent for more.
- Ask about users, devices, first version, budget, deadline, content and who approves.
- Keep only the questions that change the scope, cost or deadline.
- Ask the client yourself. The agent must not invent answers.

**Prompt**

```text
Here is the request: [paste it].
Here are the gaps I found: [your list].
Find the gaps I missed. For each one, say if it changes
the scope, the cost or the deadline.
Give me the 5 most important questions in simple words
that a client can understand.
Do not answer them for the client.
```

| We asked | The answer | What it changes |
|---|---|---|
| | | |

**Done when:** each important question has an answer or is written as an assumption.

## 3. PRD (Product Requirements Document)

**Why:** it says **what** to build, so everyone expects the same thing.

**For you**

- Write features as things a user can do.
- Give every feature a check that answers yes or no.
- Split the features: first version, later, never.
- Read every line. Remove what you did not ask for.

**Prompt**

```text
Help me write PRD.md for [project].
Use these notes and answers: [paste them].
First ask me about anything missing, one question at a time.
Then write these sections:
Problem, Users, Pages, Features, Data, Out of scope, Risks.
Give every feature an ID (F-01, F-02) and a check in the form
"Given ..., when ..., then ...".
Include checks for wrong input and empty states.
Mark anything you assumed with "ASSUMPTION".
Do not choose tools or write code.
```

Example check: *Given a full room, when someone tries to book it, then the booking is refused.*

**Done when:** another person can test every feature from the document alone.

## 4. Proposal

**Why:** it says what you **promise**, and protects both sides.

**For you**

- Start with the client's problem, not with technology.
- You set the price and the dates. The agent does not know your speed or your costs.
- Write clearly what is not included and how changes are priced.
- State who pays hosting and the domain, and how long you fix bugs for free.
- If one part is risky, test it first with a small **proof of concept**.

**Prompt**

```text
Using PRD.md, write proposal.md for a client who is not technical.
Sections: Understanding, Approach, Scope (the feature IDs and
how to check each one), Timeline, Price, Not included,
What we need from you, After launch.
Leave price and dates as [TO FILL].
List any risky part that needs a proof of concept.
Then read it as a careful client and give me your
3 strongest objections.
```

**Done when:** the client agrees in writing.

## 5. Design

**Why:** changing a drawing is cheaper than changing code.

**For you**

- Choose the simplest tools that do the job.
- Prefer tools you can maintain.
- Check prices on the provider's own website.
- Ask what happens when something fails.

**Prompt**

```text
Read PRD.md. Propose a design and write it in design.md:
1. A Mermaid diagram of users, parts and where data is kept.
2. The tool for each part, why, and one other option.
3. The database tables, fields and how they connect.
4. The pages and what each one shows.
5. Cost to build and per month, with a link for each price.
   If you are not sure of a price, say so.
6. The most likely failures and what the user sees.
7. What we will not build.
Keep it as simple as possible. Do not write code yet.
```

**Done when:** you can explain how data goes from the screen to storage and back.

## 6. Setup

**Why:** a clean start stops lost work and leaked secrets.

**For you**

- Create a git repository, private if the work is for a client.
- Keep passwords and keys in `.env`, and never upload that file.
- Keep your AI rules in an instruction file, for example `CLAUDE.md`.
- Turn on two-step login for your accounts.

**Prompt**

```text
Read design.md and set up the project on my computer.
First show me the commands you will run and wait for my yes.
Then create:
- the project structure
- .gitignore that excludes .env
- .env.example with names only, no real values
- README.md with how to install and run
- CLAUDE.md with the project rules
Run the project and show me that it starts.
Do not push or deploy.
```

**Done when:** the project runs and the first commit has no secrets.

## 7. Build

**Why:** small parts are easy to check and easy to fix.

**For you**

- Build in this order: screens with sample data, user feedback, database, server logic, connection.
- One feature at a time. Test it, commit it, then start the next.
- Use proven components before making your own.
- Keep colours, fonts and spacing in one place.

**Prompt**

```text
Build only feature [F-01] from PRD.md.
First show me a short plan and the files you will change.
Then:
- use the existing components and style of the project
- check all input on the server
- show loading, empty, error and success states
- make it work on a small phone and with the keyboard
- write a test for the feature's check
Run the tests and show me the result.
Do not add features I did not ask for.
```

When something breaks:

```text
This is broken: [what you did], [what you expected],
[what happened, with the error message].
First reproduce it. Then explain the cause.
Fix the cause, not the symptom. Show that it works now.
```

**Done when:** each feature passes its check.

## 8. Test

**Why:** "it works on my computer" is not proof.

**For you**

- Use it yourself on a real phone.
- Try wrong input, double clicks and a slow connection.
- Watch a real person use it, and do not help them.
- Write every problem down before you fix any.

**Prompt**

```text
Test the project against every check in PRD.md.
Also test wrong input, empty fields, double submit,
slow network, small screen, keyboard only and contrast.
Give me a table: check, result (pass or fail), proof.
If you could not test something, say "not tested".
Do not fix anything yet. Sort the problems by how serious they are.
```

**Done when:** serious problems are fixed and the checks pass again.

## 9. Secure

**Why:** one mistake can expose your users' data.

**For you**

- Use a trusted library or service for login and payments.
- Collect only the data you need.
- Keep backups, and test that you can restore one.
- If a secret leaks, replace it. Deleting the file is not enough.

**Prompt**

```text
Act as a security reviewer. You did not write this code.
Check:
- login and permissions on every server route
- input checking and unsafe output
- secrets in the code and in git history (do not print them)
- error messages that reveal details
- libraries with known problems
For each finding give: where, how it can be misused,
how serious it is, and the fix.
Do not change anything until I decide.
```

**Done when:** every finding is fixed, or refused with a written reason.

## 10. Launch

**Why:** the project helps nobody until people can use it.

**For you**

- Put a simple version online early, then improve it.
- Set the real keys in the hosting settings, not in the code.
- Know how to return to the previous version.
- Test the live site yourself after every release.

**Prompt**

```text
Prepare this project for launch on [hosting service].
Give me a checklist: settings, environment variables (names only),
database changes, backup, domain, and how to roll back.
Run the build and tests and report the result.
Wait for my yes before you deploy.
After deployment, check the main actions on the live link.
```

**Done when:** the live link works on a phone and on a computer.

## 11. Hand over

**Why:** the owner must be able to continue without you.

**For you**

- The owner holds the domain, hosting and code accounts. You get access.
- The owner sets their own passwords. Never write passwords in a document.
- Show them the daily tasks, live.

**Prompt**

```text
Write HANDOFF.md for an owner who is not technical:
live link, accounts and who owns them, renewal dates,
monthly costs, daily tasks step by step, what to do
when something breaks, and who to call.
Do not include any password or key.
Mark unknown details as [TO FILL].
```

**Done when:** the owner does the daily tasks without your help.

## 12. Maintain

**Why:** software gets old even when nobody touches it.

**For you**

- Keep one list of bugs and requests.
- Fix serious problems first.
- New features go back to step 2.
- Check backups, costs and renewal dates regularly.

**Prompt**

```text
Here are new bugs and requests: [list].
Sort them: urgent bug, normal bug, new feature, unclear.
For each, say what you need to know and how big it is.
Check for outdated libraries, but do not update anything yet.
Then write a short message to users about what changed,
in their words.
```

**Done when:** there are no urgent problems and the list is up to date.

---

## Working with AI

| Rule | For you | Ask the agent |
|---|---|---|
| Delegate | Decide what it does and where it stops | "Only look and report" or "Make the change" |
| Describe | Say what you want, how, and in what form | "Ask me if something is missing" |
| Check | Test the result yourself | "Show me proof it works" |
| Own | You answer for what you deliver | "Tell me what you are not sure about" |

## Quick checklist

- [ ] I can explain the problem.
- [ ] I know who the users are.
- [ ] I asked my questions.
- [ ] I wrote what is in and out of scope.
- [ ] Every feature has a check.
- [ ] I have a simple design.
- [ ] Secrets are kept out of git.
- [ ] I tested it myself on a phone.
- [ ] The owner has every account.
