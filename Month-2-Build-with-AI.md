# Month 2 — AI-driven implementation (Weeks 5–8)

> *Month 2 brings AI in as a pair programmer.* Students now have the reading skills from Month 1, so AI writes the code and **students review it**.

**The AI log** starts this month. Each student keeps `AI-LOG.md` in every repo, with one entry per meaningful AI interaction:

```markdown
## 2027-02-10 — quiz score not resetting
Prompt: (what I asked)
AI gave: (summary / link to commit)
What was wrong: (the mistake I caught, or "nothing — verified by test X")
What I changed: (my fix)
```
On demo day this log is the evidence for the assessment check *"AI was used well — they show where AI helped and which of its mistakes they caught and fixed."*

---

## AI tools by track (as of Dec 2026)

| | iOS | Flutter |
|---|---|---|
| Inside the IDE | **Xcode 26+ coding intelligence**: ChatGPT (limited free use), or sign in to Claude, or any Chat-Completions API key, or a local model on Apple silicon. **Xcode 27** adds agentic coding with Claude Agent, Codex and Gemini, which can build, run previews and use the simulator to check their own work. | **Gemini in Android Studio**, **GitHub Copilot** in VS Code (free for verified students) |
| Agent in terminal / other editors | Xcode 27 is an MCP host, so Claude Code, Cursor and others can connect to a live Xcode for diagnostics, previews and the Swift REPL | **Dart & Flutter MCP server**, which gives agents analyzer errors, test running and hot reload. Installs with the **Flutter extension for Gemini CLI**, and also works with Antigravity, Cursor, Copilot and Claude Code |
| Free path for a student | ChatGPT inside Xcode | Gemini CLI + Flutter extension, or Copilot via GitHub Education |

**Recommendation:** use **one tool per track for the whole batch**, so that mentors can reproduce what students see. Suggested defaults: Xcode's built-in ChatGPT for iOS, and Gemini CLI + Flutter extension for Flutter. Both are free.

---

## Week 5 — AI as a pair programmer: how AI coding tools work, prompting for code, reading output line by line

**Goal:** Week 2's pseudocode turned into working programs with AI.

### Explain it like this
> **An AI coding tool is a very fast intern who has read millions of programs but has never run yours.**
> It writes code by predicting the most *likely* next word, the same way your phone keyboard suggests the next word in a message, just far better. "Likely" isn't the same as "correct". It can confidently use a function that was removed two years ago, or invent one that never existed.
>
> So the roles are: **you are the senior, the AI is the intern.** You give a clear, small task. The intern hands back a draft. You read every line before it goes in. You can't sign off on work you don't understand, and that's why Month 1 came first.

**Talk track:** "Remember the pseudocode recipes from Week 2? Today the AI translates them into Swift or Dart. But I'm going to grade *you*, not the AI, on whether you can explain every line it wrote. If there's a line you can't explain, ask the AI to explain it, then check that explanation in the official docs, because the AI can be wrong about its own code too."

**Questions students ask:**
- *"If the AI can write it, why learn to code?"* Because someone has to know whether it's right. A calculator doesn't remove the need to understand maths. It removes the need to do long division by hand.
- *"Why does a small prompt work better than 'make me an app'?"* A small ask gives 20 lines you can review. A huge ask gives 500 lines you can't, and a mistake in line 340 becomes your problem on demo day.
- *"Why did the AI give a different answer when I asked again?"* It picks from likely options with some randomness. That's another reason to test the code instead of trusting it.

### Session plan

| Session | Content |
|---|---|
| 1 | **How AI predicts the next word** (use the 3–5 min animated explainer). Why this means AI is *confident, not correct*: it produces likely-looking code, which can include APIs that don't exist or old APIs. Context window: the AI only knows what's in the conversation and the files the tool shares with it. |
| 2 | Prompting for code. Live comparison of a weak prompt and a strong prompt on the same task. |
| 3 | Lab: each student turns their 3 Week-2 pseudocode programs into Swift or Dart with AI, then **annotates every line**. |

