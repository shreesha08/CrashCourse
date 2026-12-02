# Code + AI Crash Course — Mobile Track (Android + iOS)

A day-by-day teaching plan for the 12-week **Code + AI Crash Course** (Program Overview, 28 Nov 2026), taught through mobile apps. Every topic is explained for **Android** (Kotlin, Jetpack Compose, Android Studio) and **iOS** (Swift, SwiftUI, Xcode).

**Best way to read it:** open [`course-site.html`](course-site.html) in a browser. It has the same content as the Markdown files, plus a clickable calendar, search, an Android/iOS switch for the code samples and a "Prepared" checkbox for each day. It works offline.

| File | What's in it |
|---|---|
| [`course-site.html`](course-site.html) | The full plan as one page: calendar, 60 class days, topic notes, how to present a class, setup and glossary |
| [Month 1 — Foundations](Month-1-Foundations.md) | Weeks 1–4: Design, Pseudo programming, Hosting, Security. **No AI.** |
| [Month 2 — Build with AI](Month-2-Build-with-AI.md) | Weeks 5–8: AI as a pair programmer, Checking AI code, Building features, Understanding projects |
| [Month 3 — Real project](Month-3-Real-Project.md) | Weeks 9–12: Backend basics, Build sprints 1 and 2, Demo day |

---

## At a glance

| | |
|---|---|
| Pilot batch | Mon 11 Jan – Sat 3 Apr 2027 |
| Schedule | Mon–Fri, **1 h 20 min** live online, 60 class days |
| In person (Goa) | Orientation Sat 9 Jan · Demo day Sat 3 Apr |
| Students | 20–25, age 16+, no prior coding |
| Platforms | Every student builds on Android; students with a Mac can also build on iOS |
| Doubts | Last 10 minutes of every class, plus the WhatsApp group (no separate doubt session) |
| Assessment | Live project demo and code walkthrough, no MCQ exam |

Each day in the Month files has:
- **Topics today**: four topics per class.
- **Run sheet**: the 80 minutes, block by block.
- **Say it like this**: an analogy and talk track to open with.
- **Topic notes**: each topic explained end to end, with what it is, then how it works on Android and on iOS.
- **Show on screen**: the Kotlin and Swift code for the day, where there is any.
- **Questions students ask**, with answers.
- **Homework · checkpoint** on Fridays.

---

## Calendar

Each title links to that day's plan.

