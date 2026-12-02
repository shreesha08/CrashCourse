# Month 1 — Foundations (Weeks 1–4)

> *"Month 1 is fully conceptual. Students learn to read code, understand it, and observe what changes when the code changes, so that in month 2 they can judge what AI writes."* — Programme Overview

**Rule for the whole month: no AI.** Students read code, predict what a change will do, make the change, and check whether they were right. Mobile is well suited to this because both platforms show changes instantly: **SwiftUI Previews** on iOS and **Hot Reload** in Flutter.

The daily habit is **Predict → Change → Observe → Explain**. Every exercise this month follows it.

Time: about 6 h/week of live classes across 3 sessions, plus 1 doubt-clearing session.

---

## Week 1 — Design: how apps are planned, UI and layout, how a design becomes code

**Goal (from the programme):** how apps and websites are planned, UI and layout, how a design becomes code. Students read a real page's code and watch how each design change shows up.

**The mobile angle:** a mobile screen is a **tree of nested boxes**, just like a web page. SwiftUI calls the boxes *views*. Flutter calls them *widgets*. Layout means rows, columns, stacks and spacing. The screen is small, so the design rules are stricter: thumb reach, 44pt (iOS) or 48dp (Android) minimum touch targets, and safe areas around the notch.

### Explain it like this
> **Every screen is boxes inside boxes, like a tiffin carrier.** The whole carrier is the screen. Inside it, the boxes are stacked top to bottom (a **column**). Inside one box you might have two things side by side (a **row**). Code is just a written list of which box goes inside which, how much gap there is between them, and what colour each one is.
>
> A **design** is the plan drawn before cooking. **Code** is the cooking. The same plan can be cooked in SwiftUI (Apple) or Flutter (Google). The ingredients have different names, but the boxes are the same.

**Talk track (5 min):** "Open any app on your phone, say WhatsApp. Squint at it. You'll see a bar at the top, a list in the middle, and a bar at the bottom: three boxes in a column. Each chat in the list is a row: photo on the left, name and message in the middle, time on the right. Today we'll read the code for a screen like that, and every time I change one line, you'll tell me *before* I press save what you think will move."

**Questions students ask:**
- *"Do I need to learn Figma?"* Only enough to read a design: measure spacing, see colours and font sizes. Designing isn't the goal. Translating a design into boxes is.
- *"Why does iOS look different from Android?"* Apple and Google each publish design rules (Human Interface Guidelines and Material 3). Users expect apps to follow their phone's rules, like driving on the left in India.
- *"Why does the order of `.padding` and `.background` matter?"* Each line wraps the box made by the line above it. Padding then background gives a bigger painted box. Background then padding paints first and adds empty space around it.

### Session plan

| Session | Content |
|---|---|
| 1 (2 h) | How an app gets planned: problem → user → screens → user flow. Sketch 3 screens of a "college canteen menu" app on paper. Then look at the same flow in a Figma file. |
| 2 (2 h) | Design systems. Apple **Human Interface Guidelines** compared with Google **Material 3**: why a tab bar on iOS and a navigation bar on Android? Typography scale, colour tokens, spacing, dark mode. |
| 3 (2 h) | Design → code. Open a real screen's code and map each box in the Figma frame to a line of code. Then run the Predict → Change → Observe loop with live preview. |

### iOS walkthrough (SwiftUI)

Open Xcode → New Project → App → open `ContentView.swift`. Paste this and turn on the canvas (⌥⌘↩):

```swift
struct ProfileCard: View {
    var body: some View {
        VStack(spacing: 12) {                       // a vertical column, 12pt gaps
            Image(systemName: "person.crop.circle.fill")
                .font(.system(size: 64))
                .foregroundStyle(.blue)
            Text("Asha Naik")
                .font(.title2.bold())
            Text("Class 12 · Panaji")
                .foregroundStyle(.secondary)
        }
        .padding(24)                                 // space inside the card
        .background(.thinMaterial, in: RoundedRectangle(cornerRadius: 16))
    }
}

#Preview { ProfileCard() }
```