### The prompt template

```text
Context:   I'm a beginner. Flutter 3.50 / Dart 3.14.        (iOS: Swift 6, SwiftUI, iOS 17+)
Task:      Turn this pseudocode into a Dart function:
           <paste Week 2 pseudocode>
Rules:     No packages. No deprecated APIs. Keep it under 30 lines.
           Use the variable names from my pseudocode.
Output:    The function, then 3 example calls with the expected output,
           then a one-line explanation of each line.
```

Weak prompt for comparison: *"make a bill splitter app"*. Show what comes back: a whole app, packages the student never asked for, and a lot of code they can't read. Lesson: **small, specific asks give code you can review.**

### Reading output line by line (the core skill)
For every AI answer, the student checks:
1. **Does it match my pseudocode?** Compare each step and branch, and check that the boundary conditions (`>=` vs `>`) are the same.
2. **Is every line explainable?** If not, ask the AI *"explain line 7"*, and then check that the explanation is true in the official docs.
3. **Does it compile and run?** iOS: Xcode build. Flutter: `dart analyze` + run.
4. **Do the AI's own example outputs actually match when run?** Often they don't.

### iOS specifics
- Use Xcode's coding-intelligence chat, attaching the file the student is working on.
- Ask for **a function first, then the SwiftUI view that uses it**. This keeps logic and UI separate, and makes Week 6 testing possible.

### Flutter specifics
- Gemini CLI with the Flutter extension: the agent can run `dart analyze` and tests through the MCP server. Have students **read the tool calls it makes** so they see that it checks its work.
- Pure-Dart logic goes in `lib/logic.dart`, and widgets go in `lib/main.dart`.

### Assignment and checkpoint
3 programs from Week 2, each with the pseudocode, the prompt used, the AI's code, **line-by-line comments written by the student**, and the first 3 AI-LOG entries.

---

## Week 6 — Checking AI code: testing, debugging, spotting wrong or unsafe code

**Goal:** bug hunt on AI-written code.

### Explain it like this
> - **A test is a quality-control checker on a factory line.** You write down "for input 40, the answer must be *Pass*", and the checker tries it every time the code changes. If someone (or some AI) breaks it later, the checker shouts immediately.
> - **Debugging is detective work, not guessing.** A **breakpoint** is a pause button: the app freezes on that line and you look inside every jar (variable) to see what's *actually* there versus what you *expected*. The bug is wherever expected and actual first differ.
> - **The analyzer is a spell-checker for code.** A yellow warning about something "deprecated" usually means the AI learned from old code. That function used to be right and isn't any more.

**Talk track:** "AI code usually *runs*. That's what makes its bugs dangerous: they hide. Today you'll get code that looks fine, and you'll find what's wrong with three tools. First, tests that try the edge values, like 39, 40 and 41. Second, the debugger, to watch the jars. Third, the analyzer warnings everyone normally ignores. For every bug you find, write the test that would have caught it, so it can never come back unnoticed."

**Questions students ask:**
- *"Why test 39, 40 and 41 instead of random numbers?"* Bugs live at the edges. `>=` versus `>` only shows a difference at exactly 40.
- *"The app works when I tap through it, so why write tests?"* You tapped the happy path once. Tests check every path, every time, in seconds, including after next week's changes.
- *"What does `!` (Swift) or `context.mounted` (Flutter) have to do with crashes?"* `!` means "I promise this isn't empty". If it is empty, the app crashes. `mounted` asks "is this screen still open?" before touching it after a wait, because the user may already have left.

### Session plan

| Session | Content |
|---|---|
| 1 | Testing: a test is a small program that checks your program. Boundary values, taken from the Week 2 `>=` drill. |
| 2 | Debugging: breakpoints, stepping, watching variables. Reading an error message top to bottom, and asking the AI *after* reading it, not instead of reading it. |
| 3 | **Bug hunt**: the mentor gives AI-generated code with planted and real AI mistakes. Teams race to find, test and fix them. |

