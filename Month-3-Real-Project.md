# Month 3 — Real project (Weeks 9–12)

> *Month 3 is a real team project, finished and hosted live.* Teams of 3–4 build one app together, put it online, and demo it in Goa on **3 April 2027**.

**Project ideas that fit 4 weeks** (each needs login + saved data + one list screen + one detail/edit screen):
- College canteen pre-order (menu, cart, order status)
- Lost & found board for a campus
- Bus/route timetable for a Goa town with favourites
- Study-group finder (subjects, times, join a group)
- Event check-in with a QR code

**Recommended stack:** SwiftUI or Flutter for the app, and **Supabase** for the backend. Supabase gives you a Postgres database, login and security rules without running your own server, and has official Flutter and Swift SDKs. Firebase is a fine alternative if a mentor already knows it. Pick one for the whole batch.

---

## Week 9 — Backend basics: servers, databases, APIs. Teams formed, project chosen

**Goal:** a project plan and a working backend skeleton.

### Explain it like this
> **The app is the restaurant's menu and waiter; the backend is the kitchen and the storeroom.**
> The customer (user) only sees the menu (the app). When they order, the waiter (an **API call**) carries the order to the kitchen (the **server**), which gets ingredients from the storeroom (the **database**) and sends the dish back. The customer never walks into the kitchen.
>
> - **Database** = a set of tables, like spreadsheets. Each row is one thing (one order) and each column is one detail (item, price, time).
> - **API** = the list of things the kitchen agrees to do ("give me the menu", "place an order"). The app can only ask for things on that list.
> - **Why not keep everything on the phone?** Because your friend's phone needs to see the order you placed. Shared data has to live somewhere everyone can reach.

**Talk track (5 min):** "Until now every app we built forgot everything when you closed it, or kept it on one phone. This week the data moves to a shared place on the internet, so any phone can see it. Supabase gives us three things: a database to store rows, a login system so we know *who* is asking, and rules that decide who can read or change which rows. The app talks to it over HTTPS, the same as the quiz API in Week 7."

**Questions students ask:**
- *"Is Supabase the server?"* Yes. It's a server someone else runs for us. We still design the tables and the rules.
- *"Why did the quickstart say the key is OK to put in the app?"* The publishable (anon) key only identifies *which project* you're talking to. The **rules** decide what that key can do, much like a building's address being public while the locks on the doors are not. The *secret/service-role* key is the master key and must never go in the app (Week 4).
- *"What's the difference between a table and a list in my app?"* The table is the permanent copy on the server. The list in your app is a copy you fetched to show on screen.

### Session plan

| Session | Content |
|---|---|
| 1 | Teams formed, project chosen. Each team writes a 1-page plan: problem, users, 4–6 screens (sketched, Week 1 style), and the **data**: which tables, which columns. |
| 2 | Supabase setup: create the project, create the tables, turn on **Row Level Security**, write the first policy. Mentor live-demos, then teams repeat. |
| 3 | App ↔ backend: connect the app, show the list from the database on screen, and log in with email. That's the "working skeleton". |

### The skeleton, step by step

**1. Table + security rule (SQL editor in Supabase)**
```sql
create table orders (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id),
  item text not null,
  quantity int not null check (quantity > 0),
  created_at timestamptz default now()
);

alter table orders enable row level security;          -- lock the table

create policy "users manage their own orders"          -- then open one door
  on orders for all
  using (auth.uid() = user_id)                         -- can only SEE own rows
  with check (auth.uid() = user_id);                   -- can only WRITE own rows
```
*How to explain it:* "`enable row level security` locks every door. The policy then opens exactly one: you can see and change a row only if your login ID matches that row's `user_id`. Without the policy, nobody can read anything. Without RLS, everybody can read everything."

**2a. Flutter: connect and read**
```dart
// main.dart
await Supabase.initialize(
  url: 'https://YOUR-PROJECT.supabase.co',
  anonKey: 'YOUR-PUBLISHABLE-KEY',   // public by design; the RLS rules protect the data
);

// anywhere in the app
final orders = await Supabase.instance.client
    .from('orders')
    .select()
    .order('created_at', ascending: false);
```

**2b. iOS: connect and read** (add the package via File → Add Package Dependencies → `https://github.com/supabase/supabase-swift`)
```swift
let supabase = SupabaseClient(
    supabaseURL: URL(string: "https://YOUR-PROJECT.supabase.co")!,
    supabaseKey: "YOUR-PUBLISHABLE-KEY"
)

struct Order: Decodable, Identifiable {
    let id: UUID
    let item: String
    let quantity: Int
}

let orders: [Order] = try await supabase
    .from("orders")
    .select()
    .order("created_at", ascending: false)
    .execute()
    .value
```

