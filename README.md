<div align="center">

<img src="screenshots/logo.svg" alt="Vector logo" width="72">

# Vector

**Say the goal. See every day between here and there.**

Vector is an AI goal planner. Tell it what you want to learn, how long you have and how many hours a day you can give. It builds a roadmap in phases, schedules your daily sessions, and puts you in a small group of people working toward similar goals.

[![Live](https://img.shields.io/badge/Live-vectorai.me-2F4BFF?style=flat-square)](https://vectorai.me)
![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-222?style=flat-square&logo=express)
![Supabase](https://img.shields.io/badge/Supabase-1F1F1F?style=flat-square&logo=supabase)

**[Try it live →](https://vectorai.me)**

<img src="screenshots/landing.png" alt="Vector landing page" width="100%">

</div>

> [!NOTE]
> Vector's source code is private. This repository shows the product and the engineering behind it. The people and data in the screenshots are made up.

## Why Vector

"Learn DSA in three months" is easy to say. The hard part is knowing what to do today with the two hours you have, and what to do after you miss a few days.

Vector turns the goal into a schedule, keeps track of the work you do, and helps you replan when you fall behind.

## How it works

### 1. Describe your goal

Pick a ready-made goal or write your own, then set your level, time frame, daily hours and rest days.

<img src="screenshots/onboarding.png" alt="Goal form with level, time frame, daily hours and rest days" width="100%">

### 2. Get a roadmap that fits your time

The plan is split into phases and tasks, each with a time estimate and difficulty. The total work is sized to the hours you said you have.

<img src="screenshots/roadmap.png" alt="Roadmap with five phases and the tasks in the current phase" width="100%">

### 3. Work through today's plan

The dashboard shows today's sessions, the week ahead, your streak and a grade based on your last seven days.

<img src="screenshots/dashboard.png" alt="Dashboard with today's sessions, streak, grade and weekly plan" width="100%">

### 4. Stay accountable

An execution circle is a small group at a similar level with a similar goal. Members share wins and questions, and a leaderboard ranks everyone on the last 28 days, so recent work is what counts.

<table>
  <tr>
    <td width="50%"><img src="screenshots/execution-circle.png" alt="Execution circle with group stats and a feed"></td>
    <td width="50%"><img src="screenshots/leaderboard.png" alt="Circle leaderboard with a podium"></td>
  </tr>
</table>

## Features

| | |
|---|---|
| **Personal roadmaps** | Built from your goal, level, time frame and daily hours |
| **Focus timer** | A session can be marked done only after its planned time has been worked |
| **Catch-up plans** | Missed sessions can be moved into a new schedule, with a clear finish date |
| **Rest days, leaves and pauses** | Planned time off doesn't break a streak or lower a score |
| **Fair scoring** | Grades compare the work you did with the work you planned, so a one-hour plan and a five-hour plan are judged equally |
| **Execution circles** | Group feed, member progress, insights and a leaderboard |
| **Email reminders** | Daily reminders, nudges and weekly reports, each of which can be turned off |
| **Your data** | Export your data or delete your account from your profile |
| **Light and dark themes** | On desktop and mobile |

<table>
  <tr>
    <td width="50%"><img src="screenshots/session-timer.png" alt="Focus timer for one session"></td>
    <td width="50%"><img src="screenshots/dashboard-dark.png" alt="Dashboard in the dark theme"></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    U([User]) --> W[Web app<br/>Next.js]
    W --> A[API<br/>Express]
    W --> S[Sign-in<br/>Supabase Auth]
    A --> R[Roadmap engine]
    A --> P[Daily planner<br/>and scoring]
    A --> C[Execution circles]
    R --> L[LLM]
    R --> D[(PostgreSQL)]
    P --> D
    C --> D
```

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Motion |
| Backend | Node.js, Express 5, TypeScript, Zod |
| Data and sign-in | Supabase (PostgreSQL, Auth, Storage) |
| AI | OpenAI |
| Hosting | Vercel and Render |

## Engineering highlights

**AI output is checked before it is saved.** Language models are good at ordering topics and poor at making hours add up. Vector validates the structure of each generated plan, then scales its tasks to the user's real time budget.

```mermaid
flowchart LR
    G[Goal] --> T{Template<br/>available?}
    T -->|Yes| F[Fit to the user's time]
    T -->|No| M[Generate with AI] --> V[Validate structure] --> F
    F --> K[Check workload] --> S[Save everything<br/>or nothing]
```

**Common goals can skip the AI call.** When a reusable template matches the goal and level, Vector adapts it to the user's schedule. That is faster and costs less than generating a new plan.

**A failed generation leaves nothing half-built.** Only one generation can run per user, and the goal, phases and tasks are saved in a single transaction.

**Scores are calculated, not counted up.** An early version added points for every finished session, so scores never fell when someone stopped working. Now every grade, rank and streak comes from one set of rules applied to the real work history.

**The server owns the clock.** Session time is tracked on the server, so a timer keeps running after the browser closes, and changing the device's clock has no effect.

## About

Vector was founded by **Krish Gautam**, who also develops it, and is built with a [small student team](https://vectorai.me/about) at NIT Kurukshetra.

[Website](https://vectorai.me) · [LinkedIn](https://www.linkedin.com/in/krish-gautam-4662b7334/) · [GitHub](https://github.com/Krish-Gautam)

<sub>© 2026 Vector. All rights reserved. The text and images here may not be reused without permission.</sub>