### Writing the first tests

**iOS: Swift Testing** (the default in new Xcode projects)
```swift
import Testing
@testable import GradeApp

@Test func gradeBoundaries() {
    #expect(grade(for: 75) == "Distinction")
    #expect(grade(for: 74) == "Pass")
    #expect(grade(for: 40) == "Pass")
    #expect(grade(for: 39) == "Fail")
}
```
Run with ⌘U. When an `#expect` fails, it shows the actual values. Read that output before doing anything else.

**Flutter: `flutter_test`**
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:grade_app/logic.dart';

void main() {
  test('grade boundaries', () {
    expect(grade(75), 'Distinction');
    expect(grade(74), 'Pass');
    expect(grade(40), 'Pass');
    expect(grade(39), 'Fail');
  });
}
```
Run with `flutter test`. Next step: a **widget test** (`testWidgets`, `find.text`, `tester.tap`) to check that tapping a button changes what's on screen.

### Debugging
- **Xcode:** click the line number to add a breakpoint → run → inspect variables in the Variables view → step over (F6).
- **Flutter (VS Code):** F9 breakpoint → F5 debug → Variables panel. **DevTools** for the widget tree and network calls.

### Bug-hunt catalogue: real mistakes AI assistants make in mobile code

| Platform | AI-written code | What's wrong |
|---|---|---|
| Swift | `NavigationView { ... }` | Deprecated since iOS 16. Use `NavigationStack` |
| Swift | `let url = URL(string: userInput)!` | Force-unwrap. Crashes on bad input |
| Swift | `for i in 0...items.count { items[i] }` | Off-by-one, index out of range. Should be `0..<items.count` (or just `for item in items`) |
| Swift | `try!` on a network call | Crashes when offline |
| Swift | Info.plist `NSAllowsArbitraryLoads = YES` to "fix" a failing request | Turns off HTTPS protection (Week 4) |
| Dart | `WillPopScope(...)` | Deprecated. Use `PopScope` |
| Dart | `color.withOpacity(0.5)` | Deprecated in recent Flutter. Use `color.withValues(alpha: 0.5)` |
| Dart | `await save(); Navigator.of(context).pop();` | `BuildContext` used across an async gap. Add `if (!context.mounted) return;` before using `context` |
| Dart | `setState` after the widget is gone (timer/network) | Error at runtime. Check `mounted`, cancel timers in `dispose()` |
| Dart | `import 'package:super_quiz_helper/...'` | **Hallucinated package**. Always check it exists on pub.dev, and check its likes, maintenance and publisher |
| Both | Test that only checks the "happy path" | Passes, but proves nothing about edge cases |
| Both | Code that matches the prompt but not the pseudocode | Logic drift. The AI "improved" a rule nobody asked it to change |

Tools that catch some of these before you run anything: Xcode warnings (yellow triangles count, so don't ignore them) and `dart analyze` / `flutter analyze`. **Deprecation warnings are the analyzer catching outdated AI training data.**

### Assignment and checkpoint
Bug-hunt report: for each bug, record *symptom → how I found it (test / debugger / analyzer / reading) → the fix → a test that would have caught it*. Minimum 5 bugs, with at least 1 caught by a test the student wrote.

---

## Week 7 — Building features with AI: interactivity, APIs (the programme says JavaScript; on mobile this means Swift or Dart)

**Goal:** an interactive app, a **quiz** or a **to-do**.

**The mobile angle:** the web version of this week uses JavaScript for interactivity. On mobile, the same three ideas are **state** (data that changes), **events** (taps), and **APIs** (fetching data from the internet).

### Explain it like this
> - **State = the app's memory right now**: the score is 3, we're on question 5. When state changes, the screen redraws itself to match, like a scoreboard that updates the moment a run is scored.
> - **Event = something the user does** (a tap). The event changes the state, and the state changes the screen: **tap → state → screen**, every time.
> - **API = ordering from a restaurant through a delivery app.** Your app sends a request ("10 quiz questions, please") to someone else's server and gets back a packet of data in **JSON**, a labelled list that looks like a contact card: `"question": "...", "correct_answer": "..."`.
> - **`async/await` = placing the order and doing other things while it's on its way.** The app doesn't freeze while it waits. When the food (data) arrives, the code continues from where it paused.

**Talk track:** "A quiz app is just a loop from Week 2 with a memory. The memory holds which question we're on and the score. Tapping an answer updates the memory, and the screen follows the memory. Then we replace the hard-coded questions with real ones from the internet, which teaches the second big idea, talking to an API. We'll build it one feature at a time with AI, and after each feature you explain it before we add the next."

**Questions students ask:**
- *"Why does the screen update by itself when I change the score?"* SwiftUI and Flutter watch the state. In Flutter you tell it with `setState`. In SwiftUI, `@State` tells it automatically. Then the screen rebuilds from the new values.
- *"Why are there `&quot;` symbols in my questions?"* The API sends text encoded for web pages. It's real data your code has to clean up, and the AI usually forgets to.
- *"What happens with no internet?"* Turn on airplane mode and try it. Whatever the user sees then is your error handling, or the lack of it.

| Concept | Web (JS) | iOS (SwiftUI) | Flutter |
|---|---|---|---|
| State | variable + DOM update | `@State`, `@Observable` | `StatefulWidget` + `setState` |
| Event | `onclick` | `Button { action }` | `onPressed:` |
| List | `<ul>` + loop | `List` / `ForEach` | `ListView.builder` |
| API call | `fetch()` | `URLSession` + `async/await` | `package:http` + `async/await` |
| JSON | `JSON.parse` | `Codable` + `JSONDecoder` | `jsonDecode` + `fromJson` |

### Build path (AI-assisted, one feature per prompt)
1. Static screen, with the question and 4 answer buttons hard-coded
2. State: score + current question index; tapping an answer moves to the next question
3. Results screen + "play again" (watch for state not being reset, a classic AI bug)
4. Load questions from an API
5. Loading and error states (what does the user see when offline?)

### Step 4 code to read: Open Trivia DB API
`https://opentdb.com/api.php?amount=10&type=multiple`