*How to explain it:* "Read it like a sentence: *from* the orders table, *select* everything, *order* newest first. It's the same idea as the Week 7 quiz API call, except this time the data is ours and we decide who can see it."

**3. Prove the security works (do this live, it's memorable):** log in as user A and add an order. Log in as user B and the list is empty. Then turn RLS off for 10 seconds and user B suddenly sees A's order. Turn it back on.

### Assignment and checkpoint
Each team submits: the 1-page plan, a table diagram, a GitHub repo with the skeleton (login + one list read from Supabase), and a short video showing the A/B security test.

---

## Week 10 — Build sprint 1: teamwork with Git, branches, peer code reviews

**Goal:** core features working.

### Explain it like this
> **Branches are photocopies of the project that each person can scribble on safely.**
> `main` is the master copy that always works. Each person makes a copy (a **branch**) to try a feature. When it's done, they ask the team to check it (a **pull request**). If the team approves, the changes are copied back into master (a **merge**).
>
> A **merge conflict** is two people changing the same line on their copies. Git can't guess who is right, so it asks you to choose.

**Talk track:** "Up to now you've worked alone. This week four people change one project at once. Git branches and pull requests are how professional teams do that without breaking each other's work. The rule is: **nobody pushes straight to main.** Everything goes through a pull request, and someone else on your team reads it using the Week 8 checklist."

**Questions students ask:**
- *"Why can't we all just work on main?"* Because one broken push breaks the app for all four of you, right before a deadline.
- *"What should a commit message say?"* What changed and why, e.g. "Add cart total with GST" rather than "update".
- *"The AI wrote it, so do I still need a review?"* Yes, *especially* then. The reviewer checks it against the AI-LOG.

### Session plan

| Session | Content |
|---|---|
| 1 | Sprint planning: split the plan into tasks (GitHub Issues), one owner each. Live demo: branch → commit → push → pull request → review → merge. |
| 2 | Build time with mentor rounds. A merge conflict is created on purpose and resolved together. |
| 3 | Review session: every open PR gets reviewed in class. Sprint demo: what works today? |

### The team workflow
```bash
git switch -c feature/cart-total      # 1. make your branch
# ... write code, with AI help, logged in AI-LOG.md ...
git add -A && git commit -m "Add cart total with 5% GST"
git push -u origin feature/cart-total # 2. share it
# 3. open a Pull Request on GitHub → a teammate reviews → merge
git switch main && git pull           # 4. everyone updates their copy
```

### Platform-specific team pain (warn teams on day 1)
- **iOS:** the Xcode project file (`project.pbxproj`) is a classic source of merge conflicts when two people add files. Mitigations: use folders rather than groups (Xcode 16+ keeps folders in sync automatically), have one person add new files at a time, and pull often. Add `xcuserdata/` and `DerivedData/` to `.gitignore`.
- **Flutter:** commit `pubspec.lock` (it's an app, so everyone needs the same package versions). Ignore `build/` and `.dart_tool/`. Only one person changes `pubspec.yaml` per PR.

### Assignment and checkpoint
Core features merged to `main`, with **every member having merged PRs and at least 2 reviews given**. The mentor reads the Git history, because this is the *Teamwork* assessment check: *"Git history and peer reviews show each member's share of the work."*

---

## Week 11 — Build sprint 2: full hosting, security checks, polish

**Goal:** the full app live online.

### Explain it like this
> **Hosting is moving your app from your laptop to a shop window.** On your laptop only you can use it. Hosted, anyone with the link can.
>
> - **Flutter:** `flutter build web` turns the app into a website (files a browser can run). We upload those files to Firebase Hosting or Netlify and get a URL. With GitHub Actions, *every merge to main re-uploads automatically.* That's the Week 3 diagram, now done by you.
> - **iOS:** the "shop window" is **TestFlight**. Apple checks the build, then anyone with the public link can install it on their iPhone.
>
> The **security check** is a final inspection before opening the shop: are the doors locked (RLS), are there keys lying around (secrets in code), and is everything going over HTTPS?

**Talk track:** "The certificate links to your live app, so this is the week it has to be real. We'll do three things. First, put it online. Second, run the security checklist from Week 4 on your own code, because you're now the person who has to find the unsafe lines. Third, polish: what does your app show when the list is empty, or the internet is off?"

**Questions students ask:**
- *"Why does the Flutter web app need a separate deploy if the code is on GitHub?"* GitHub stores the *source code*. Hosting serves the *built* app. The GitHub Action is the robot that builds and delivers it each time.
- *"Can people steal our Supabase key from the website?"* They can see the publishable key, and that's expected. Your RLS rules are why that's harmless, which is exactly what the Week 9 A/B test proved.
- *"Why does TestFlight take time?"* Apple processes every build and reviews the first external test build before strangers can install it. Start the iOS upload **on day 1 of this week**, not the night before.

### Hosting, step by step

**Flutter → web URL**
1. `firebase init hosting:github` (or create a Netlify site) and set the public directory to `build/web`
2. This generates the GitHub Actions workflow you read in Week 3. Add `flutter test` before the build step, so broken code never goes live.
3. Merge to `main`, watch the Actions tab go green, and open the URL.
4. Optional: an Android APK as a GitHub Release so phones can install it.

**iOS → TestFlight public link**
1. Set the version/build number, then Product → Archive → upload to App Store Connect (or use Xcode Cloud on push to main)
2. TestFlight → External Testing → create a group → **enable the public link**
3. Submit for Beta App Review (needed once for external testers)
4. The public link goes on the certificate as the "live app"

### Security checklist (the assessment check *"Basic security and hosting"*)
Each team fills this in and **explains each answer out loud** in Week 12:

| Check | How to verify | MASVS |
|---|---|---|
| RLS on for every table | Supabase dashboard; repeat the A/B test | AUTH |
| No secret/service keys in the repo | Search the repo for `service_role`, `secret`, `sk_` | STORAGE / CODE |
| Only HTTPS URLs | Search for `http://`; iOS has no `NSAllowsArbitraryLoads` | NETWORK |
| No passwords stored on device | Login handled by Supabase Auth; session token in secure storage | STORAGE / AUTH |
| No secrets in logs | Search for `print(` / `debugPrint(` near token/password | CODE / PRIVACY |
| Only the permissions you need | Info.plist usage strings / Android manifest: each one justified | PRIVACY |
| Input validated | Empty or negative quantity rejected (the database `check` + UI) | CODE |

### Polish list
- Empty state ("No orders yet"), loading state, error state with retry
- Dark mode (the semantic colours from Week 1 pay off here)
- Accessibility: Dynamic Type / text scaling, VoiceOver / TalkBack labels on icon buttons
- App icon + name; README with screenshots, the live link and how to run it

### Assignment and checkpoint
Live URL or TestFlight link working **from a phone that isn't the developer's**, the security checklist completed, and the polish list ticked off.

---

## Week 12 — Demo day: live project assessment and community showcase

**Goal:** finished, hosted project + certificate. Demo day is in Goa on 3 April 2027.

### Explain it like this
> **Demo day isn't a test of memory. It's a test of ownership.** The mentor will ask you to explain and change your own code. If you understand it, that's easy. If AI wrote it and you never read it, it shows in about 30 seconds. Everything since Week 1 (reading, predicting, reviewing) was practice for these 10 minutes.

**Talk track to students:** "You'll show the app working live, walk through the code, make a small change the mentor asks for, show your AI log, and explain your security checklist. Rehearse it like a presentation, but the change part can't be rehearsed. That's the point. If you've done the Predict → Change → Observe habit for 12 weeks, you'll be fine."

### Demo format (≈10 min per team, maps 1:1 to the assessment table)

| Minutes | What the team does | Assessment check |
|---|---|---|
| 0–3 | Live demo **from the hosted link**, on a phone or projector | The project works |
| 3–6 | Mentor picks lines; each member explains code *they* wrote, then makes a **live change** (e.g. "make the GST 12%", "add a field to the order") | The student understands the code |
| 6–8 | AI-LOG highlights: 2 places AI helped, 2 mistakes it made that they caught | AI was used well |
| 8–9 | Security checklist: show RLS, show there are no secrets, show HTTPS | Basic security and hosting |
| 9–10 | Git history / PR reviews on screen | Teamwork |

### Rehearsal drill (do it twice in the week before)
Mentors play "examiner": pick a random file, a random line, and *"what does this do / what breaks if I delete it / change it to X."* Rotate who answers. Anyone who can't answer for code they wrote goes back to Week 8's line-by-line review on that file.

### After demo day
Each student's certificate page links to the **live app** and the **GitHub repo** (PDF p.5), so before publishing, check that both links will still work in a year: no expiring free-tier URL, and a public repo. Under-18s need parental consent before their profile goes public (DPDP Act).

---

## Month 3 exit criteria
Every student has:
- merged work in a team repo
- a hosted, working app
- a completed security checklist they can explain
- an AI log showing caught mistakes
- explained and changed their own code live

**That is the certificate.**