**Predict, then change:**
1. `VStack` → `HStack`. What happens to the layout?
2. `spacing: 12` → `spacing: 40`
3. Move `.padding(24)` to **below** `.background(...)`. Why does the card shrink? (Teaching point: in SwiftUI, modifier order matters. Each modifier wraps the view it's applied to.)
4. Switch the preview to dark mode. Which colours adapt by themselves, and why? (`.secondary` and `.thinMaterial` are *semantic* colours.)

No Mac? The same code runs in the **Swift Playground** app on iPad, using the "App" template.

### Flutter walkthrough

Run `flutter create profile_card`, open `lib/main.dart`, and run it in Chrome (`flutter run -d chrome`). You can also paste the code into **dartpad.dev**.

```dart
class ProfileCard extends StatelessWidget {
  const ProfileCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(24),            // space inside the card
        child: Column(                                // a vertical column
          mainAxisSize: MainAxisSize.min,
          children: [
            const Icon(Icons.account_circle, size: 64, color: Colors.blue),
            const SizedBox(height: 12),               // the gap is its own widget
            Text('Asha Naik', style: Theme.of(context).textTheme.titleLarge),
            const Text('Class 12 · Panaji', style: TextStyle(color: Colors.grey)),
          ],
        ),
      ),
    );
  }
}
```

**Predict, then change** (save the file and Hot Reload applies it in under a second):
1. `Column` → `Row`
2. Delete the `SizedBox`. What *is* spacing in Flutter? (It's a widget too, because everything is a widget.)
3. Remove `mainAxisSize: MainAxisSize.min`. Why does the card suddenly fill the screen height?
4. Open **Flutter DevTools → Widget Inspector**, click the name text, and find it in the widget tree.
5. Swap `Card` for Cupertino styling and discuss Material vs iOS look.

### Watch for
- Students thinking that the code *is* the design. Make the point that the Figma frame is the plan and the code is one way to build it.
- Hard-coded colours (`Colors.grey`) vs theme / semantic colours. This matters again for dark mode in Week 11.

### Assignment and checkpoint
Take one screen of any app on your phone and sketch its box tree on paper (which boxes are rows, which are columns). Then rebuild it in SwiftUI or Flutter by **editing the given sample**, not writing from scratch, and submit before/after screenshots with one sentence per change: *what I changed → what I predicted → what happened*.

---

## Week 2 — Pseudo programming: logic, flowcharts, pseudocode, variables, conditions, loops, functions

**Goal:** trace pseudocode and real code line by line, and predict what a change will do. **The pseudocode written this week is turned into working programs with AI in Week 5**, so keep it.

**The mobile angle:** the logic is language-independent. Showing **pseudocode, Swift and Dart side by side** shows students that once they understand the logic, they can read any of these languages.

### Explain it like this
> **A program is a recipe, and the computer is a cook who does exactly what's written: nothing more, nothing less.**
> - **Variable** = a labelled jar. `passed = 0` means "put 0 in the jar labelled *passed*". `passed += 1` means "take out what's there, add 1, put it back".
> - **Condition (`if`)** = a fork in the road: "*if* the milk is boiling, turn off the gas, *otherwise* wait".
> - **Loop (`for`)** = "do this for every roti on the plate". The cook repeats the same steps once per item, then stops.
> - **Function** = a named mini-recipe you can reuse: "*make chai* (for 3 people)". You give it inputs and it gives back a result.
> - **Pseudocode** = the recipe written in plain English before choosing a language. Swift and Dart are the same recipe in two other languages.

**Talk track:** "Computers aren't smart, they're obedient. Today you'll *be* the computer. I'll give you code, and you'll fill in this table line by line with what's in each jar after every step. If your table matches what the real program prints, you understand the code. If it doesn't, we've found exactly where your understanding broke. That's the most useful thing you can find."

**Questions students ask:**
- *"Why do Swift and Dart look different if they do the same thing?"* Different languages, same grammar of ideas. `"\(passed)"` and `'$passed'` both mean "put the value of *passed* inside this text".
- *"What's the difference between `let`/`final` and `var`?"* `let`/`final` is a sealed jar: you fill it once. `var` can be refilled. Seal whatever you can, because the compiler then warns you if you change it by mistake.
- *"Why trace by hand when I can just run it?"* Running it tells you *what* happens. Tracing tells you *why*. In Month 2 the AI writes the code, and tracing is how you'll know whether it's right.

### Session plan

| Session | Content |
|---|---|
| 1 | Flowcharts and pseudocode for daily things (making chai, crossing a road). Variables are labelled boxes, and assignment means *replace what's in the box*. |
| 2 | Conditions and loops. Trace tables on the whiteboard. The 3–5 min animated explainer on loops goes here. |
| 3 | Functions: input → steps → output. Read 3 functions in both languages and predict their outputs. |

### One program, three ways

**Pseudocode**
```
SET marks TO [72, 45, 88, 91, 30]
SET passed TO 0
FOR EACH m IN marks
    IF m >= 40 THEN
        ADD 1 TO passed
PRINT "Passed: " + passed
```

**Swift** (Swift Playground, or an Xcode Playground)
```swift
let marks = [72, 45, 88, 91, 30]
var passed = 0
for m in marks {
    if m >= 40 { passed += 1 }
}
print("Passed: \(passed)")
```

**Dart** (dartpad.dev)
```dart
void main() {
  final marks = [72, 45, 88, 91, 30];
  var passed = 0;
  for (final m in marks) {
    if (m >= 40) passed++;
  }
  print('Passed: $passed');
}
```

**Trace table:** students fill it in by hand *before* running the code.

| step | m | m >= 40? | passed |
|---|---|---|---|
| start | – | – | 0 |
| 1 | 72 | yes | 1 |
| 2 | 45 | yes | 2 |
| 3 | 88 | yes | 3 |
| 4 | 91 | yes | 4 |
| 5 | 30 | no | 4 |

**Predict-the-change drills:**
1. Add `40` to the list and change `>=` to `>`. What prints? (This is the boundary-value bug. It comes back in Week 6 testing.)
2. Swift: what happens if you change `var passed` to `let passed`? Dart: change `var` to `final`. (Each compiler stops you. This is the first lesson that the compiler is a helper, not an enemy.)
3. Swift: `let` vs `var`. Dart: `final` vs `var` vs `const`. Same idea, different words.

### Functions

```swift
func grade(for marks: Int) -> String {
    if marks >= 75 { return "Distinction" }
    else if marks >= 40 { return "Pass" }
    else { return "Fail" }
}
```
```dart
String grade(int marks) {
  if (marks >= 75) return 'Distinction';
  if (marks >= 40) return 'Pass';
  return 'Fail';
}
```
Drill: swap the order of the two `if` checks. Which inputs now give the wrong answer? Why?

### Bridge to the app (end of week)
Show that the `for` loop above is the same idea as a list on screen. SwiftUI's `ForEach(marks, id: \.self) { Text("\($0)") }` and Flutter's `ListView(children: [for (final m in marks) Text('$m')])` are both "loop over data and draw a box per item". Do **not** teach these yet. Just let students recognise the pattern.

### Assignment and checkpoint
Write pseudocode + a flowchart for **3 small programs** they'll build with AI in Week 5. Suggested: a bill splitter with tip, a canteen-order total with a discount rule, and a "guess the number" game. Mentor checks: are the variables named clearly, are the conditions complete (what about the edge values?), and do the loops end?

---

## Week 3 — Hosting: domains, servers, Git and GitHub, how code goes live

**Goal:** follow one code change from edit to a live website.

**The mobile angle:** an app "goes live" in more than one way, and students should see all of them:

```
            ┌──> Web build (Flutter) ─────> hosting (Firebase / Netlify) ─> URL
 your code ─┼──> Android build (.apk/.aab) ─> Play Console / direct APK
 (Git)      ├──> iOS build (Archive) ───────> App Store Connect ─> TestFlight ─> App Store
            └──> the backend it talks to ───> a server or a managed backend, reached at its own domain
```

Key ideas: a **domain** is a name for a server address (DNS works like a phone book). A **server** is just someone else's computer that's always on. The **app bundle ID** (`in.academy.canteen`) is the app's permanent identity, much like a domain. **Git** is the history of every change, and **GitHub** is where that history lives online.

### Explain it like this
> - **Server** = a computer that never sleeps and answers requests, like a shop that's open 24 hours.
> - **Domain** = the shop's name on the signboard (`shreesha-rao.netlify.app`). **DNS** is the phone book that turns the name into the shop's actual address (an IP number).
> - **Git** = a *save-game* system for code. Every **commit** is a save point with a note saying what changed. You can always go back to any earlier save.
> - **GitHub** = an online locker for those save points, so your team (and the robot that builds your app) can get them.
> - **Going live** = copying the latest save from GitHub onto the server (web) or sending it to Apple/Google (apps), so other people can use it.

**Talk track:** "When you change one word in your code, how does it end up on someone's phone in Mumbai? Today we follow that one word the whole way. I'll change it, commit it (a save point), push it (upload to GitHub), and a robot on GitHub builds it and puts it online. Watch the Actions tab: every green tick is one step of the journey. For iOS there's one extra checkpoint, because Apple processes every build before it goes out."

**Questions students ask:**
- *"Is GitHub the same as Git?"* No. Git is the save-game tool on your laptop and works offline. GitHub is one website that stores Git saves online. GitLab and Bitbucket do the same thing.
- *"Why is a website update live in a minute but an app takes days?"* A website lives on *your* server, so you replace the files directly. An app lives on millions of phones and passes through the App Store or Play Store, which check it first.
- *"What's a bundle ID?"* The app's permanent ID card (`in.academy.canteen`). The app name can change, but the ID never does.

### Session plan

| Session | Content |
|---|---|
| 1 | What happens when you open an app or type a URL: DNS → server → response. Use `ping` / `nslookup` on a known domain. |
| 2 | Git by hand: `init`, `add`, `commit`, `log`, `diff`, push to GitHub. Read a real repo's commit history like a story. |
| 3 | **Follow one change live (demo):** mentor edits a heading text → commit → push → CI builds → it appears at the live URL and/or in TestFlight. Students watch each stage. |

### Flutter walkthrough: edit → live URL
The mentor's demo repo has this workflow. Students **read** it this week and use it themselves in Week 11.

```yaml
# .github/workflows/deploy.yml
name: Deploy web
on:
  push:
    branches: [main]              # every push to main triggers this
jobs:
  deploy:
    runs-on: ubuntu-latest        # GitHub lends us a Linux server
    steps:
      - uses: actions/checkout@v4             # 1. get the code
      - uses: subosito/flutter-action@v2      # 2. install Flutter
        with:
          channel: stable
      - run: flutter pub get                  # 3. install packages
      - run: flutter build web --release      # 4. compile to HTML/JS/WASM
      - uses: FirebaseExtended/action-hosting-deploy@v0   # 5. upload
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          channelId: live
          projectId: academy-demo
```
Questions to ask: *Which line decides when it runs? Where does the compiled site end up? Why is the Firebase key in `secrets` and not in the file?* That last question sets up Week 4.

### iOS walkthrough: edit → TestFlight
Walk through it on the mentor's screen, because it needs the paid team account:
1. Change text in a view → commit → push.
2. Xcode → Product → **Archive** (or let **Xcode Cloud** do it on push).
3. Organizer → Distribute → App Store Connect upload.
4. Build processing (~10–30 min), then it appears in **TestFlight**.
5. Students with the TestFlight app see the new version on their own iPhones.

Then compare with the web: a web change is live in about 1 minute. An iOS change goes through Apple's processing, and a store release goes through review as well. Discuss why: app stores check apps before they reach phones.

### Watch for
- "GitHub = Git". GitHub is one host for Git repos, and Git itself works offline.
- Committing build output (`build/`, `DerivedData/`). Introduce `.gitignore` here.

### Assignment and checkpoint
Draw the path of one change from your laptop to a user's phone, naming every stage. Push the Week 1 profile-card project to GitHub with **at least 5 meaningful commits** (the mentor reads the commit messages).

---

## Week 4 — Security: passwords, HTTPS, keeping data safe, common attacks

**Goal:** spot unsafe code and explain what it needs to be fixed.

**The mobile angle:** the biggest idea of the week is that **anything inside the app is public**. An app package (.ipa / .apk) can be downloaded and unpacked, so every string and key in it can be read. Use the **OWASP MASVS** as the map. It has 8 control groups: **STORAGE, CRYPTO, AUTH, NETWORK, PLATFORM, CODE, RESILIENCE, PRIVACY**. For beginners, focus on STORAGE, AUTH, NETWORK and PRIVACY.

### Explain it like this
> **An app you publish is like a house you hand a copy of to every stranger.** They can't break your server, but they *can* open every cupboard in their copy. So:
> - **Never hide a key in the house.** A secret key in the app is a key under the doormat, and everyone has a copy of the doormat.
> - **HTTPS = a sealed envelope; HTTP = a postcard.** Anyone handling a postcard (the café Wi-Fi, the router) can read it.
> - **Passwords are checked at the bank, not at your house.** The app sends the password once over HTTPS, the server checks it and gives back a **token**, like a cinema wristband. The app keeps the wristband, never the password.
> - **Keychain / secure storage = a locker inside the phone.** Normal app storage is a drawer anyone with the phone (or its backup) can open.

**Talk track:** "This week you become a detective. I'll show you code that *works*: it logs in and it saves data. But it has security holes. Your job isn't to fix them yet, only to spot them and explain the danger in one sentence. Next month an AI will write code for you. AI writes code that works, and it doesn't always write code that's safe. You're the one who has to notice."

**Questions students ask:**
- *"Who would actually attack a student's app?"* Mostly bots that scan GitHub for leaked keys automatically, within minutes of a push. Nobody needs to target you personally.
- *"If the password is hashed, why not store the hash in the app?"* The app shouldn't hold passwords at all, hashed or not. The server checks them. The app holds only the short-lived token.
- *"Why does iOS block `http://` links?"* Apple decided apps should use the sealed envelope by default. If your request is blocked, fix the URL to `https://`. Don't switch the protection off.

### Session plan

| Session | Content |
|---|---|
| 1 | Passwords: why apps never store them in plain text, what hashing is (conceptually), and why the *server* checks passwords, not the app. Sessions and tokens. |
| 2 | HTTPS: what the padlock means, why `http://` is dangerous on café Wi-Fi. Both platforms block it by default: iOS **App Transport Security**, and Android cleartext blocking since Android 9. |
| 3 | **Spot-the-unsafe-code** lab, plus common attacks: phishing, leaked keys on GitHub, SQL injection (on the server), over-collecting user data. |

### Spot-the-unsafe-code lab
Students number each problem, explain the risk, and say how to fix it. **They don't write the fix.** That's Month 2.

**Swift**
```swift
let apiKey = "sk_live_51HxQ..."                                    // A
UserDefaults.standard.set(password, forKey: "password")            // B
let url = URL(string: "http://api.canteen.in/login?pwd=\(password)")!  // C
print("Logged in, token = \(token)")                                // D
```

**Dart**
```dart
const apiKey = 'sk_live_51HxQ...';                                  // A
final prefs = await SharedPreferences.getInstance();
await prefs.setString('password', password);                       // B
final res = await http.get(
    Uri.parse('http://api.canteen.in/login?pwd=$password'));       // C
debugPrint('Logged in, token = $token');                            // D
```

| # | Problem | Why it's unsafe | What the fix needs (MASVS group) |
|---|---|---|---|
| A | Secret key in the app | Anyone can unpack the app and read it | Keep secrets on the server; the app calls your server (STORAGE / CODE) |
| B | Password saved in plain preferences | It's a plain file on the device and ends up in backups | Don't store the password at all. Store a session token in the **Keychain** (iOS) or via `flutter_secure_storage` (STORAGE / AUTH) |
| C | `http://`, and the password in the URL | Readable on the network, and the URL ends up in server logs | HTTPS, with the password in a POST body (NETWORK) |
| D | Token printed to logs | Logs get shared in bug reports | Never log secrets (CODE / PRIVACY) |

**A preview of Month 2:** when line C fails on iOS because ATS blocks `http://`, AI assistants often "fix" it by adding `NSAllowsArbitraryLoads = YES` to Info.plist. That turns off the protection instead of fixing the URL. Students should be able to explain why that is the wrong fix by the end of this week.

### Watch for
- "Supabase/Firebase gave me a key, so it's secret." The *publishable/anon* key is **meant** to be public. What protects the data is server-side rules (Week 9). The *service-role/secret* key must never be in an app.
- Thinking security is only about hackers. Privacy (asking only for the permissions you need, like location or contacts) is part of it too.

### Assignment and checkpoint
The mentor gives a 40-line screen (login + profile) with **6 planted issues**. Students find them and write a fix *description* for each. Pass mark: 5 of 6 found and correctly explained. This is the Month 1 gate before AI is introduced.

---

## Month 1 exit criteria
Students can:
- read a SwiftUI or Flutter screen and point to the code behind any box on screen
- trace a loop/condition by hand and predict a change's effect
- explain the path from a commit to a live app
- list 4 unsafe patterns and why they're unsafe

**This is what lets them judge AI output in Month 2.**