**Swift**
```swift
struct TriviaResponse: Decodable { let results: [Question] }

struct Question: Decodable {
    let question: String
    let correctAnswer: String
    let incorrectAnswers: [String]

    enum CodingKeys: String, CodingKey {
        case question
        case correctAnswer = "correct_answer"       // JSON uses snake_case
        case incorrectAnswers = "incorrect_answers"
    }
}

func loadQuestions() async throws -> [Question] {
    let url = URL(string: "https://opentdb.com/api.php?amount=10&type=multiple")!
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(TriviaResponse.self, from: data).results
}
```

**Dart**
```dart
Future<List<Question>> loadQuestions() async {
  final res = await http.get(
      Uri.parse('https://opentdb.com/api.php?amount=10&type=multiple'));
  if (res.statusCode != 200) throw Exception('HTTP ${res.statusCode}');
  final body = jsonDecode(res.body) as Map<String, dynamic>;
  return (body['results'] as List)
      .map((j) => Question.fromJson(j as Map<String, dynamic>))
      .toList();
}
```

**Real-world issues students will hit (good review material):**
- Questions come back **HTML-encoded** (`&quot;`, `&#039;`). AI code almost never handles this. Students notice it on screen and fix it.
- The API has a **per-IP rate limit**. A whole class on one Wi-Fi can trip it, so cache the questions after the first load.
- The correct answer is always added at the same position unless the list is shuffled.
- The Swift version ignores the HTTP status code. Compare it with the Dart version: which one is better, and why?

### To-do alternative
Add / complete / delete tasks, saved on the device (`SwiftData` on iOS, `shared_preferences` or `sqflite` on Flutter). Link back to Week 4: *a to-do list is fine in plain storage, a password is not.*

