# Month 3 — Real project (Weeks 9–12)

> Part of the [Code + AI Crash Course mobile teaching plan](README.md). Classes run Mon–Fri, 1 h 20 min each. Every topic is explained for **Android** (Kotlin, Jetpack Compose, Android Studio) and **iOS** (Swift, SwiftUI, Xcode). The same content, with a calendar and search, is in [course-site.html](course-site.html).

Teams of 3–4 build one Android or iOS app with a Supabase backend, ship an installable build, check its security and demo it live in Goa on **Sat 3 Apr 2027**.

## This month

| Week | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| **9. Backend basics** | 8 Mar: [Teams and project choice](#mon-8-mar--teams-and-project-choice) | 9 Mar: [Data design](#tue-9-mar--data-design) | 10 Mar (holiday): [Supabase and Row Level Security](#wed-10-mar--supabase-and-row-level-security) | 11 Mar: [Connect the app](#thu-11-mar--connect-the-app) | 12 Mar: [Login + the A/B security test](#fri-12-mar--login--the-ab-security-test) |
| **10. Build sprint 1** | 15 Mar: [Sprint planning](#mon-15-mar--sprint-planning) | 16 Mar: [Pull requests and reviews](#tue-16-mar--pull-requests-and-reviews) | 17 Mar: [Build day + merge conflicts](#wed-17-mar--build-day--merge-conflicts) | 18 Mar: [Build day: mentor rounds](#thu-18-mar--build-day-mentor-rounds) | 19 Mar: [Review day + sprint demo](#fri-19-mar--review-day--sprint-demo) |
| **11. Build sprint 2** | 22 Mar (holiday): [Ship the Android app](#mon-22-mar--ship-the-android-app) | 23 Mar: [Ship the iOS app (and how stores work)](#tue-23-mar--ship-the-ios-app-and-how-stores-work) | 24 Mar: [Security checklist on your own app](#wed-24-mar--security-checklist-on-your-own-app) | 25 Mar: [Polish: states, dark mode, accessibility](#thu-25-mar--polish-states-dark-mode-accessibility) | 26 Mar (holiday): [Icon, name, versions and README](#fri-26-mar--icon-name-versions-and-readme) |
| **12. Demo day** | 29 Mar: [Demo format + rehearsal 1](#mon-29-mar--demo-format--rehearsal-1) | 30 Mar: [The examiner drill](#tue-30-mar--the-examiner-drill) | 31 Mar: [Fix list](#wed-31-mar--fix-list) | 1 Apr: [Rehearsal 2 + backups](#thu-1-apr--rehearsal-2--backups) | 2 Apr: [Final dry run + certificate + logistics](#fri-2-apr--final-dry-run--certificate--logistics) |

## Week 9 — Backend basics

*8 Mar – 12 Mar 2027.* **Goal:** Servers, databases, APIs with Supabase. Teams formed and projects chosen. A project plan and a working backend skeleton.

### Mon, 8 Mar · Teams and project choice

*Week 9 · Monday*

**Topics today**

1. Forming teams
2. Choosing a project
3. The 1-page plan
4. The must-haves: CRUD

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Which app would actually help your college?” Quick chat brainstorm. |
| 0:05 | Explain + show | Team rules, project ideas, and what makes a 4-week project the right size. |
| 0:25 | Students do | Teams form and choose a project. Mentor approves or shrinks the scope. |
| 0:40 | Explain + show | The 1-page plan and CRUD, with the canteen app as the example. |
| 0:55 | Lab | Teams write their plan and sketch their screens. |
| 1:10 | Recap + doubts | Recap. Doubts (and remaining Month 2 live reviews). Tomorrow: data design. |

**Say it like this**

> Pick something small enough to **finish**. A finished simple app beats an unfinished clever one on demo day, every time.

**Topic notes**

#### 1. Forming teams

Teams have 3–4 members. Mix strengths: someone who enjoys UI, someone who enjoys logic, someone organised enough to manage the issue list, and everyone writes code. Agree on the rules on day one: where you talk, when you meet, how work is split, and what happens when someone misses a deadline.

*On mobile:* Each team picks **one** platform: an Android app (any laptop) or an iOS app (every member needs a Mac). Mixed codebases can't be merged.

#### 2. Choosing a project

Good projects are small, real, and need the four building blocks: login, shared saved data, a list, and a detail/edit screen. Examples: canteen pre-order, campus lost & found, bus timetable with favourites, study-group finder, event check-in with a QR code. Avoid real-money payments, map-heavy apps, fully real-time chat, and anything needing hardware you don't have.

#### 3. The 1-page plan

The plan covers the **problem** (one sentence), the **users** (who, when, where), the **core features** (3–5 must-haves), the **screens** (4–6 sketches with the flow), the **data** (tables), and a **“not doing”** list. The not-doing list protects your time when new ideas tempt you in Week 10.

#### 4. The must-haves: CRUD

**Login** means data belongs to someone. **Saved data** lives in the backend and is shared across devices. A **list screen** reads many rows. A **detail/edit screen** reads one and creates, updates or deletes it. Together these cover **CRUD** (Create, Read, Update, Delete), the core of most apps you use every day.

**Questions students ask**

- **Can we change our project later?** This week, yes. After Week 10 starts, only small changes, or you won't finish.

### Tue, 9 Mar · Data design

*Week 9 · Tuesday*

**Topics today**

1. Tables, rows and columns
2. Keys and relationships
3. Types and constraints
4. From screens to queries

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a messy spreadsheet of canteen orders. “What's wrong with keeping it like this?” |
| 0:05 | Explain + show | Tables, rows and columns, then keys and relationships. |
| 0:25 | Students do | Teams turn their plan's nouns into tables and columns. |
| 0:40 | Explain + show | Types, constraints, and screens → queries, including who may read/write. |
| 0:55 | Lab | Teams draw their table diagram and the query each screen needs. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: Supabase. |

**Say it like this**

> A database is a set of **spreadsheets that check their own data**. Constraints refuse a quantity of –3 even when the app forgets to check.

**Topic notes**

#### 1. Tables, rows and columns

A database stores data in **tables**, like spreadsheets: each **row** is one thing (one order), each **column** is one detail (item, quantity, time). Turn the **nouns** in your plan into tables and their **details** into columns.

*Example:* Canteen: `menu_items` (name, price, is_available) and `orders` (user_id, item, quantity, status, created_at).

#### 2. Keys and relationships

Every table gets a **primary key** (`id`) that uniquely identifies each row. A **foreign key** points to a row in another table: `orders.user_id` points to the user who placed it. Relationships let you ask “all orders for this user” without copying user details into every order.

#### 3. Types and constraints

Columns have types: `text`, `int`, `numeric` (for money), `boolean`, `timestamptz`, `uuid`. **Constraints** such as `not null` and `check (quantity > 0)` make the database refuse bad data even if the app has a bug. That's your last line of defence.

#### 4. From screens to queries

For each screen, write the question it asks the database: the menu screen asks “all available items”, the order screen asks “my orders, newest first”. Then decide **who may read and write each table**. Everyone can read the menu, but users may only see and change their own orders. That becomes Wednesday's security rules.

**Questions students ask**

- **Why not store everything in one table?** You'd copy the same details again and again, and they'd drift apart. Separate tables linked by ids stay consistent.

### Wed, 10 Mar · Supabase and Row Level Security

*Week 9 · Wednesday*

> **Holiday:** Id-ul-Fitr (the date can move a day with the moon sighting). Suggested make-up: Sat 13 Mar.

**Topics today**

1. The restaurant analogy
2. Creating the project and tables
3. Row Level Security and policies
4. Publishable key vs secret key

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Your friend places an order on her phone. How does the counter see it?” |
| 0:05 | Explain + show | The restaurant analogy, then create a Supabase project and the orders table live. |
| 0:25 | Students do | Teams create their project and tables. |
| 0:40 | Explain + show | RLS and policies, then publishable vs secret key. |
| 0:55 | Lab | Teams enable RLS and write policies for every table. Mentor checks each one. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: connecting the app. |

**Say it like this**

> `enable row level security` **locks every door**. Each policy then opens exactly one, for exactly the right people.

**Topic notes**

#### 1. The restaurant analogy

**App** = the menu and the waiter. **API** = the order-slip format the kitchen accepts. **Server** = the kitchen. **Database** = the storeroom. **Auth** = the door staff who know which customer is which. **RLS** = the rule that each customer only sees their own orders. The phone never touches the database directly.

*On mobile:* Supabase runs **Postgres** and automatically creates a REST API for every table, so you don't write server code for basic reads and writes.

#### 2. Creating the project and tables

On supabase.com: New project → choose a region close to users (Mumbai for India) → Table editor or SQL editor → create your tables. Note the **project URL** and the **publishable key** (Project Settings → API). The database password and secret keys stay private.

#### 3. Row Level Security and policies

**RLS** makes Postgres check a policy for every row on every request. With RLS enabled and no policies, nobody can access anything. Policies open specific access: `using (…)` decides which rows a user can see, update or delete; `with check (…)` decides which rows they may write. `auth.uid()` is the logged-in user's id.

*Example:* Everyone can read the menu: `for select using (true)`. Users manage only their own orders: `using (auth.uid() = user_id) with check (auth.uid() = user_id)`.

#### 4. Publishable key vs secret key

The **publishable (anon) key** identifies your project; it's safe in apps because RLS limits what it can do. The **secret (service_role) key** bypasses RLS completely, with full admin power: use it only on trusted servers, never in an app and never in Git. If it leaks, rotate it in the dashboard immediately.

*On mobile:* Remember Week 4: anything in an APK or IPA is public, which is exactly why only the publishable key may go there.

**Show on screen**

```sql
-- Supabase → SQL editor
create table orders (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id),
  item text not null,
  quantity int not null check (quantity > 0),
  created_at timestamptz default now()
);

alter table orders enable row level security;          -- lock every door

create policy "users manage their own orders"          -- open exactly one
  on orders for all
  using (auth.uid() = user_id)                         -- see only own rows
  with check (auth.uid() = user_id);                   -- write only own rows
```

**Questions students ask**

- **Is Supabase the server?** Yes, a server someone else runs for us. We still design the tables and the rules.

### Thu, 11 Mar · Connect the app

*Week 9 · Thursday*

**Topics today**

1. Adding the SDK
2. Create the client once
3. Reading rows with the query builder
4. Decoding into your own types

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the empty app next to the table full of rows. “Let's connect them.” |
| 0:05 | Explain + show | Adding the SDK on Android, then creating the client once. |
| 0:25 | Students do | Teams add the SDK and get a successful build. |
| 0:40 | Explain + show | Query builder and decoding, then the iOS version. |
| 0:55 | Lab | Teams show one list from their own database on screen. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: login and the security test. |

**Say it like this**

> Read the query like a sentence: *from* the orders table, *select* everything, *order* newest first. It's the Week 7 API call again, but this time the data is ours.

**Topic notes**

#### 1. Adding the SDK

An **SDK** wraps the API so you call functions instead of building HTTP requests by hand. It also handles tokens, sessions and JSON.

**Android:** **supabase-kt**: add the BOM plus `postgrest-kt`, `auth-kt` and a Ktor engine to `build.gradle.kts`, and the kotlinx.serialization plugin. It needs minSdk 26 or higher, and the INTERNET permission.

**iOS:** **supabase-swift**: File → Add Package Dependencies → `https://github.com/supabase/supabase-swift`.

#### 2. Create the client once

Create the client **once** at app start with the project URL and publishable key, then reuse it everywhere. Creating a new client per screen wastes resources and can lose the login session.

**Android:** `createSupabaseClient(url, key) { install(Auth); install(Postgrest) }`, kept in one object or provided to your repositories.

**iOS:** One `SupabaseClient` instance, e.g. in a `Supabase.swift` file.

#### 3. Reading rows with the query builder

Queries read like a sentence: *from* orders, *select* everything, *order* newest first, *filter* by status. RLS filters rows automatically, so the app doesn't need to add “only my rows” itself.

**Android:** `supabase.from("orders").select { filter { eq("status", "ready") } }`

**iOS:** `supabase.from("orders").select().eq("status", value: "ready")`

#### 4. Decoding into your own types

The result is JSON, decoded into the same kind of types you used in Week 7. Column names must match your property names, or be mapped.

**Android:** A `@Serializable data class CanteenOrder(…)`, then `.decodeList()`. Use `@SerialName("created_at")` for snake_case columns.

**iOS:** A `Decodable` struct, returned by `.execute().value`. Use `CodingKeys` for snake_case columns.

**Show on screen**

*Android · Kotlin*

```kotlin
// build.gradle.kts: the supabase-kt BOM, postgrest-kt, auth-kt and a Ktor
// engine (see Supabase's Kotlin quickstart). Needs minSdk 26 or higher.

val supabase = createSupabaseClient(
    supabaseUrl = "https://YOUR-PROJECT.supabase.co",
    supabaseKey = "YOUR-PUBLISHABLE-KEY"      // public by design; RLS protects the data
) {
    install(Auth)
    install(Postgrest)
}

@Serializable
data class CanteenOrder(val id: String, val item: String, val quantity: Int)

suspend fun loadOrders(): List<CanteenOrder> =
    supabase.from("orders")
        .select {
            order(column = "created_at", order = Order.DESCENDING)
        }
        .decodeList<CanteenOrder>()
```

*iOS · Swift*

```swift
// Add package: https://github.com/supabase/supabase-swift
let supabase = SupabaseClient(
    supabaseURL: URL(string: "https://YOUR-PROJECT.supabase.co")!,
    supabaseKey: "YOUR-PUBLISHABLE-KEY"
)

struct CanteenOrder: Decodable, Identifiable {
    let id: UUID
    let item: String
    let quantity: Int
}

func loadOrders() async throws -> [CanteenOrder] {
    try await supabase
        .from("orders")
        .select()
        .order("created_at", ascending: false)
        .execute()
        .value
}
```

**Questions students ask**

- **Why is my list empty?** Probably RLS working correctly: there are no rows this user is allowed to see yet. Log in and add one.

### Fri, 12 Mar · Login + the A/B security test

*Week 9 · Friday*

**Topics today**

1. Supabase Auth with email
2. Sessions and auth state
3. The A/B security test
4. Week 9 checkpoint

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “How would you prove a stranger can't see your orders?” Collect ideas. |
| 0:05 | Explain + show | Supabase Auth, then sessions and auth state on Android (then iOS). |
| 0:25 | Students do | Teams add sign-up and login and switch screens on auth state. |
| 0:40 | Explain + show | The A/B test, live, including switching RLS off for 10 seconds. |
| 0:55 | Lab | Teams run and record their own A/B test. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> Logging in gives each user a **wristband** (Week 4). RLS is the door staff checking that wristband on every single row.

**Topic notes**

#### 1. Supabase Auth with email

**Supabase Auth** handles sign-up, login, password reset and sessions, so the app never stores passwords. Email confirmation is on by default (you can turn it off while testing).

**Android:** `supabase.auth.signUpWith(Email) { email = …; password = … }` and `supabase.auth.signInWith(Email) { … }`.

**iOS:** `try await supabase.auth.signUp(email:password:)` and `signIn(email:password:)`.

#### 2. Sessions and auth state

After login the SDK stores the session and refreshes the token automatically. The app watches the **auth state** to decide which screen to show: logged out → login screen, logged in → home.

**Android:** Collect `supabase.auth.sessionStatus` (a Flow) in a ViewModel.

**iOS:** Loop over `supabase.auth.authStateChanges`. supabase-swift keeps the session in the Keychain.

#### 3. The A/B security test

The proof that RLS works. Create users A and B. As A, add an order. As B, list orders: empty. As B, try to change A's order: it fails. Temporarily disable RLS: B now sees A's data, which is exactly the leak RLS prevents. Re-enable it, and record the whole thing as evidence for demo day.

#### 4. Week 9 checkpoint

Each team has a plan, a table diagram, Supabase with RLS on every table, an app that logs in and shows one list from the database, and a video of the A/B test. That's the **working backend skeleton** the programme asks for in Week 9.

**Questions students ask**

- **Do we have to use email login?** It's the simplest. Google sign-in is possible but takes more setup, so add it only if you finish early.

**Homework · checkpoint:** Each team: the 1-page plan, a table diagram, a GitHub repo with the skeleton (login + one list from Supabase), and a short video of the A/B security test.

## Week 10 — Build sprint 1

*15 Mar – 19 Mar 2027.* **Goal:** Teamwork with Git, branches and pull-request reviews. Core features working.

### Mon, 15 Mar · Sprint planning

*Week 10 · Monday*

**Topics today**

1. Issues and the project board
2. Splitting work
3. Definition of done
4. One branch per issue

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Four people, one app, one week. How do you avoid stepping on each other?” |
| 0:05 | Explain + show | Issues, the board, and splitting work by contract. |
| 0:25 | Students do | Teams turn their plan into issues and assign owners. |
| 0:40 | Explain + show | Definition of done, then one branch per issue. |
| 0:55 | Lab | Each student opens their first branch and starts their issue. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: pull requests. |

**Say it like this**

> A sprint is a **short, fixed race** with a clear finish line. The board shows who's running which leg.

**Topic notes**

#### 1. Issues and the project board

**GitHub Issues** turn the plan into tasks: one feature or bug each, with a clear title (“Cart shows total with GST”), acceptance criteria (how we'll know it's done), an assignee and labels. A **Project board** (To do / In progress / Done) shows the sprint at a glance.

*Tip:* Write “Closes #12” in a PR description and GitHub closes the issue on merge.

#### 2. Splitting work

Split work so people don't edit the same files at once: by screen (one person owns the cart screen), or by layer (one person owns the repository the others call). Agree on the **contracts** first, such as the data class names and the repository function names, so everyone can build against them in parallel.

#### 3. Definition of done

A task is done when: it works on a real device, it handles loading/empty/error, it has at least one test where it makes sense, the AI-LOG is updated, and a teammate has reviewed the PR. Writing this down stops “done” meaning different things to different people.

#### 4. One branch per issue

Each issue gets its own branch from the latest main: `git switch main` → `git pull` → `git switch -c feature/cart-total`. Short-lived branches (1–2 days) merge far more easily than long ones.

**Questions students ask**

- **How big should an issue be?** Something one person can finish in a day or two. If it's bigger, split it.

### Tue, 16 Mar · Pull requests and reviews

*Week 10 · Tuesday*

**Topics today**

1. Pull requests
2. Protecting main
3. How to review
4. Kind, specific comments

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show two review comments: “wrong” and a specific, kind one. Which helps more? |
| 0:05 | Explain + show | Pull requests and protecting main, set up live on a team repo. |
| 0:25 | Students do | Teams set up branch protection and CI on their repo. |
| 0:40 | Explain + show | How to review and how to write comments. |
| 0:55 | Lab | Students open their first PR and review a teammate's. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: build day and merge conflicts. |

**Say it like this**

> **Nobody pushes straight to main.** Every change goes through a pull request, and someone else reads it first.

**Topic notes**

#### 1. Pull requests

A **pull request (PR)** asks to merge your branch into main. Describe what changed, why, how to test it, add screenshots for UI changes, and reference AI-LOG entries. Reviewers read the diff, comment line by line, then approve or request changes.

#### 2. Protecting main

Use GitHub's **branch protection** (rulesets): require a pull request with at least one approval, and passing CI, before anything reaches main. Then nobody can break main, even by accident, and main always builds.

**Android:** Add the Week 3 Android workflow so every PR runs `./gradlew test` and builds the APK.

#### 3. How to review

Use the Week 8 checklist: explainable, clear names, no warnings, edge cases (empty, offline, rotation), nothing unsafe, tests, AI logged. For UI changes, check the screenshots in light and dark mode. Pull the branch and run it if you're not sure.

#### 4. Kind, specific comments

Point at the line, describe the problem and its effect, suggest a direction, and ask rather than command: “If the list is empty this shows a blank screen. Could we add an empty state?” Mark small preferences with “nit:”. Approve when it's good enough, not perfect.

**Show on screen**

```bash
git switch -c feature/cart-total        # 1. your own copy (branch)
# ... write code, with AI help, logged in AI-LOG.md ...
git add -A
git commit -m "Add cart total with 5% GST"
git push -u origin feature/cart-total   # 2. share it
# 3. open a Pull Request on GitHub → teammate reviews → merge
git switch main && git pull             # 4. everyone updates

# Resolving a conflict: Git marks both versions
<<<<<<< HEAD
val gstRate = 0.05
=======
val gstRate = 0.12
>>>>>>> feature/gst-change
# keep the right one, delete the three marker lines, build, commit
```

**Questions students ask**

- **The AI wrote it. Do I still need a review?** Yes, especially then. The reviewer checks it against the AI-LOG.

### Wed, 17 Mar · Build day + merge conflicts

*Week 10 · Wednesday*

**Topics today**

1. What a merge conflict is
2. Resolving the markers
3. Conflict hot spots on Android
4. Conflict hot spots on iOS

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Two volunteers edit the same line and merge. “Git doesn't know who's right. Do you?” |
| 0:05 | Explain + show | What conflicts are and resolving the markers, live. |
| 0:25 | Students do | Each team creates and resolves one conflict on purpose. |
| 0:40 | Explain + show | Android and iOS conflict hot spots. |
| 0:55 | Lab | Build time on core features. Mentor rounds. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: more build time. |

**Say it like this**

> A merge conflict is two people **changing the same line on their photocopies**. Git shows both and asks you to choose. It's normal, not a disaster.

**Topic notes**

#### 1. What a merge conflict is

When two branches change the **same lines**, Git can't merge them automatically, so it marks the file as conflicted. Different lines in the same file merge fine. Conflicts are normal in teams, and small, frequent merges keep them small.

#### 2. Resolving the markers

Git marks a conflict with `>>>>>> branch` (theirs). Decide what to keep, delete all three marker lines, build and test, then commit. Android Studio and Xcode both have a merge tool with “accept left / right / both”.

#### 3. Conflict hot spots on Android

Some files are edited by everyone.

**Android:** `libs.versions.toml` and `build.gradle.kts` when two people add libraries; `strings.xml` when everyone adds text; `AndroidManifest.xml` for permissions and activities. Let one person own dependency changes per day, and pull often.

#### 4. Conflict hot spots on iOS

Xcode stores the project's file list in `project.pbxproj`, a large file full of generated IDs. When two people add files at once, both edit it.

**iOS:** Use Xcode 16+ synchronized **folders** (far fewer pbxproj edits), agree on who adds new files, and merge often. If a pbxproj conflict becomes a mess, keep one version and re-add the missing files in Xcode.

**Questions students ask**

- **How do we avoid conflicts?** Small PRs, pull often, and split work so two people aren't editing the same file.

### Thu, 18 Mar · Build day: mentor rounds

*Week 10 · Thursday*

**Topics today**

1. Stand-up
2. Asking for help well
3. Integrating features
4. Keeping main green

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Stand-up, team by team: done, doing, blocked. |
| 0:05 | Explain + show | Asking for help well, with a good and a bad example from WhatsApp. |
| 0:25 | Students do | Build time. Mentor visits each team (10 minutes each). |
| 0:40 | Explain + show | Integration check: each team runs the merged app on a device. |
| 0:55 | Lab | Build time. Fix integration bugs first. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: review day and sprint demo. |

**Say it like this**

> Stuck time is the biggest waste in a sprint. **Thirty minutes stuck alone is the limit**, then ask.

**Topic notes**

#### 1. Stand-up

Start with a 5-minute **stand-up**: each person says what they finished, what they're doing today, and what's blocking them. Blockers get solved after the stand-up, not during it.

#### 2. Asking for help well

Stuck for 30 minutes alone? Ask. A good question has the goal, what you tried, the exact error (copied, not a photo), and the smallest code that shows the problem. Writing it out often solves it before anyone answers.

#### 3. Integrating features

Features built separately must work together. Merge early, then run the whole app on a device: does the cart screen get the data the menu screen saves? Do the screens share the same repository instance? Integration bugs are cheaper to find on Thursday than on demo day.

#### 4. Keeping main green

If CI fails on main, fixing it is the team's top priority, before any new feature. A red main blocks everyone's next merge and hides new bugs behind old ones.

**Questions students ask**

- **Is asking for help a sign I'm not good enough?** No. Professional developers ask all the time. Asking well is a skill.

### Fri, 19 Mar · Review day + sprint demo

*Week 10 · Friday*

**Topics today**

1. Review every open PR
2. The sprint demo
3. Retrospective
4. Planning sprint 2

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “What's one thing your team built this week that you're proud of?” |
| 0:05 | Explain + show | Review session: every open PR reviewed in class. |
| 0:25 | Students do | Teams merge the approved PRs. |
| 0:40 | Explain + show | Sprint demos: 3 minutes per team, on a real device. |
| 0:55 | Lab | Retrospective and sprint-2 planning in teams. |
| 1:10 | Recap + doubts | Recap. Doubts. Homework set. |

**Say it like this**

> Your Git history is evidence. The mentor reads it on demo day to see each member's share of the work.

**Topic notes**

#### 1. Review every open PR

Every open PR gets a reviewer from the team, and the mentor spot-checks. Reviewing other people's code is also how you learn the parts of the app you didn't write, which you'll be asked about on demo day.

#### 2. The sprint demo

Each team shows only what works **right now**, on a real device: no slides, no plans. Three minutes each. Demos expose integration problems, and they're rehearsal for the real demo day.

#### 3. Retrospective

Fifteen minutes of honest reflection: what went well, what went badly, and one thing to change in sprint 2. Focus on the process (“our PRs were too big”), not on blaming people.

#### 4. Planning sprint 2

List what's left: remaining features, bugs from the demo, shipping the app, the security checklist and polish. Cut features if needed. A smaller finished app beats a bigger broken one. Give every item an owner.

**Questions students ask**

- **What if our core features don't work yet?** Cut scope now. Decide the smallest version that works end to end and finish that first.

**Homework · checkpoint:** Core features merged to main, with every member having merged PRs and at least 2 reviews given. Sprint-2 plan with an owner for every item.

## Week 11 — Build sprint 2

*22 Mar – 26 Mar 2027.* **Goal:** Shipping installable builds, security checks, polish. The full app in testers' hands.

### Mon, 22 Mar · Ship the Android app

*Week 11 · Monday*

> **Holiday:** Holi. Suggested make-up: Sat 27 Mar.

**Topics today**

1. Release builds and R8
2. Signing and the keystore
3. Ways to share an Android app
4. Why we don't publish to production

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “How would your grandmother install your app?” Discuss the options. |
| 0:05 | Explain + show | Release builds, R8 and signing, live in Android Studio. |
| 0:25 | Students do | Teams create a keystore, back it up, and build a signed release. |
| 0:40 | Explain + show | The three sharing options, and the 12-tester rule. |
| 0:55 | Lab | Teams publish their APK (GitHub Release or Firebase App Distribution) and install it on a phone that isn't theirs. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: shipping iOS. |

**Say it like this**

> Shipping is **moving the app from your laptop to other people's phones**. On Android that's a signed file and a link.

**Topic notes**

#### 1. Release builds and R8

A **release build** is optimised for users: no debug logs, smaller, faster.

**Android:** Release builds run **R8**, which removes unused code and renames the rest. Test the release build on a phone before sharing it, because R8 can occasionally break code that relies on class names (such as some JSON libraries), which needs a keep rule.

#### 2. Signing and the keystore

Release builds must be signed.

**Android:** Build → Generate Signed App Bundle or APK → create a **keystore**. Back it up in two safe places and never commit it. Keep the passwords out of `build.gradle.kts` (use `local.properties` or environment variables). On Google Play, **Play App Signing** keeps the final signing key safe for you.

#### 3. Ways to share an Android app

There are three ways for testers to install it.

**Android:** **A:** attach the signed APK to a **GitHub Release**: free and permanent, and testers allow “install unknown apps”. **B:** **Firebase App Distribution**: free, testers get an email invite. **C:** **Play Console** internal testing (US$25 one-time account): testers join through an opt-in link and install from the Play Store.

#### 4. Why we don't publish to production

Google Play requires new personal developer accounts to run a closed test with at least 12 testers for 14 days before releasing to the public. That doesn't fit a 4-week project, and it isn't needed: the certificate needs an installable, working app and its code, not a public store listing.

**Show on screen**

```bash
# Android → an installable link
# Build → Generate Signed App Bundle or APK… → create a keystore (BACK IT UP)
# Option A: attach the signed APK to a GitHub Release (free, permanent link)
# Option B: Firebase App Distribution (free; testers get an email invite)
# Option C: Play Console (US$25 once) → Internal testing → testers' emails
#           → share the opt-in link. New personal accounts need 12 testers
#           in closed testing for 14 days before production release.

# iOS → TestFlight public link
# Product → Archive → Distribute App → App Store Connect
# TestFlight → External Testing → new group → enable Public Link
# Submit for Beta App Review (once). Builds expire after 90 days.

# Security sweep: search your repo
git grep -n -i "service_role\|secret\|sk_live"
git grep -n "http://"
git grep -n "Log.d\|println(\|print("
```

**Questions students ask**

- **Is it safe to install an APK from GitHub?** Only from people you trust, which is why Play Protect warns. For your own testers it's fine.

### Tue, 23 Mar · Ship the iOS app (and how stores work)

*Week 11 · Tuesday*

**Topics today**

1. Archive and upload
2. TestFlight testers and the public link
3. Builds expire
4. Calendar time vs effort

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Why might your app take a day to reach a friend's iPhone?” |
| 0:05 | Explain + show | Archive, upload and TestFlight, shown on the mentor's academy account. |
| 0:25 | Students do | iOS teams upload their build. Android teams finish testers and links. |
| 0:40 | Explain + show | Build expiry and durable links, and calendar time vs effort. |
| 0:55 | Lab | All teams test each other's apps on real devices and file issues for what breaks. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the security checklist. |

**Say it like this**

> An iPhone app goes through Apple's checkpoint before testers get it. **Start the upload early** so the waiting doesn't land on demo week.

**Topic notes**

#### 1. Archive and upload

iOS apps reach testers through App Store Connect.

**iOS:** Set the version and build number, choose “Any iOS Device”, then Product → Archive → Distribute App → App Store Connect. Processing takes from minutes to an hour, then the build appears in TestFlight.

*On mobile:* Android teams: watch this too. You need to explain how both platforms ship on demo day.

#### 2. TestFlight testers and the public link

TestFlight is Apple's beta-testing app.

**iOS:** **Internal testers** (team members on the developer account, up to 100) get builds straight away. **External testers** (up to 10,000) need a one-time **Beta App Review**, then can join through a **public link**.

#### 3. Builds expire

TestFlight builds expire after **90 days**, and Firebase App Distribution and Play internal testing links depend on the account staying active. A GitHub Release APK and the source repo are the most durable records of the project, which matters because the certificate links stay up for a year.

#### 4. Calendar time vs effort

Some steps take calendar time, not effort: App Store processing, Beta App Review (usually about a day), certificates, inviting testers. Start them early in the week so the waiting happens in parallel with your other work.

**Questions students ask**

- **Does an Android team need TestFlight?** No. But everyone should be able to explain how both platforms ship.

### Wed, 24 Mar · Security checklist on your own app

*Week 11 · Wednesday*

**Topics today**

1. RLS and the Security Advisor
2. Secrets sweep, including inside the app
3. HTTPS only
4. Tokens, logs and permissions

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “In Week 4 you found bugs in my code. Today, yours.” |
| 0:05 | Explain + show | RLS check and secrets sweep, including opening an APK in APK Analyzer. |
| 0:25 | Students do | Teams run the repo search and the APK/app check, and post what they found. |
| 0:40 | Explain + show | HTTPS, tokens, logs and permissions, including the merged manifest. |
| 0:55 | Lab | Teams fix every finding and fill in the checklist with an explanation per row. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: polish. |

**Say it like this**

> The security check is the **final inspection before opening the shop**: doors locked (RLS), no keys lying around (secrets), everything sent sealed (HTTPS).

**Topic notes**

#### 1. RLS and the Security Advisor

For every table, check that RLS is enabled and the policies match the plan. Then repeat the A/B test with the **installed release build**, not only on your laptop. Supabase's dashboard has a **Security Advisor** that warns about tables without RLS, so check it.

#### 2. Secrets sweep, including inside the app

Search the repo for `service_role`, `secret`, `sk_`, keystores and `.env` files. If a secret was ever committed, rotate it now. Then look inside your own app: only the publishable key should be there.

**Android:** An APK is a zip file: open it with Android Studio's **APK Analyzer** (Build → Analyze APK) and search its contents.

**iOS:** Search the built app bundle's Info.plist and resources.

#### 3. HTTPS only

Search for `http://` in the code. Every API URL should use https://.

**Android:** The manifest must not set `usesCleartextTraffic="true"`, and any network security config must not allow cleartext.

**iOS:** Info.plist must not contain `NSAllowsArbitraryLoads`.

#### 4. Tokens, logs and permissions

Login is handled by Supabase Auth, so the app never stores the password. Know where the session is kept and write it in the checklist. Remove logs that print tokens, emails or whole responses. List every permission the app requests and justify each one in a sentence, removing any you don't use.

**Android:** Check the **merged manifest** tab in Android Studio: libraries can add permissions you didn't write.

**iOS:** Check every `NS…UsageDescription` in Info.plist.

**Questions students ask**

- **Can people find our Supabase key inside the APK?** Yes, the publishable key. That's expected, and RLS makes it harmless. The A/B test proved it.

### Thu, 25 Mar · Polish: states, dark mode, accessibility

*Week 11 · Thursday*

**Topics today**

1. Loading, empty and error states
2. Dark mode and dynamic colour
3. Accessibility: text size and screen readers
4. Touch targets and contrast

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open each team's app with no data and no internet. “What does the user see?” |
| 0:05 | Explain + show | Loading, empty and error states, then dark mode. |
| 0:25 | Students do | Teams fix their states and dark-mode problems. |
| 0:40 | Explain + show | Accessibility: largest text, TalkBack/VoiceOver live, then the scanner tools. |
| 0:55 | Lab | Teams run Accessibility Scanner or Inspector and fix the top 3 findings. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: icon, name and README. |

**Say it like this**

> Polish is what users notice first. An empty screen with no message looks broken, even when the code is perfect.

**Topic notes**

#### 1. Loading, empty and error states

Every list screen needs four states: **loading**, **empty** (a message and the next action: “No orders yet. Tap + to place one.”), **error** (what happened and Retry) and **loaded**. These are where unfinished apps look most broken.

#### 2. Dark mode and dynamic colour

Switch the phone to dark mode and check every screen: readable text, no white boxes, visible icons. Fix by using theme colours instead of hard-coded ones.

**Android:** Take colours from `MaterialTheme.colorScheme`; dynamic colour on Android 12+ matches the user's wallpaper.

**iOS:** Use semantic colours (`.primary`, `.secondary`) and asset-catalog colours with dark variants.

#### 3. Accessibility: text size and screen readers

Set the phone to its largest text size: nothing should be cut off. Turn on the screen reader: every button should say what it does.

**Android:** **TalkBack** reads `contentDescription`, so icon buttons need one. Use `sp` for text so it scales.

**iOS:** **VoiceOver** reads `.accessibilityLabel(…)`. Dynamic Type works automatically with system text styles.

#### 4. Touch targets and contrast

Check that tappable things are at least 48 dp / 44 pt and that text contrasts with its background.

**Android:** Google's **Accessibility Scanner** app checks a running screen and suggests fixes.

**iOS:** Xcode's **Accessibility Inspector** runs an audit on the simulator.

**Questions students ask**

- **Is accessibility really needed for a student project?** Yes. It's quick with labels and theme colours, and it's how real apps are judged.

### Fri, 26 Mar · Icon, name, versions and README

*Week 11 · Friday*

> **Holiday:** Good Friday. Suggested make-up: Sat 27 Mar, after the Holi make-up.

**Topics today**

1. App icon
2. App name and version numbers
3. The final README
4. Final release check

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show 3 app icons on a home screen. “Which one would you tap?” |
| 0:05 | Explain + show | App icons on both platforms, then names and version numbers. |
| 0:25 | Students do | Teams create their icon and set the name and versions. |
| 0:40 | Explain + show | The final README, then the release check routine. |
| 0:55 | Lab | Teams do the release check on a fresh phone and finish the README. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> The icon, the name and the README are your app's **shop front**. They're what someone sees before they ever open it.

**Topic notes**

#### 1. App icon

The icon is the first thing people see on their home screen.

**Android:** File → New → **Image Asset** creates **adaptive icons** (a foreground and a background layer that each phone shapes as a circle, square or squircle), plus a monochrome version for themed icons.

**iOS:** One 1024 × 1024 image in `Assets.xcassets` → AppIcon. Recent Xcode versions can also take dark and tinted variants.

#### 2. App name and version numbers

Keep the display name short (about 12 characters) so it isn't cut off. Every release needs a higher version number than the last.

**Android:** `android:label` in the manifest; `versionCode` (a whole number that must go up) and `versionName` (shown to users, e.g. 1.0.1) in `build.gradle.kts`.

**iOS:** Display Name in the target; **Version** (1.0.1) and **Build** (must go up for each upload).

#### 3. The final README

Name and one-line description, screenshots, the **install link** (APK release, Firebase invite or TestFlight), features, tech stack, how to run it (including setting up your own Supabase keys), team members and what each built, an AI usage summary, and known issues. Employers reach this page from the certificate.

#### 4. Final release check

Build a fresh release, install it on a phone that has never had the app, and go through the demo path: sign up, main feature, create something, see it appear, log out and back in. If anything fails, it goes on Monday's fix list.

**Questions students ask**

- **What if we have no designer for the icon?** A simple shape and one letter on a solid colour works. Image Asset Studio makes it in minutes.

**Homework · checkpoint:** An installable release build (APK link, Firebase invite or TestFlight link) working on a phone that isn't the developer's, the security checklist completed, the polish list ticked off, and the final README.

## Week 12 — Demo day

*29 Mar – 2 Apr 2027.* **Goal:** Rehearsals, fixes and the live project assessment in Goa.

### Mon, 29 Mar · Demo format + rehearsal 1

*Week 12 · Monday*

**Topics today**

1. The five parts
2. The live demo
3. Rehearsal 1
4. Writing the fix list

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the assessment checklist. “Which part worries you most?” |
| 0:05 | Explain + show | The five parts and the live-demo setup, including mirroring the phone. |
| 0:25 | Students do | Two teams rehearse in full; the others take notes. |
| 0:40 | Explain + show | Feedback from the notes, then how to write the fix list. |
| 0:55 | Lab | Remaining teams rehearse in breakout rooms. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the examiner drill. |

**Say it like this**

> **Demo day isn't a test of memory; it's a test of ownership.** If you understand your code, the questions are easy.

**Topic notes**

#### 1. The five parts

Ten minutes per team, in five parts that map exactly to the assessment: **works** (live demo), **understands** (explain and change code), **AI used well** (AI-LOG highlights), **security and hosting** (the checklist), and **teamwork** (Git history). Time each part in rehearsal, because running over in one steals from another.

#### 2. The live demo

Demo the **installed release build** on a real phone (mirrored to the projector), not a debug build from the laptop. Script the path: log in → main feature → create something → show it appear. Have a test account ready, data pre-loaded, and notifications off.

**Android:** Mirror an Android phone with `scrcpy` or Android Studio's device mirroring.

**iOS:** Mirror an iPhone with QuickTime Player (New Movie Recording → choose the iPhone) or AirPlay.

#### 3. Rehearsal 1

Two teams rehearse in full while the others watch with the assessment checklist and note one strength and one gap for each. Then the rest rehearse in breakout rooms with co-mentors.

#### 4. Writing the fix list

After rehearsal, each team writes down everything that went wrong or ran long. Don't fix anything yet. Wednesday is for sorting and fixing.

**Questions students ask**

- **Can we demo on the emulator?** Use a real phone if at all possible. The assessment checks that the app runs as users would get it.

### Tue, 30 Mar · The examiner drill

*Week 12 · Tuesday*

**Topics today**

1. Locate → explain → predict → change → run
2. Rotate who answers
3. Questions examiners like
4. Pairing with the author

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Mentor plays examiner on one volunteer team, live, for 3 minutes. |
| 0:05 | Explain + show | The answer method, then the list of common questions. |
| 0:25 | Students do | Teams drill each other in pairs of teams: random file, random line. |
| 0:40 | Explain + show | Rotating who answers, then pairing weak spots with authors. |
| 0:55 | Lab | Second round of drills with roles rotated. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the fix list. |

**Say it like this**

> Say what you're looking for **out loud**. Even while you search, the examiner hears that you know your way around.

**Topic notes**

#### 1. Locate → explain → predict → change → run

The mentor picks a file and a line: “What does this do?”, “What breaks if I delete it?”, “Change the GST to 12%.” Answer in order: **locate** (say where you're looking), **explain** (in plain words), **predict** (what will happen), **change** (one edit), **run** (show the result).

*Say:* “I'm in CartViewModel… this line adds 5% GST… if I make it 12%, the total should go up… let's run it.”

#### 2. Rotate who answers

Every member must handle questions about the code **they** wrote, and say something sensible about the rest. Rotate who answers, so nobody relies on the strongest teammate.

#### 3. Questions examiners like

Expect: “Where does this screen get its data?” “What happens with no internet?” “Why is this a val?” “What stops another user seeing these orders?” “Which part did the AI write, and what did you change?” “What happens if I rotate the phone?” Practise each one out loud.

#### 4. Pairing with the author

If a member can't explain some code, pair them with its author for 20 minutes of reading it line by line, using the Week 2 tracing habit. Then swap roles and try the drill again.

**Questions students ask**

- **What if I freeze?** Say where you'd look, find the line, and predict before you run. It's fine to take a moment.

### Wed, 31 Mar · Fix list

*Week 12 · Wednesday*

**Topics today**

1. Must, should, won't
2. Fix on branches, as usual
3. A test for every fix
4. Code freeze

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Each team reads out its top 3 issues from Monday. |
| 0:05 | Explain + show | Must / should / won't, and fixing on branches. |
| 0:25 | Students do | Teams sort their list and assign fixes. |
| 0:40 | Explain + show | A test for every fix, and the code-freeze rule. |
| 0:55 | Lab | Fix time. Mentor rounds. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: rehearsal 2. |

**Say it like this**

> This week, **finishing beats adding**. Every new feature now is a new way for the demo to break.

**Topic notes**

#### 1. Must, should, won't

Sort Monday's notes into three groups. **Must fix:** crashes, a broken demo path, security gaps. **Should fix:** confusing UI. **Won't fix:** new features, because it's too late for them. Fix only the first group first.

#### 2. Fix on branches, as usual

Even in the last week, every fix goes on a branch with a PR and a review. Rushed direct pushes to main are how demo-day crashes happen.

#### 3. A test for every fix

For each bug fixed, add a test that would have caught it, where possible. It proves the fix works and stops the bug returning in the last-minute changes.

#### 4. Code freeze

From Thursday evening, **main is frozen**: no new features, only fixes for anything that breaks the demo, each one approved by the whole team. Build the final release from the frozen main.

**Questions students ask**

- **Can we add one small feature?** Only if every must-fix is done and the whole team agrees. Usually the answer is no.

### Thu, 1 Apr · Rehearsal 2 + backups

*Week 12 · Thursday*

**Topics today**

1. Full timed rehearsal
2. AI-LOG highlights
3. Links that last a year
4. Backup plan

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “What will you do if the Wi-Fi drops mid-demo?” Collect plans. |
| 0:05 | Explain + show | Full timed rehearsals, two teams in the main room. |
| 0:25 | Students do | Remaining teams rehearse in breakout rooms with co-mentors. |
| 0:40 | Explain + show | AI-LOG highlights, durable links and the backup plan. |
| 0:55 | Lab | Teams record their backup video and check every link. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the final dry run. |

**Say it like this**

> A backup plan isn't pessimism. It's what lets you stay calm when something goes wrong in front of an audience.

**Topic notes**

#### 1. Full timed rehearsal

Every team rehearses the full 10 minutes with a timer, on the release build and a real phone, with members rotated from Monday. The mentor plays examiner with fresh questions.

#### 2. AI-LOG highlights

Pick two entries where AI genuinely helped, and two where you caught its mistakes (a deprecated API, a wrong boundary, an unsafe fix). Show the AI's original code and your fix in the diff. Honesty about its mistakes scores better than claiming the AI was perfect.

#### 3. Links that last a year

The certificate links to the app and the repo for a year. Check: the repo is public (or the parts you choose), the APK is attached to a GitHub Release, and the README explains how to install it. For iOS, note that TestFlight builds expire after 90 days, so the repo is the lasting record. Supabase free projects pause when inactive, so note in the README how to restore them.

#### 4. Backup plan

Venue Wi-Fi can fail. Have a phone hotspot, the app installed and logged in on two phones, a screen recording of the full demo path, and the repo open locally. If the live demo fails, play the recording and explain the code from the repo.

**Questions students ask**

- **What if our Supabase project pauses before demo day?** Open the dashboard and restore it, then test the app. Do this on demo morning too.

### Fri, 2 Apr · Final dry run + certificate + logistics

*Week 12 · Friday*

**Topics today**

1. The final dry run
2. The certificate page
3. Privacy and consent
4. Logistics for Goa

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “In one sentence: what does your app do?” Each team answers. |
| 0:05 | Explain + show | The certificate page, privacy choices and parental consent. |
| 0:25 | Students do | Students fill in their certificate details and consent forms. |
| 0:40 | Explain + show | Logistics: running order, devices, cables, backups. |
| 0:55 | Lab | Final timed dry run for each team. |
| 1:10 | Recap + doubts | Recap. Last doubts. See you at demo day. |

**Say it like this**

> Your certificate link works like a **mini resume**: anyone can open it and see your app and your code. Make sure both still work next year.

**Topic notes**

#### 1. The final dry run

A full timed run exactly as on the day: installed release build, real phone, mirroring, test account, the order of speakers. Note anything that behaves differently from rehearsal and fix it only if it's a must-fix.

#### 2. The certificate page

Each graduate gets a public page with their name, certificate ID, QR code, issue and validity dates (valid for one year), the skills covered, the project with links to the app and its GitHub code, and a comment from the mentor. After a year the page stays live and shows that its validity has expired.

#### 3. Privacy and consent

Students choose what appears publicly. For under-18s, a parent's consent is collected before the profile is published, because India's DPDP Act requires verifiable parental consent for children's personal data. Collect the forms today.

#### 4. Logistics for Goa

Running order and timings, arrival time, charged phones and laptops with chargers and cables, the hotspot backup, mirroring tested on the venue projector if possible, who presents which part, seating for parents and guests, and the community showcase after the assessments.

**Questions students ask**

- **Do I have to make my profile public?** No. You choose what appears. Under-18s need a parent's consent before anything is published.

---

Demo day: **Sat 3 Apr 2027** in Goa. See the [README](README.md#demo-day) for the format.