| Week | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| **1. Design** | 11 Jan<br>[How an app gets planned](Month-1-Foundations.md#mon-11-jan--how-an-app-gets-planned) | 12 Jan<br>[Design systems: Material 3 and Apple HIG](Month-1-Foundations.md#tue-12-jan--design-systems-material-3-and-apple-hig) | 13 Jan<br>[Screens, fingers and safe areas](Month-1-Foundations.md#wed-13-jan--screens-fingers-and-safe-areas) | 14 Jan<br>[Design → code: boxes in Compose and SwiftUI](Month-1-Foundations.md#thu-14-jan--design--code-boxes-in-compose-and-swiftui) | 15 Jan<br>[Read a real screen + Week 1 checkpoint](Month-1-Foundations.md#fri-15-jan--read-a-real-screen--week-1-checkpoint) |
| **2. Pseudo programming** | 18 Jan<br>[Algorithms and flowcharts](Month-1-Foundations.md#mon-18-jan--algorithms-and-flowcharts) | 19 Jan<br>[Variables and kinds of data](Month-1-Foundations.md#tue-19-jan--variables-and-kinds-of-data) | 20 Jan<br>[Conditions and the boundary bug](Month-1-Foundations.md#wed-20-jan--conditions-and-the-boundary-bug) | 21 Jan<br>[Loops and trace tables](Month-1-Foundations.md#thu-21-jan--loops-and-trace-tables) | 22 Jan<br>[Functions + the bridge to apps](Month-1-Foundations.md#fri-22-jan--functions--the-bridge-to-apps) |
| **3. Hosting** | 25 Jan<br>[How the internet finds your app](Month-1-Foundations.md#mon-25-jan--how-the-internet-finds-your-app) | 26 Jan · holiday<br>[APIs, JSON and the backend](Month-1-Foundations.md#tue-26-jan--apis-json-and-the-backend) | 27 Jan<br>[Git by hand](Month-1-Foundations.md#wed-27-jan--git-by-hand) | 28 Jan<br>[GitHub, CI and reading a workflow](Month-1-Foundations.md#thu-28-jan--github-ci-and-reading-a-workflow) | 29 Jan<br>[Build, sign, ship: how an app goes live](Month-1-Foundations.md#fri-29-jan--build-sign-ship-how-an-app-goes-live) |
| **4. Security** | 1 Feb<br>[Passwords, hashing and tokens](Month-1-Foundations.md#mon-1-feb--passwords-hashing-and-tokens) | 2 Feb<br>[Storing secrets on the phone](Month-1-Foundations.md#tue-2-feb--storing-secrets-on-the-phone) | 3 Feb<br>[HTTPS and data on the move](Month-1-Foundations.md#wed-3-feb--https-and-data-on-the-move) | 4 Feb<br>[Anything in the app is public](Month-1-Foundations.md#thu-4-feb--anything-in-the-app-is-public) | 5 Feb<br>[MASVS + the spot-the-unsafe-code gate](Month-1-Foundations.md#fri-5-feb--masvs--the-spot-the-unsafe-code-gate) |
| **5. AI as a pair programmer** | 8 Feb<br>[How AI coding tools work](Month-2-Build-with-AI.md#mon-8-feb--how-ai-coding-tools-work) | 9 Feb<br>[Your AI tools: Gemini in Android Studio and Xcode](Month-2-Build-with-AI.md#tue-9-feb--your-ai-tools-gemini-in-android-studio-and-xcode) | 10 Feb<br>[Prompting for code](Month-2-Build-with-AI.md#wed-10-feb--prompting-for-code) | 11 Feb<br>[Lab: pseudocode → working programs](Month-2-Build-with-AI.md#thu-11-feb--lab-pseudocode--working-programs) | 12 Feb<br>[AI-LOG and review day](Month-2-Build-with-AI.md#fri-12-feb--ai-log-and-review-day) |
| **6. Checking AI code** | 15 Feb<br>[Unit tests](Month-2-Build-with-AI.md#mon-15-feb--unit-tests) | 16 Feb<br>[UI tests and red → green](Month-2-Build-with-AI.md#tue-16-feb--ui-tests-and-red--green) | 17 Feb<br>[Reading errors and logs](Month-2-Build-with-AI.md#wed-17-feb--reading-errors-and-logs) | 18 Feb<br>[The debugger](Month-2-Build-with-AI.md#thu-18-feb--the-debugger) | 19 Feb<br>[Bug hunt on AI-written code](Month-2-Build-with-AI.md#fri-19-feb--bug-hunt-on-ai-written-code) |
| **7. Building features with AI** | 22 Feb<br>[State and events](Month-2-Build-with-AI.md#mon-22-feb--state-and-events) | 23 Feb<br>[Screens and navigation](Month-2-Build-with-AI.md#tue-23-feb--screens-and-navigation) | 24 Feb<br>[Talking to an API](Month-2-Build-with-AI.md#wed-24-feb--talking-to-an-api) | 25 Feb<br>[ViewModels and loading/error states](Month-2-Build-with-AI.md#thu-25-feb--viewmodels-and-loadingerror-states) | 26 Feb<br>[Real-world edges + finish the app](Month-2-Build-with-AI.md#fri-26-feb--real-world-edges--finish-the-app) |
| **8. Understanding projects** | 1 Mar<br>[Project anatomy](Month-2-Build-with-AI.md#mon-1-mar--project-anatomy) | 2 Mar<br>[Entry points and following a tap](Month-2-Build-with-AI.md#tue-2-mar--entry-points-and-following-a-tap) | 3 Mar<br>[Architecture layers](Month-2-Build-with-AI.md#wed-3-mar--architecture-layers) | 4 Mar<br>[Changing code safely](Month-2-Build-with-AI.md#thu-4-mar--changing-code-safely) | 5 Mar<br>[Documenting + the live code review](Month-2-Build-with-AI.md#fri-5-mar--documenting--the-live-code-review) |
| **9. Backend basics** | 8 Mar<br>[Teams and project choice](Month-3-Real-Project.md#mon-8-mar--teams-and-project-choice) | 9 Mar<br>[Data design](Month-3-Real-Project.md#tue-9-mar--data-design) | 10 Mar · holiday<br>[Supabase and Row Level Security](Month-3-Real-Project.md#wed-10-mar--supabase-and-row-level-security) | 11 Mar<br>[Connect the app](Month-3-Real-Project.md#thu-11-mar--connect-the-app) | 12 Mar<br>[Login + the A/B security test](Month-3-Real-Project.md#fri-12-mar--login--the-ab-security-test) |
| **10. Build sprint 1** | 15 Mar<br>[Sprint planning](Month-3-Real-Project.md#mon-15-mar--sprint-planning) | 16 Mar<br>[Pull requests and reviews](Month-3-Real-Project.md#tue-16-mar--pull-requests-and-reviews) | 17 Mar<br>[Build day + merge conflicts](Month-3-Real-Project.md#wed-17-mar--build-day--merge-conflicts) | 18 Mar<br>[Build day: mentor rounds](Month-3-Real-Project.md#thu-18-mar--build-day-mentor-rounds) | 19 Mar<br>[Review day + sprint demo](Month-3-Real-Project.md#fri-19-mar--review-day--sprint-demo) |
| **11. Build sprint 2** | 22 Mar · holiday<br>[Ship the Android app](Month-3-Real-Project.md#mon-22-mar--ship-the-android-app) | 23 Mar<br>[Ship the iOS app (and how stores work)](Month-3-Real-Project.md#tue-23-mar--ship-the-ios-app-and-how-stores-work) | 24 Mar<br>[Security checklist on your own app](Month-3-Real-Project.md#wed-24-mar--security-checklist-on-your-own-app) | 25 Mar<br>[Polish: states, dark mode, accessibility](Month-3-Real-Project.md#thu-25-mar--polish-states-dark-mode-accessibility) | 26 Mar · holiday<br>[Icon, name, versions and README](Month-3-Real-Project.md#fri-26-mar--icon-name-versions-and-readme) |
| **12. Demo day** | 29 Mar<br>[Demo format + rehearsal 1](Month-3-Real-Project.md#mon-29-mar--demo-format--rehearsal-1) | 30 Mar<br>[The examiner drill](Month-3-Real-Project.md#tue-30-mar--the-examiner-drill) | 31 Mar<br>[Fix list](Month-3-Real-Project.md#wed-31-mar--fix-list) | 1 Apr<br>[Rehearsal 2 + backups](Month-3-Real-Project.md#thu-1-apr--rehearsal-2--backups) | 2 Apr<br>[Final dry run + certificate + logistics](Month-3-Real-Project.md#fri-2-apr--final-dry-run--certificate--logistics) |

### Holidays

Four class days are Goa public holidays. Confirm the make-up dates with students the week before.

| Holiday | Class affected | Suggested make-up |
|---|---|---|
| Republic Day, Tue 26 Jan | Week 3 · APIs, JSON and the backend | Sat 30 Jan |
| Id-ul-Fitr, Wed 10 Mar (can move a day with the moon sighting) | Week 9 · Supabase and Row Level Security | Sat 13 Mar |
| Holi, Mon 22 Mar | Week 11 · Ship the Android app | Sat 27 Mar |
| Good Friday, Fri 26 Mar | Week 11 · Icon, name, versions and README | Sat 27 Mar, after the Holi make-up |

---

## The shape of every class

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook (5 min) | A question, a real app, or a puzzle. No theory yet. |
| 0:05 | Explain + show (20 min) | Analogy → the real term → Android code → iOS code. |
| 0:25 | Students do (15 min) | Predict, change, observe. |
| 0:40 | Explain + show (15 min) | The second idea, built on the first. Everyone stands and stretches for 30 seconds. |
| 0:55 | Lab (15 min) | A bigger task, in pairs where possible. |
| 1:10 | Recap + doubts (10 min) | 3 takeaways, homework, then open doubts. |

Monday starts the week's theme and Friday closes it with a checkpoint or homework.

**Teaching two platforms at once:** explain the idea once, with no code. Then show it fully on Android, which most students' laptops run. Then show iOS in 2–3 minutes as "same idea, different spelling". Keep a running "same idea" table on screen:

| Idea | Android | iOS |
|---|---|---|
| Vertical layout | `Column` | `VStack` |
| Constant | `val` | `let` |
| Screen state | `remember { mutableStateOf(…) }` | `@State` |
| Screen's brain | `ViewModel` + `StateFlow` | `@Observable` class |
| Logs | Logcat | Xcode console |

The full presenting guide is in `course-site.html` → **How to present**. It covers prep routines, live coding, engagement, handling doubts, voice and nerves, and word-for-word opening scripts.

---

## Setup

Check all of this at the Goa orientation, so Day 1 doesn't start with install problems.

**Android (every student)**
- Any laptop: Windows, macOS or Linux. 8 GB RAM works; 16 GB is much smoother.
- Android Studio (latest stable), which includes Kotlin, the Android SDK and the emulator.
- An Android phone with USB debugging is faster than the emulator on 8 GB laptops.
- Kotlin Playground (play.kotlinlang.org) runs Kotlin in the browser for Weeks 1–2.

**iOS (Mac owners)**
- A Mac (Apple silicon recommended). Xcode runs only on macOS.
- Xcode 26 or later. Xcode 27 is current.
- TestFlight needs the paid Apple Developer Program, so add students to one academy team account.

**Both**
- A GitHub account. Students can apply to GitHub Education for free Copilot.
- Git installed.
- Join the batch's GitHub organisation and the WhatsApp group.
- From Week 5: an `AI-LOG.md` in every repo.

**AI tools (from Week 5):** Gemini in Android Studio (chat, Agent Mode, prompt library) and Xcode's coding intelligence (ChatGPT built in, Claude and others by sign-in; Xcode 27 adds agents). Use one tool per platform for the whole batch, so mentors see what students see.

---

## How the 12 weeks build to demo day

| Assessment check | Where it's built |
|---|---|
| The project works | Week 3 (how apps ship) → Week 11 (signed release build, installable link) |
| The student understands the code | Weeks 1–2 (reading and tracing) → Week 8 (live code review) → Week 12 (examiner drill) |
| AI was used well | Weeks 5–6: the `AI-LOG.md` every student keeps from Week 5 |
| Basic security and hosting | Week 4 (spot unsafe code) → Week 9 (Row Level Security) → Week 11 (security checklist) |
| Teamwork | Week 10: issues, branches, pull requests and reviews in Git history |

## Demo day

Sat 3 Apr 2027, in Goa. Each team gets 10 minutes:

| Minutes | What the team does | Assessment check |
|---|---|---|
| 0–3 | Live demo of the installed release build on a real phone | The project works |
| 3–6 | Explain code the mentor picks, then make a small change live | Understands the code |
| 6–8 | AI-LOG highlights: 2 helps, 2 mistakes caught | AI was used well |
| 8–9 | Security checklist: RLS, no secrets, HTTPS, permissions | Security and hosting |
| 9–10 | Git history and pull-request reviews | Teamwork |

**Live links for the certificate:**
- **Android:** a signed APK in a GitHub Release, which is free and permanent. Firebase App Distribution and Play Console internal testing also work.
- **iOS:** a TestFlight public link. TestFlight builds expire after 90 days, so the GitHub repo is the lasting record.

New personal Google Play accounts need 12 testers for 14 days before they can publish publicly. That's why students don't release to the Play Store during the course.

---

## Sources

Checked 1–2 Dec 2026. Tools and dates change, so check them again before 11 Jan 2027.

- Goa holidays 2027: https://www.calendarlabs.com/goa-state-holidays-2027/
- Android Studio Agent Mode: https://android-developers.googleblog.com/2025/07/android-studio-narwhal-feature-drop-stable-agent-mode.html
- Gemini in Android Studio: https://developer.android.com/studio/gemini/features
- `EncryptedSharedPreferences` deprecation: https://developer.android.com/jetpack/androidx/releases/security
- Google Play testing requirement: https://support.google.com/googleplay/android-developer/answer/14151465
- Supabase Kotlin quickstart: https://supabase.com/docs/guides/getting-started/quickstarts/kotlin
- Supabase iOS quickstart: https://supabase.com/docs/guides/getting-started/quickstarts/ios-swiftui
- Xcode 27 / WWDC26: https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/
- Swift Testing: https://developer.apple.com/xcode/swift-testing
- OWASP MASVS: https://mas.owasp.org/MASVS/
- Open Trivia DB: https://opentdb.com/api_config.php