### Assignment and checkpoint
A working quiz or to-do app in GitHub with **≥ 3 tests**, a README with screenshots, and AI-LOG entries for each feature. The mentor runs it from a fresh clone. If it doesn't build, it isn't done.

---

## Week 8 — Understanding projects: reading, changing and documenting existing code

**Goal:** a mini project explained line by line in a code review.

**The mobile angle:** real work is mostly reading code someone else wrote, including code an AI wrote. Learn the project layout first.

### Explain it like this
> **A project is a house, and reading it is like being a new tenant.** You don't read every brick. You find the front door (where the app **starts**: `@main` in Swift, `main()` in Dart), learn which room is which (screens, data, services), then follow one path: "what happens when I tap *Order*?" Trace that path room by room and you understand most of the house.
>
> **Documenting** is leaving labels for the next tenant: what each room is for, and the tap in the kitchen that sticks. A README is the house manual, and `///` comments are the labels on the doors.

**Talk track:** "In real jobs you'll spend more time reading code than writing it, and most of it will be code you didn't write: a teammate's, an old version of you, or an AI's. Today you'll open a project you've never seen, find the front door, and follow one tap all the way through. Then you'll change something small without breaking anything, and write down what you learned so the next person doesn't have to start from zero."

**Questions students ask:**
- *"Where do I even start in a big project?"* At the entry point, then the first screen, then follow one button. Ignore everything else until you need it.
- *"Can I ask the AI to explain the project?"* Yes, as a map. But check it: open the file it names and confirm the code really is there and really does that.
- *"What makes a good comment?"* It explains *why*, not *what*. `// GST is 5% for restaurant food` beats `// multiply by 1.05`.

### Project anatomy

**iOS (Xcode)**
```
CanteenApp/
├── CanteenApp.swift        ← @main: where the app starts
├── Views/                  ← screens (SwiftUI)
├── Models/                 ← data types (structs, @Observable classes)
├── Services/               ← networking, storage
├── Assets.xcassets         ← images, colours, app icon
├── Info.plist              ← permissions text, ATS settings
└── CanteenAppTests/        ← Swift Testing tests
```

**Flutter**
```
canteen_app/
├── lib/main.dart           ← main(): where the app starts
├── lib/screens/  lib/models/  lib/services/
├── pubspec.yaml            ← name, version, packages, assets
├── android/  ios/  web/    ← platform shells (rarely edited)
└── test/                   ← flutter_test tests
```

### Session plan

| Session | Content |
|---|---|
| 1 | Reading a project you didn't write: start at the entry point, follow one user tap through the code, and draw it. Use a sample: Apple's **Develop in Swift / SwiftUI tutorial** projects, or **github.com/flutter/samples**. |
| 2 | Changing it safely: make a small feature change on a **branch**, run the tests, and diff. Ask AI *"where in this project does X happen?"*, then verify it by searching the code yourself. |
| 3 | Documenting: `///` doc comments (the same syntax in Swift and Dart), a README with what/how-to-run/structure/known issues, and **code review practice in pairs**. |

### Code-review checklist (used here and in Weeks 10–12)
- [ ] I can explain what every function does without looking at comments
- [ ] Names say what things are (`totalPrice`, not `x2`)
- [ ] No warnings / analyzer issues
- [ ] Edge cases handled: empty list, no network, bad input
- [ ] Nothing from the Week 4 unsafe list
- [ ] Tests exist for the logic and pass
- [ ] AI-written parts are marked in AI-LOG and were reviewed

### Assignment and checkpoint (end of Month 2)
**Live code review (10 min per student):** the student presents their Week 7 app. The mentor points at any 3 lines and asks *"what does this do?"* and *"what if I changed X?"*, then asks for one small change made live. This rehearses the demo-day format.

---

## Month 2 exit criteria
Students can:
- prompt for small, reviewable pieces of code
- explain AI output line by line
- write tests that catch boundary bugs
- recognise outdated or unsafe AI patterns
- navigate an unfamiliar project
- keep an honest AI log
