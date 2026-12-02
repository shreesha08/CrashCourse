# Month 2 — Build with AI (Weeks 5–8)

> Part of the [Code + AI Crash Course mobile teaching plan](README.md). Classes run Mon–Fri, 1 h 20 min each. Every topic is explained for **Android** (Kotlin, Jetpack Compose, Android Studio) and **iOS** (Swift, SwiftUI, Xcode). The same content, with a calendar and search, is in [course-site.html](course-site.html).

AI becomes the pair programmer and students become the reviewers. Every student keeps an `AI-LOG.md` in each repo from Week 5: one entry per meaningful AI interaction (prompt, what it gave, what was wrong, what they changed). It's their evidence on demo day for *“AI was used well”*.

## This month

| Week | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| **5. AI as a pair programmer** | 8 Feb: [How AI coding tools work](#mon-8-feb--how-ai-coding-tools-work) | 9 Feb: [Your AI tools: Gemini in Android Studio and Xcode](#tue-9-feb--your-ai-tools-gemini-in-android-studio-and-xcode) | 10 Feb: [Prompting for code](#wed-10-feb--prompting-for-code) | 11 Feb: [Lab: pseudocode → working programs](#thu-11-feb--lab-pseudocode--working-programs) | 12 Feb: [AI-LOG and review day](#fri-12-feb--ai-log-and-review-day) |
| **6. Checking AI code** | 15 Feb: [Unit tests](#mon-15-feb--unit-tests) | 16 Feb: [UI tests and red → green](#tue-16-feb--ui-tests-and-red--green) | 17 Feb: [Reading errors and logs](#wed-17-feb--reading-errors-and-logs) | 18 Feb: [The debugger](#thu-18-feb--the-debugger) | 19 Feb: [Bug hunt on AI-written code](#fri-19-feb--bug-hunt-on-ai-written-code) |
| **7. Building features with AI** | 22 Feb: [State and events](#mon-22-feb--state-and-events) | 23 Feb: [Screens and navigation](#tue-23-feb--screens-and-navigation) | 24 Feb: [Talking to an API](#wed-24-feb--talking-to-an-api) | 25 Feb: [ViewModels and loading/error states](#thu-25-feb--viewmodels-and-loadingerror-states) | 26 Feb: [Real-world edges + finish the app](#fri-26-feb--real-world-edges--finish-the-app) |
| **8. Understanding projects** | 1 Mar: [Project anatomy](#mon-1-mar--project-anatomy) | 2 Mar: [Entry points and following a tap](#tue-2-mar--entry-points-and-following-a-tap) | 3 Mar: [Architecture layers](#wed-3-mar--architecture-layers) | 4 Mar: [Changing code safely](#thu-4-mar--changing-code-safely) | 5 Mar: [Documenting + the live code review](#fri-5-mar--documenting--the-live-code-review) |

## Week 5 — AI as a pair programmer

*8 Feb – 12 Feb 2027.* **Goal:** How AI coding tools work, prompting for code, reading output line by line. Week 2 pseudocode becomes working programs.

### Mon, 8 Feb · How AI coding tools work

*Week 5 · Monday*

**Topics today**

1. Next-token prediction
2. Confident is not correct
3. Outdated and invented APIs
4. The context window

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Type “I'm going to the…” on your phone keyboard and read the suggestions. That's the idea behind AI. |
| 0:05 | Explain + show | Next-token prediction (animated explainer), and why it's confident. |
| 0:25 | Students do | Students ask an AI something about this course it can't know and post the confident wrong answers. |
| 0:40 | Explain + show | Outdated vs invented APIs, with real examples for Android and iOS, then the context window. |
| 0:55 | Lab | Students ask an AI to explain their Week 1 code and mark any sentence that's wrong. |
| 1:10 | Recap + doubts | Recap: the AI is a fast intern; you are the senior. Doubts. Tomorrow: your AI tools. |

**Say it like this**

> **An AI coding tool is a very fast intern who has read millions of programs but has never run yours.** You give it a clear, small task, and you read every line before it goes in.

**Topic notes**

#### 1. Next-token prediction

A **large language model (LLM)** is trained on huge amounts of text and code to predict the next **token** (a word or part of a word) given everything before it. Repeat that thousands of times and you get whole functions. Common patterns come out well because it has seen millions of them. Rare or brand-new code comes out less well.

*On mobile:* Kotlin and Swift are well represented, but APIs from roughly the last year may be missing because of the model's **training cutoff**.

#### 2. Confident is not correct

The model always writes fluent, confident text, even when it's wrong. It doesn't know what it doesn't know, and it can't check its work unless a tool runs the code for it. Treat every answer as a draft from someone very fast who takes no responsibility.

*Say:* “Confidence is a writing style, not evidence.”

#### 3. Outdated and invented APIs

AI makes two kinds of API mistakes. **Outdated:** years of old code in its training data, so it suggests deprecated things. **Hallucinated:** plausible function or library names that never existed. Both look right at a glance.

**Android:** Typical outdated suggestions: `onBackPressed()`, Material 2 imports in a Material 3 app, `Divider` instead of `HorizontalDivider`, or old XML layouts instead of Compose.

**iOS:** Typical outdated suggestions: `NavigationView`, `ObservableObject` where `@Observable` fits, or UIKit code in a SwiftUI app.

#### 4. The context window

The model only sees what's in the current conversation: your messages, files the tool attached, and its own earlier replies. That's its **context window**. It doesn't see your whole project unless the tool shares it, very long chats push early details out, and it doesn't remember yesterday unless the tool has memory.

*Tip:* Always state the platform and versions, and attach the file you're working on. Rules files and prompt libraries let you set standing instructions like “Kotlin and Compose only”.

**Questions students ask**

- **If AI can write it, why learn to code?** Someone has to know whether it's right. A calculator doesn't remove the need to understand maths.

### Tue, 9 Feb · Your AI tools: Gemini in Android Studio and Xcode

*Week 5 · Tuesday*

**Topics today**

1. Gemini in Android Studio
2. Coding intelligence in Xcode
3. Review the diff before you accept
4. What not to send to an AI

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the same question answered by an AI with and without the file attached. |
| 0:05 | Explain + show | Tour of Gemini in Android Studio: chat, Agent Mode, prompt library. |
| 0:25 | Students do | Students set up Gemini and save the class rule in their prompt library. |
| 0:40 | Explain + show | Tour of Xcode's coding intelligence (Mac owners follow along), then reviewing diffs. |
| 0:55 | Lab | Students ask the AI to change one thing in their Week 1 card and review the diff line by line before accepting. |
| 1:10 | Recap + doubts | Recap: tools differ, the review habit doesn't. Doubts. Tomorrow: prompting. |

**Say it like this**

> Every AI tool hands you a **diff**. Your job is the same everywhere: read it, understand it, then decide. You can't sign off on work you don't understand.

**Topic notes**

#### 1. Gemini in Android Studio

Android Studio has Gemini built in.

**Android:** **Chat** answers questions about your open code. **Agent Mode** plans multi-step changes and can read and write files and run Gradle tasks, showing each step for approval. The **prompt library** stores standing rules (“Always use Kotlin and Jetpack Compose with Material 3”). There's also code completion, and you can describe UI changes in plain language from the Compose Preview.

#### 2. Coding intelligence in Xcode

Xcode has AI built in too.

**iOS:** A chat panel works on the open file, can attach other files, and applies changes as a diff you accept or reject. ChatGPT is built in, and Claude and other providers are available by sign-in. Xcode 27 adds agents that can build, run previews and use the simulator to check their own work.

#### 3. Review the diff before you accept

Every AI change arrives as a **diff**: red lines removed, green lines added. Read it like a code review. Does it touch only what you asked for? Did it delete something that worked? Did it add a library? Accept only what you can explain. Agent tools can change many files at once, so this matters even more there.

#### 4. What not to send to an AI

Whatever you paste into an AI tool leaves your laptop. Never paste secrets (API keys, passwords, keystore passwords), other people's personal data, or code you're not allowed to share. Check which model the tool uses and whether your data is kept.

*On mobile:* `local.properties`, `google-services.json`, `.env` files and signing configs should never go into a prompt.

**Questions students ask**

- **Is Gemini in Android Studio free?** There's a free tier for individuals. Larger models or heavy use may need a Gemini API key, so check the current terms.

### Wed, 10 Feb · Prompting for code

*Week 5 · Wednesday*

**Topics today**

1. Weak vs strong prompts
2. The template: context, task, rules, output
3. Small asks, logic first
4. Follow-ups and checking the docs

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Live: “make a bill splitter app”. Scroll the huge answer. “Who could review all of this?” |
| 0:05 | Explain + show | The template, part by part, on the same task. Compare the two answers. |
| 0:25 | Students do | Students write a template prompt for their first Week 2 program and post it for feedback. |
| 0:40 | Explain + show | Small asks, follow-ups and checking the docs. Start AI-LOG.md. |
| 0:55 | Lab | Students run their prompt and write their first AI-LOG entry. |
| 1:10 | Recap + doubts | Recap: small and specific. Doubts. Tomorrow: the lab. |

**Say it like this**

> A small ask gives you 20 lines you can review. A huge ask gives you 500 lines you can't, and a mistake in line 340 becomes your problem on demo day.

**Topic notes**

#### 1. Weak vs strong prompts

A weak prompt (“make a quiz app”) leaves the AI to guess the platform, version, structure and features, and you get a big generic answer you can't review. A strong prompt gives the situation, **one** small task, the rules, and the shape of the answer.

*On mobile:* Name the platform explicitly: “Kotlin, Jetpack Compose, Material 3” or “Swift, SwiftUI, iOS 17+”. Otherwise you may get XML layouts, UIKit, or another framework entirely.

#### 2. The template: context, task, rules, output

**Context:** who you are, platform and versions, what exists. **Task:** one thing. **Rules:** no libraries, no deprecated APIs, a line limit, use my names. **Output:** the code, example calls with expected results, and a line-by-line explanation. Save it as a snippet, or in the prompt library.

*Say:* “Like giving a delivery address: building, floor, landmark, phone number. The more precise it is, the fewer wrong deliveries.”

#### 3. Small asks, logic first

Ask for one function or one screen at a time. Review, test, commit, then ask for the next. Big AI rewrites often quietly change code that was already working. Do logic first and UI second: “Write the function that computes the cart total” before “Write the cart screen that uses it”.

#### 4. Follow-ups and checking the docs

Use the conversation: “Explain line 7.” “Why val here?” “What if the list is empty?” “Which Android/iOS version does this need?” Then verify the important claims in the official docs: developer.android.com and kotlinlang.org, developer.apple.com and swift.org. The AI can be wrong about its own code.

**Show on screen**

```text
Context:  I'm a beginner. Android: Kotlin 2, Jetpack Compose, Material 3.
          (iOS: Swift 6, SwiftUI, iOS 17+)
Task:     Turn this pseudocode into a Kotlin function:
          <paste your Week 2 pseudocode>
Rules:    No libraries. No deprecated APIs. Under 30 lines.
          Use the variable names from my pseudocode.
Output:   The function, then 3 example calls with the expected
          output, then a one-line explanation of each line.

--- AI-LOG.md entry ---
## 2027-02-10 — bill splitter
Prompt:          (what I asked)
AI gave:         (summary / commit link)
What was wrong:  (mistake I caught, or "nothing — verified by test X")
What I changed:  (my fix)
```

**Questions students ask**

- **Why did the AI give a different answer when I asked again?** It picks from likely options with some randomness. That's another reason to test the code instead of trusting it.

### Thu, 11 Feb · Lab: pseudocode → working programs

*Week 5 · Thursday*

**Topics today**

1. Your pseudocode is the specification
2. The four checks
3. Keep logic separate from UI
4. Annotate every line

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show an AI answer that works but changed a rule from the pseudocode. Who spots it? |
| 0:05 | Explain + show | The four checks, demonstrated on the bill splitter. |
| 0:25 | Students do | Students build program 1 with AI and run all four checks. |
| 0:40 | Explain + show | Logic vs UI: why it makes next week's tests possible. |
| 0:55 | Lab | Students build programs 2 and 3 and annotate every line. Mentor visits breakout rooms. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: AI-LOG review day. |

**Say it like this**

> I'm grading **you**, not the AI, on whether you can explain every line it wrote.

**Topic notes**

#### 1. Your pseudocode is the specification

Paste your Week 2 pseudocode into the template and ask for one Kotlin (or Swift) function per program. The pseudocode defines what the code must do, so you can judge whether the AI got it right.

*Tip:* Run pure functions in Kotlin Playground or a unit test before putting them in an app.

#### 2. The four checks

Accept AI code only after four checks. **1. Matches the pseudocode:** the same steps, branches and boundary operators. **2. Explainable:** you can explain every line. **3. Clean build:** no errors and no warnings. **4. Examples are true:** run the AI's own example calls and compare the real output with what it claimed.

**Android:** Warnings show as yellow highlights and in the Problems panel. **Lint** (Code → Inspect Code) finds more.

**iOS:** Warnings appear in Xcode's Issue navigator.

#### 3. Keep logic separate from UI

Calculations (**logic**) take an input and return an output, with no buttons. Screens (**UI**) show state and call the logic on a tap. Separated logic is easy to test, reuse and read. Logic buried in an `onClick` can only be tested by tapping.

**Android:** A plain Kotlin function or class in its own file, called from the composable.

**iOS:** A plain Swift function or struct in its own file, called from the view.

#### 4. Annotate every line

Write a comment for every line in your own words, as if teaching a classmate. Any line you can't explain is the line to investigate. For the final version, delete the obvious comments and keep the ones that explain **why**.

*Say:* “If you can't explain it, you don't own it. On demo day, you have to own it.”

**Questions students ask**

- **The code works. Why check it against the pseudocode?** Working code that follows a different rule is still wrong. That's the most common AI mistake.

### Fri, 12 Feb · AI-LOG and review day

*Week 5 · Friday*

**Topics today**

1. The AI-LOG
2. Pair review of AI code
3. When the AI is right, and how you know
4. Week 5 checkpoint

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Read two anonymous AI-LOG entries aloud. “Which one would convince an examiner?” |
| 0:05 | Explain + show | What makes a good AI-LOG entry, then the pair-review method. |
| 0:25 | Students do | Pairs review each other's programs with the four checks. |
| 0:40 | Explain + show | When the AI is right and how you know, with a worked example. |
| 0:55 | Lab | Students finish their programs and AI-LOG entries. Mentor spot-checks explanations. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> The AI-LOG isn't a confession of using AI. It's proof that you were in charge of it.

**Topic notes**

#### 1. The AI-LOG

`AI-LOG.md` sits in every repo, with one entry per meaningful AI interaction: the date, the prompt, what it gave, what was wrong, and what you changed. It's your learning journal and your demo-day evidence for “AI was used well”. “AI was right, verified by test X” is a perfectly good entry.

*Tip:* Link commits (“AI draft in a1b2c3d, my fix in d4e5f6a”) so the mentor can see exactly what changed.

#### 2. Pair review of AI code

Swap programs with a partner. They read your AI-written code with fresh eyes, using the four checks, and you explain any line they question. Explaining code to someone else is the fastest way to find the parts you don't really understand.

#### 3. When the AI is right, and how you know

Sometimes the AI is completely right. The point isn't to distrust everything; it's to **verify**. You know it's right when the code matches the specification, every line is explainable, it builds cleanly, and its outputs match the expected ones, including the edge cases you chose yourself.

#### 4. Week 5 checkpoint

Each student submits the 3 programs with pseudocode, prompts, AI code, their own line-by-line comments and AI-LOG entries. The mentor checks one thing above all: can the student explain every line?

**Questions students ask**

- **Is it bad if the AI made no mistakes?** Not at all. Log it as verified, and say how you verified it.

**Homework · checkpoint:** All 3 programs from Week 2, each with the pseudocode, the prompt used, the AI's code, **your own line-by-line comments**, and at least 3 AI-LOG entries.

## Week 6 — Checking AI code

*15 Feb – 19 Feb 2027.* **Goal:** Testing, reading errors, debugging, spotting wrong or unsafe code. A bug hunt on AI-written code.

### Mon, 15 Feb · Unit tests

*Week 6 · Monday*

**Topics today**

1. What a test is
2. Boundary values
3. JUnit on Android
4. Swift Testing on iOS

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show grade() with a hidden boundary bug. “Tap through the app. Does it look fine?” |
| 0:05 | Explain + show | What a test is (a quality checker on a factory line), then boundary values. |
| 0:25 | Students do | Students list the boundary inputs for their 3 programs. |
| 0:40 | Explain + show | JUnit live in Android Studio, then Swift Testing in Xcode. |
| 0:55 | Lab | Students write 4 boundary tests for one of their programs and run them. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: UI tests and red → green. |

**Say it like this**

> **A test is a quality checker on a factory line.** You write down “for 40 the answer must be Pass”, and the checker tries it every time the code changes.

**Topic notes**

#### 1. What a test is

A **test** is code that calls your code with a known input and checks the output. Run tests after every change, and a passing suite means nothing you checked has broken. Three levels: **unit tests** (one function), **UI tests** (one screen), **end-to-end tests** (whole flows on a device).

*On mobile:* All the unit tests run in seconds. Tapping through the app by hand takes minutes and still misses things.

#### 2. Boundary values

Choose inputs where behaviour changes: just below, at and just above every boundary (39, 40, 41 and 74, 75). Add special cases: zero, negative numbers, an empty list, a huge number, empty text. Most bugs hide there.

*Example:* Cart total with 0 items. A quantity of 0. ₹199 vs ₹200 for free delivery.

#### 3. JUnit on Android

Android projects have two test folders: `src/test` for unit tests that run on your laptop (fast), and `src/androidTest` for tests that need a device.

**Android:** Mark a function with `@Test` and check with `assertEquals(expected, actual)`. Run with the green ▶ next to the test, or `./gradlew test`. Failures show the expected and actual values.

#### 4. Swift Testing on iOS

Apple's modern testing framework is the default in new Xcode projects.

**iOS:** Mark a function with `@Test` and check with `#expect(grade(for: 40) == "Pass")`, which shows the actual values when it fails. `@Test(arguments: [39, 40, 41])` runs one test over many inputs. Run with ⌘U. Older projects use XCTest (`XCTAssertEqual`).

**Show on screen**

*Android · Kotlin*

```kotlin
// app/src/test/java/.../GradeTest.kt
import org.junit.Assert.assertEquals
import org.junit.Test

class GradeTest {
    @Test
    fun gradeBoundaries() {
        assertEquals("Distinction", grade(75))
        assertEquals("Pass", grade(74))
        assertEquals("Pass", grade(40))
        assertEquals("Fail", grade(39))
    }
}

// Run: the green ▶ next to the class, or  ./gradlew test
```

*iOS · Swift*

```swift
import Testing
@testable import GradeApp

@Test func gradeBoundaries() {
    #expect(grade(for: 75) == "Distinction")
    #expect(grade(for: 74) == "Pass")
    #expect(grade(for: 40) == "Pass")
    #expect(grade(for: 39) == "Fail")
}

// Run: ⌘U in Xcode, or the diamond next to the test
```

**Questions students ask**

- **Why test 39, 40 and 41 instead of random numbers?** Bugs live at the edges. >= vs > only shows a difference at exactly 40.

### Tue, 16 Feb · UI tests and red → green

*Week 6 · Tuesday*

**Topics today**

1. Red → green
2. Compose UI tests
3. XCUITest on iOS
4. What to test where

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “How would you prove the Next button really moves to question 2?” |
| 0:05 | Explain + show | Red → green, demonstrated by breaking grade() on purpose. |
| 0:25 | Students do | Students break their own function, watch the test fail, then fix it. |
| 0:40 | Explain + show | Compose UI tests live, then XCUITest. |
| 0:55 | Lab | Students write one UI test for their quiz or card screen. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: reading errors. |

**Say it like this**

> A test you've never seen fail is a smoke alarm you've never tested. Press the button once.

**Topic notes**

#### 1. Red → green

Watch a test **fail** before you trust it, because a test that has never failed might not be able to catch anything. The routine: write the test → see it red (or break the code on purpose) → fix → green. Some teams write the test **before** the code (test-driven development).

#### 2. Compose UI tests

UI tests render a screen and interact with it like a user would.

**Android:** In `src/androidTest`, `createComposeRule()` renders a composable; `onNodeWithText("Paris").performClick()` taps; `assertIsDisplayed()` checks. They run on an emulator or phone. Use `Modifier.testTag("score")` for elements without text.

#### 3. XCUITest on iOS

iOS UI tests launch the real app in the simulator and drive it.

**iOS:** `XCUIApplication().launch()`, then find elements by label (`app.buttons["Paris"].tap()`) and assert (`XCTAssertTrue(app.staticTexts["Score: 1"].exists)`). Add `.accessibilityIdentifier("score")` for stable lookups.

#### 4. What to test where

UI tests are slow and break when layouts change. Unit tests are fast and stable. So write **many unit tests** for logic, **a few UI tests** for the most important flows (log in, place an order), and use previews for quick visual checks. This is called the **test pyramid**.

**Show on screen**

*Android · Kotlin*

```kotlin
// app/src/androidTest/java/.../QuizScreenTest.kt
class QuizScreenTest {
    @get:Rule val compose = createComposeRule()

    @Test
    fun tappingCorrectAnswerAddsAPoint() {
        compose.setContent { QuizScreen() }
        compose.onNodeWithText("Paris").performClick()
        compose.onNodeWithText("Score: 1").assertIsDisplayed()
    }
}

// Runs on an emulator or phone. Slower than unit tests, so keep them few.
```

*iOS · Swift*

```swift
import XCTest

final class QuizUITests: XCTestCase {
    func testTappingCorrectAnswerAddsAPoint() {
        let app = XCUIApplication()
        app.launch()
        app.buttons["Paris"].tap()
        XCTAssertTrue(app.staticTexts["Score: 1"].exists)
    }
}

// Runs in the simulator. Slower than unit tests, so keep them few.
```

**Questions students ask**

- **Why are UI tests slow?** They start the app on an emulator or simulator and wait for each screen to draw. That's why we keep them few.

### Wed, 17 Feb · Reading errors and logs

*Week 6 · Wednesday*

**Topics today**

1. Compile errors vs runtime crashes
2. Stack traces
3. Logging and Logcat
4. Ask the AI after reading, not instead

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a red crash screen. “Don't panic. Which word in this error is the most useful?” |
| 0:05 | Explain + show | Compile errors vs crashes, then reading a stack trace from the top. |
| 0:25 | Students do | Students fix 2 broken programs using only the error message. |
| 0:40 | Explain + show | Logcat filters and Log.d (then the Xcode console), and asking AI the right way. |
| 0:55 | Lab | Students cause 3 different crashes on purpose and write the cause of each from the trace. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the debugger. |

**Say it like this**

> An error message is the app telling you exactly what hurts and where. Read it before you ask anyone, including the AI.

**Topic notes**

#### 1. Compile errors vs runtime crashes

A **compile error** stops the build: the code isn't valid (wrong type, missing bracket). The IDE underlines it in red. A **runtime crash** happens while the app runs: the code was valid but did something impossible (an empty value, an index past the end). Compile errors are cheap. Crashes reach users.

#### 2. Stack traces

When an app crashes it prints a **stack trace**: the error, then the chain of function calls that led there. Read from the top for the error type and message, then scan down for the first line in **your** code.

**Android:** In **Logcat**, look for `FATAL EXCEPTION`, then the exception (e.g. `NullPointerException`), then “Caused by:”, which is often the real reason.

**iOS:** Xcode stops at the crashing line and shows the reason in the console (e.g. “Fatal error: Index out of range”).

#### 3. Logging and Logcat

Logs are messages your app prints while running, the simplest way to see what's happening.

**Android:** `Log.d("Quiz", "score=$score")`. In Logcat, filter by package or tag (`tag:Quiz`), and by level (verbose, debug, info, warning, error).

**iOS:** `print()` for quick checks; `Logger` (from the os framework) for real apps.

*Tip:* Never log tokens, passwords or personal data (Week 4).

#### 4. Ask the AI after reading, not instead

Read the error and form your own guess first. Then give the AI the exact error, the relevant code and what you've tried, and ask for an **explanation** before a fix. Check the fix removes the cause instead of hiding the symptom.

*Example:* The AI “fixes” a null crash by adding `?: 0` everywhere. The crash goes away, but wrong values flow silently through the app.

**Questions students ask**

- **Logcat shows thousands of lines. Where do I look?** Filter by your app's package and by Error level, then search for FATAL EXCEPTION.

### Thu, 18 Feb · The debugger

*Week 6 · Thursday*

**Topics today**

1. Breakpoints
2. Step over, into, out
3. Inspecting values
4. Expected vs actual

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “The total is ₹10 too high. Where would you look first?” Collect guesses. |
| 0:05 | Explain + show | Breakpoints and stepping through a loop, live in Android Studio. |
| 0:25 | Students do | Students set a breakpoint in their own loop and step through it. |
| 0:40 | Explain + show | Inspecting values and the expected-vs-actual method, then the same in Xcode. |
| 0:55 | Lab | Students debug 3 broken programs and log expected vs actual for each. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the bug hunt. |

**Say it like this**

> **Debugging is detective work, not guessing.** A breakpoint freezes the app, so you can look inside every jar and see what's really there.

**Topic notes**

#### 1. Breakpoints

A **breakpoint** pauses the app just before a line runs. While paused, you can inspect every variable and the **call stack** (how you got here), then continue. A conditional breakpoint pauses only when something is true, e.g. `i == 39`.

**Android:** Click the gutter next to a line in Android Studio (a red dot appears), then run with the Debug button (the bug icon).

**iOS:** Click the line-number gutter in Xcode (a blue arrow appears), then run with ⌘R.

#### 2. Step over, into, out

**Step over** runs this line and stops at the next. **Step into** enters a function being called. **Step out** finishes the function and returns. **Resume** runs to the next breakpoint. Watching the variables change as you step is the Week 2 trace table, done by the computer.

#### 3. Inspecting values

While paused, hover over any variable to see its value, expand objects and lists, and evaluate expressions.

**Android:** The Variables panel, and **Evaluate Expression** (Alt+F8 / ⌥F8) to try code on the live values.

**iOS:** The Variables view, and `po score` in the console to print any value.

#### 4. Expected vs actual

A method that always works: **1.** Reproduce the bug reliably. **2.** State expected vs actual precisely. **3.** Find the first place they differ (put a breakpoint halfway, then narrow it down). **4.** Explain the cause. **5.** Fix it. **6.** Add a test so it can't come back.

*Say:* “Don't change code until you can explain the bug.”

**Questions students ask**

- **The debugger never stops at my breakpoint. Why?** You may have started the app with Run instead of Debug, or that line never runs. Check both.

### Fri, 19 Feb · Bug hunt on AI-written code

*Week 6 · Friday*

**Topics today**

1. The families of AI mistakes
2. Deprecated APIs and warnings
3. Crash shortcuts
4. Lifecycle and threading bugs

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the 5 code blocks. “Each was written by an AI. Each has a problem. You have 3 minutes.” |
| 0:05 | Explain + show | The families of AI mistakes, and deprecated APIs with warnings. |
| 0:25 | Students do | Team race round 1: find the bugs in a seeded file, with points for bug + explanation. |
| 0:40 | Explain + show | Crash shortcuts, then lifecycle and threading bugs. |
| 0:55 | Lab | Team race round 2: real AI-written code. For each bug, write the test that would have caught it. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> AI code usually **runs**. That's what makes its bugs dangerous: they hide until a real user, a real network or a rotated phone finds them.

**Topic notes**

#### 1. The families of AI mistakes

AI mistakes in mobile code fall into a few families: **deprecated APIs**, **crash shortcuts**, **off-by-one and boundary errors**, **lifecycle and threading bugs**, **invented libraries**, **unsafe “fixes”**, **logic drift** from the specification, and **happy-path-only tests**. Once you know the families, you spot them fast.

*Tip:* Before adding any library, check it exists on Maven Central / Google's Maven (Android) or the Swift Package Index (iOS), and who publishes it. Attackers register names that AI tends to invent (“slopsquatting”).

#### 2. Deprecated APIs and warnings

Deprecated code still compiles, with a warning, until a later version removes it. Treat every warning as a free bug report.

**Android:** `onBackPressed()` → `OnBackPressedDispatcher` or Compose's `BackHandler`. `Divider` → `HorizontalDivider`. Android Lint and the Kotlin compiler flag these.

**iOS:** `NavigationView` → `NavigationStack` (iOS 16). `onChange(of:) { newValue in }` → the two-parameter or no-parameter form (iOS 17).

#### 3. Crash shortcuts

Shortcuts that crash the app when data isn't what the AI assumed:

**Android:** `!!` crashes on null. `0..items.size` goes one past the end (use `items.indices`). Unchecked casts crash on unexpected JSON.

**iOS:** `!` crashes on nil. `try!` crashes when a call throws (e.g. offline). `0...items.count` goes one past the end.

#### 4. Lifecycle and threading bugs

Mobile code has to respect screens appearing, disappearing and rotating, and must never block the main thread.

**Android:** A `var` inside a composable without `remember` resets on every redraw. `GlobalScope.launch` keeps running after the screen is gone, so use `viewModelScope`. A network call on the main thread throws `NetworkOnMainThreadException`.

**iOS:** `Data(contentsOf:)` on a remote URL blocks the main thread and freezes the UI. Use `.task { }` with `URLSession`, which is cancelled automatically when the view disappears.

**Show on screen**

*Android · Kotlin*

```kotlin
// Bug hunt: each block was written by an AI. What's wrong?

// 1
val name = intent.getStringExtra("name")!!

// 2
for (i in 0..items.size) println(items[i])

// 3
@Composable
fun Counter() {
    var count = 0
    Button(onClick = { count++ }) { Text("Tapped $count times") }
}

// 4
GlobalScope.launch { questions = api.questions().results }

// 5  (build.gradle.kts)
implementation("com.quizhelper:super-quiz-kit:1.0.0")
```

*iOS · Swift*

```swift
// Bug hunt: each block was written by an AI. What's wrong?

// 1
NavigationView { QuizView() }

// 2
let url = URL(string: userInput)!

// 3
for i in 0...items.count { print(items[i]) }

// 4
let data = try! Data(contentsOf: remoteURL)

// 5
Text("Score").onChange(of: score) { newValue in print(newValue) }
```

**Questions students ask**

- **Why does count reset in the Compose example?** Compose re-runs the function on every redraw, so a plain var starts at 0 each time. remember keeps it across redraws.

**Homework · checkpoint:** Bug-hunt report: for each bug, symptom → how I found it (test / debugger / Logcat or console / warning / reading) → the fix → a test that would have caught it. Minimum 5 bugs, with at least 1 caught by a test you wrote.

## Week 7 — Building features with AI

*22 Feb – 26 Feb 2027.* **Goal:** State, navigation, APIs and ViewModels (the programme's JavaScript week, done in Kotlin and Swift). An interactive quiz or to-do app.

### Mon, 22 Feb · State and events

*Week 7 · Monday*

**Topics today**

1. State: the app's memory right now
2. Events: taps, typing, timers
3. Tap → state → screen (recomposition)
4. remember / mutableStateOf and @State

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a cricket scoreboard. “What makes the number change?” |
| 0:05 | Explain + show | State, events and tap → state → screen, with the scoreboard analogy. |
| 0:25 | Students do | Students build the score counter and predict what deleting remember / @State does. |
| 0:40 | Explain + show | remember vs rememberSaveable (rotate the phone!), then @State. |
| 0:55 | Lab | Students build the static quiz screen with AI: score + question index, then find and fix the reset bug. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: more than one screen. |

**Say it like this**

> **State is the app's memory right now**, like a scoreboard. A tap changes the state, and the screen updates itself to match.

**Topic notes**

#### 1. State: the app's memory right now

**State** is any data that can change while the app runs and affects the screen: the current question, the score, the text being typed, whether something is loading. In declarative UI the screen is a **function of state**: the same state always gives the same screen. To change the screen, change the state.

#### 2. Events: taps, typing, timers

**Events** are things that happen: a tap, typing, a timer, data arriving. Your code reacts by updating state. Mobile apps also get lifecycle events: going to the background, rotating, the keyboard opening.

**Android:** `Button(onClick = { … })`, `TextField(onValueChange = { … })`, `LaunchedEffect` for work when a screen appears.

**iOS:** `Button("Next") { … }`, `.onChange(of:)`, `.task { }`.

#### 3. Tap → state → screen (recomposition)

The one-way loop behind every interactive app: **event → state changes → the framework redraws what depends on it**. Never change the screen directly. Change the data and let the UI follow. If the screen is wrong, the state is wrong.

**Android:** Compose calls this redraw **recomposition**: it re-runs only the composables that read the changed state.

**iOS:** SwiftUI re-runs `body` for views whose state changed.

#### 4. remember / mutableStateOf and @State

Each framework needs to know which values are state.

**Android:** `var score by remember { mutableIntStateOf(0) }`. `mutableStateOf` makes changes trigger a redraw, and `remember` keeps the value across redraws. Use `rememberSaveable` to also survive rotation.

**iOS:** `@State private var score = 0`. Changing it re-runs `body`, and SwiftUI keeps it while the view is on screen.

*On mobile:* The classic AI bug: a “play again” button that resets the question but not the score. Put all the resetting in one `restart()` function.

**Show on screen**

*Android · Kotlin*

```kotlin
@Composable
fun ScoreBoard() {
    var score by remember { mutableIntStateOf(0) }   // state that survives recomposition
    Column {
        Text("Score: $score")
        Button(onClick = { score++ }) {              // event → change state
            Text("Correct!")
        }
    }
}

// Predict: what happens if you delete remember { } ?
// Predict: what happens to the score when you rotate the phone?
```

*iOS · Swift*

```swift
struct ScoreBoard: View {
    @State private var score = 0                     // state owned by this view

    var body: some View {
        VStack {
            Text("Score: \(score)")
            Button("Correct!") { score += 1 }        // event → change state
        }
    }
}

// Predict: what happens if you remove @State ?
```

**Questions students ask**

- **Why did my score reset when I rotated the phone?** Rotation recreates the screen on Android. rememberSaveable, or a ViewModel (Thursday), keeps the value.

### Tue, 23 Feb · Screens and navigation

*Week 7 · Tuesday*

**Topics today**

1. Screens and the back stack
2. Navigation on Android
3. Navigation on iOS
4. Back gestures and passing data

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open any app and tap three screens deep. “How does Back know where to go?” |
| 0:05 | Explain + show | The back stack as a pile of cards, then Navigation Compose with type-safe routes. |
| 0:25 | Students do | Students add a results screen to their quiz and navigate to it with the score. |
| 0:40 | Explain + show | NavigationStack on iOS, then back gestures and passing data. |
| 0:55 | Lab | Students handle Back on the results screen (go to start, not to the last question). |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: real data from the internet. |

**Say it like this**

> Navigation is a **pile of cards**. Opening a screen adds a card on top; Back removes it. Your job is to decide what goes on the pile, and what data each card carries.

**Topic notes**

#### 1. Screens and the back stack

Apps have many screens, and moving between them builds a **back stack**, like a pile of cards: opening a screen puts a card on top, and Back takes the top card off. Navigation code decides which screen is on top and what data it receives.

#### 2. Navigation on Android

Compose apps usually use the Navigation library.

**Android:** A `NavHost` lists every screen as a destination. `navController.navigate(Results(score = 7))` opens one, and `popBackStack()` goes back. Recent versions use **type-safe routes**: each destination is a `@Serializable` class or object, so arguments are checked by the compiler.

#### 3. Navigation on iOS

SwiftUI uses a navigation stack.

**iOS:** `NavigationStack` holds the stack. `NavigationLink(value: order)` pushes a screen, and `.navigationDestination(for: Order.self)` says which view to show for that value. Sheets (`.sheet`) are for focused tasks that slide up.

#### 4. Back gestures and passing data

Each platform has its own way back, and users expect it to work everywhere.

**Android:** The system back gesture (swipe from either edge) and **predictive back**, which previews the screen underneath. Compose's `BackHandler` intercepts it when needed, e.g. “discard this order?”.

**iOS:** Swipe from the left edge, or the back button top-left. Don't hide it.

*Tip:* Pass small things between screens (an id, a score) and load bigger data in the new screen. Don't pass whole objects through navigation.

**Questions students ask**

- **Why pass just an id instead of the whole object?** Small arguments survive process death and deep links, and the new screen always loads fresh data.

### Wed, 24 Feb · Talking to an API

*Week 7 · Wednesday*

**Topics today**

1. APIs and JSON, again
2. Making the request
3. Coroutines and async/await
4. Errors are normal

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open the API URL in the browser. “Which parts look like a question?” |
| 0:05 | Explain + show | Retrofit + kotlinx.serialization line by line, including the INTERNET permission. |
| 0:25 | Students do | Students prompt the AI for the API code and compare it with the sample. What's different? |
| 0:40 | Explain + show | Coroutines vs async/await, then error handling. Show URLSession + Codable. |
| 0:55 | Lab | Students load real questions into their quiz and handle the offline case. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: ViewModels. |

**Say it like this**

> **An API is like ordering through a delivery app.** The app places the order and keeps working while it waits. When the food arrives, the code carries on from where it paused.

**Topic notes**

#### 1. APIs and JSON, again

The quiz now loads real questions from **Open Trivia DB**: `https://opentdb.com/api.php?amount=10&type=multiple` returns 10 multiple-choice questions as JSON. Open it in a browser first to see the raw data. Its `response_code` is 0 on success; other values mean problems (no results, invalid parameter, rate limited).

*Tip:* Check `response_code` as well as the HTTP status. An API can return HTTP 200 and still report a problem in the body.

#### 2. Making the request

A networking library sends the request and turns the JSON into your own types.

**Android:** Add `` to the manifest, or every request fails. **Retrofit** describes the API as a Kotlin interface, and **kotlinx.serialization** decodes JSON into `@Serializable` data classes; `@SerialName` maps snake_case keys, and `ignoreUnknownKeys` skips fields you don't use.

**iOS:** **URLSession** fetches the data, and `Codable` with `JSONDecoder` decodes it. `CodingKeys` maps snake_case keys to Swift names.

#### 3. Coroutines and async/await

Network calls take time. If the app waited by blocking, the screen would freeze and the system might show an “app not responding” dialog. Both languages let a function **pause** while waiting, without blocking the screen.

**Android:** **Coroutines:** a `suspend fun` can pause; you launch it from a scope such as `viewModelScope.launch { … }`. Networking must never run on the main thread.

**iOS:** **async/await:** an `async throws` function is called with `try await`, usually from `.task { }`.

#### 4. Errors are normal

Requests fail all the time: no internet, a timeout, a server error, unexpected JSON. Every call needs a plan for failure: catch the error, show a clear message, and offer Retry.

**Android:** `IOException` for network problems, `HttpException` for error status codes, `SerializationException` for bad JSON.

**iOS:** `URLError` for network problems, `DecodingError` for bad JSON.

**Show on screen**

*Android · Kotlin*

```kotlin
// AndroidManifest.xml: without this line every request fails
// <uses-permission android:name="android.permission.INTERNET" />

@Serializable
data class TriviaResponse(val results: List<Question>)

@Serializable
data class Question(
    val question: String,
    @SerialName("correct_answer") val correctAnswer: String,
    @SerialName("incorrect_answers") val incorrectAnswers: List<String>,
)

interface TriviaApi {
    @GET("api.php?amount=10&type=multiple")
    suspend fun questions(): TriviaResponse
}

val json = Json { ignoreUnknownKeys = true }   // the API sends fields we don't use

val api: TriviaApi = Retrofit.Builder()
    .baseUrl("https://opentdb.com/")
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()
    .create(TriviaApi::class.java)
```

*iOS · Swift*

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

**Questions students ask**

- **My request fails with a SecurityException. Why?** The INTERNET permission is missing from AndroidManifest.xml.

### Thu, 25 Feb · ViewModels and loading/error states

*Week 7 · Thursday*

**Topics today**

1. Why a ViewModel
2. Exposing state
3. UI state as a type
4. Loading, empty and error screens

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Rotate the phone mid-quiz. “Where did my score go?” |
| 0:05 | Explain + show | Why a ViewModel, then StateFlow and collectAsStateWithLifecycle. |
| 0:25 | Students do | Students move their quiz logic into a ViewModel and rotate the phone to prove it survives. |
| 0:40 | Explain + show | UI state as a sealed interface / enum, then the four screen states. Show the iOS version. |
| 0:55 | Lab | Students add loading and error screens and test them in airplane mode. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: real-world edges. |

**Say it like this**

> The **ViewModel is the brain, the screen is the face.** The brain remembers and decides; the face just shows what the brain says.

**Topic notes**

#### 1. Why a ViewModel

A **ViewModel** is the screen's brain: it holds the state and the logic (loading questions, scoring), so the screen only draws. That makes screens simpler, and logic testable without the UI.

**Android:** A Jetpack `ViewModel` survives rotation and other configuration changes, so the quiz doesn't reload or lose its score when the phone turns.

**iOS:** An `@Observable` class plays the same role. Views that read its properties update automatically.

#### 2. Exposing state

The ViewModel exposes state; the screen observes it and redraws when it changes.

**Android:** A private `MutableStateFlow` with a public read-only `StateFlow`. The screen reads it with `collectAsStateWithLifecycle()`, which stops collecting when the app is in the background.

**iOS:** Properties of an `@Observable`, `@MainActor` class. SwiftUI tracks which properties each view reads.

#### 3. UI state as a type

Model the screen's possible situations as one type, so the screen can't be in two at once (loading **and** showing an error).

**Android:** A `sealed interface QuizUiState` with `Loading`, `Ready(questions)` and `Error(message)`; the screen uses `when (state)`.

**iOS:** An `enum State { case loading, ready([Question]), error(String) }`; the view uses `switch`.

#### 4. Loading, empty and error screens

Every network screen needs at least: **loading** (a spinner), **loaded**, **error** (what happened plus Retry) and often **empty** (a message and the next action). Users should never stare at a blank screen without knowing why.

**Android:** `CircularProgressIndicator()` for loading, and a `Button("Retry")` that calls `viewModel.load()`.

**iOS:** `ProgressView()`, and `ContentUnavailableView` (iOS 17) for empty and error states.

**Show on screen**

*Android · Kotlin*

```kotlin
sealed interface QuizUiState {
    data object Loading : QuizUiState
    data class Ready(val questions: List<Question>) : QuizUiState
    data class Error(val message: String) : QuizUiState
}

class QuizViewModel(private val api: TriviaApi) : ViewModel() {
    private val _state = MutableStateFlow<QuizUiState>(QuizUiState.Loading)
    val state: StateFlow<QuizUiState> = _state.asStateFlow()

    fun load() {
        viewModelScope.launch {                    // cancelled when the screen is gone
            _state.value = QuizUiState.Loading
            _state.value = try {
                QuizUiState.Ready(api.questions().results)
            } catch (e: IOException) {
                QuizUiState.Error("No internet connection. Try again.")
            } catch (e: HttpException) {
                QuizUiState.Error("Server error ${e.code()}. Try again later.")
            }
        }
    }
}

// In the screen:
// val state by viewModel.state.collectAsStateWithLifecycle()
// when (state) { Loading -> spinner; is Ready -> quiz; is Error -> message + Retry }
```

*iOS · Swift*

```swift
@MainActor
@Observable
final class QuizModel {
    enum State { case loading, ready([Question]), error(String) }
    var state: State = .loading

    func load() async {
        state = .loading
        do {
            state = .ready(try await loadQuestions())
        } catch {
            state = .error("No internet connection. Try again.")
        }
    }
}

// In the view:
// .task { await model.load() }
// switch model.state { case .loading: ProgressView() ... }
```

**Questions students ask**

- **Why a sealed interface instead of three booleans?** Three booleans allow impossible combinations, like loading and error at once. A sealed type allows exactly one.

### Fri, 26 Feb · Real-world edges + finish the app

*Week 7 · Friday*

**Topics today**

1. HTML-encoded text
2. Rate limits and caching
3. Shuffle once
4. Saving data on the device

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a question with &amp;quot; on screen. “Who wrote this bug, us or the API?” |
| 0:05 | Explain + show | HTML entities and rate limits with caching, one fix each. |
| 0:25 | Students do | Students fix the entities and add caching, logging both in AI-LOG. |
| 0:40 | Explain + show | Shuffle once, then on-device storage options. |
| 0:55 | Lab | Students finish the app: ≥ 3 tests, README with screenshots. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> Turn on airplane mode and try your app. Whatever the user sees then is your error handling, or the lack of it.

**Topic notes**

#### 1. HTML-encoded text

Open Trivia DB returns text encoded for web pages: `"` for a quote and `'` for an apostrophe. Shown as-is, the questions look broken. Decode the entities before display, or request another encoding (`encode=base64` or `url3986`) and decode that.

**Android:** `HtmlCompat.fromHtml(text, HtmlCompat.FROM_HTML_MODE_LEGACY).toString()` decodes entities on every Android version.

*On mobile:* The lesson: always look at real data on a real screen. AI-written code assumes clean data.

#### 2. Rate limits and caching

Open Trivia DB allows roughly one request every 5 seconds per IP address, and returns `response_code` 5 when you go over. A whole class on one Wi-Fi shares an IP, so everyone hits the limit at once. **Cache** the questions after the first load: fewer calls, offline support, faster start.

#### 3. Shuffle once

The API gives the correct answer separately from the wrong ones. If you always add it last, it's always option D. Combine and shuffle **once** when the question loads (in the ViewModel), not in the UI code, which re-runs on every redraw and would make the options jump.

**Android:** `(q.incorrectAnswers + q.correctAnswer).shuffled()`

**iOS:** `(q.incorrectAnswers + [q.correctAnswer]).shuffled()`

#### 4. Saving data on the device

A to-do app (the alternative project) saves its data on the phone. Choose storage by the shape of the data: a few settings → key-value; a list of records → a database.

**Android:** **DataStore** for settings; **Room** (SQLite with Kotlin annotations) for lists of records.

**iOS:** `UserDefaults` for settings; **SwiftData** (`@Model` classes and `@Query`) for records.

*On mobile:* Remember Week 4: to-dos are fine in normal storage, tokens and passwords are not.

**Questions students ask**

- **Why do the options jump when I tap?** You're shuffling inside the UI code, which re-runs on every redraw. Shuffle once in the ViewModel.

**Homework · checkpoint:** A working quiz or to-do app on GitHub with ≥ 3 tests, loading and error states, a README with screenshots, and AI-LOG entries for each feature. The mentor builds it from a fresh clone. If it doesn't build, it isn't done.

## Week 8 — Understanding projects

*1 Mar – 5 Mar 2027.* **Goal:** Reading, changing and documenting existing Android and iOS projects. A mini project explained line by line in a code review.

### Mon, 1 Mar · Project anatomy

*Week 8 · Monday*

**Topics today**

1. An Android project
2. An iOS project
3. Dependencies: Gradle and Swift Package Manager
4. Debug and release, build variants and schemes

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open a 40-file project. “Where would you even start?” |
| 0:05 | Explain + show | Android project anatomy, folder by folder, using the project panel's Android view. |
| 0:25 | Students do | Students find the manifest, the version catalog and MainActivity in a sample project. |
| 0:40 | Explain + show | iOS project anatomy, then dependencies and build variants/schemes. |
| 0:55 | Lab | Students add one library through the version catalog (or SPM) and explain each line they changed. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: following one tap. |

**Say it like this**

> **A project is a house, and reading it is like being a new tenant.** First learn which room is which, then you'll know where to look for anything.

**Topic notes**

#### 1. An Android project

Knowing the layout tells you where to look.

**Android:** `app/src/main/java/…` holds the Kotlin code. `res/` holds icons, strings and themes. `AndroidManifest.xml` declares the app name, permissions and first Activity. `app/build.gradle.kts` sets the application id, versions and dependencies. Tests live in `src/test` and `src/androidTest`.

#### 2. An iOS project

Xcode projects are organised differently, but hold the same kinds of things.

**iOS:** The `.xcodeproj` holds settings, targets and signing. The app folder holds the `@main` app file, views, models, `Assets.xcassets` (images, colours, app icon) and `Info.plist` (permission texts, settings). Tests live in a separate test target.

#### 3. Dependencies: Gradle and Swift Package Manager

Apps use libraries written by others, called **dependencies**. A build tool downloads the right versions.

**Android:** **Gradle**. Library versions live in the **version catalog** `gradle/libs.versions.toml`, and modules reference them as `libs.retrofit`. Click “Sync Now” after changing them.

**iOS:** **Swift Package Manager**: File → Add Package Dependencies, with versions pinned in `Package.resolved`.

#### 4. Debug and release, build variants and schemes

The same code builds in different ways: **debug** (for development: debuggable, logs on) and **release** (for users: optimised, signed for distribution).

**Android:** **Build variants** (Build → Select Build Variant). Release builds run R8 to shrink and obfuscate.

**iOS:** **Schemes** and build configurations (Debug/Release), chosen in the scheme editor.

**Show on screen**

*Android · Kotlin*

```kotlin
CanteenApp/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml     ← app name, permissions, first Activity
│   │   ├── java/com/academy/canteen/
│   │   │   ├── MainActivity.kt     ← entry point: setContent { … }
│   │   │   ├── ui/                 ← screens (composables) + ViewModels
│   │   │   └── data/               ← repositories, API, database
│   │   └── res/                    ← icons, strings, themes
│   ├── src/test/                   ← unit tests (JUnit)
│   ├── src/androidTest/            ← UI tests on a device
│   └── build.gradle.kts            ← app id, versions, dependencies
├── gradle/libs.versions.toml       ← version catalog: library versions
└── settings.gradle.kts

/** Returns the order total including 5% GST.
 *  GST is 5% for restaurant food in India. */
fun totalWithGst(subtotal: Double): Double = subtotal * 1.05
```

*iOS · Swift*

```swift
CanteenApp/
├── CanteenApp.xcodeproj    ← project settings, targets, signing
├── CanteenApp/
│   ├── CanteenApp.swift    ← @main: where the app starts
│   ├── Views/              ← screens (SwiftUI)
│   ├── Models/             ← data types, @Observable models
│   ├── Services/           ← network, storage
│   ├── Assets.xcassets     ← images, colours, app icon
│   └── Info.plist          ← permission texts, ATS settings
└── CanteenAppTests/        ← Swift Testing tests

/// Returns the order total including 5% GST.
/// GST is 5% for restaurant food in India.
func totalWithGST(_ subtotal: Double) -> Double { subtotal * 1.05 }
```

**Questions students ask**

- **Why are there two build.gradle.kts files?** One for the whole project (settings shared by modules) and one for the app module (its id, versions and dependencies).

### Tue, 2 Mar · Entry points and following a tap

*Week 8 · Tuesday*

**Topics today**

1. Where the app starts
2. Follow one tap
3. Draw the path
4. IDE navigation shortcuts

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “You've joined a team. The cart total is wrong. Which file do you open?” |
| 0:05 | Explain + show | Entry points on both platforms, then following one tap live. |
| 0:25 | Students do | Students find the entry point and first screen in a sample app. |
| 0:40 | Explain + show | Drawing the path, and IDE navigation shortcuts. |
| 0:55 | Lab | Students trace a different tap in the sample and draw its path. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: architecture. |

**Say it like this**

> Find the front door first (where the app starts), then follow one path through the house. You don't need to read every brick.

**Topic notes**

#### 1. Where the app starts

Every app has one starting point. Find it, then follow which screen appears first.

**Android:** The manifest marks the launcher Activity, usually `MainActivity`. Its `onCreate` calls `setContent { AppTheme { … } }`, which shows the first composable, often a `NavHost`.

**iOS:** The struct marked `@main` that conforms to `App`. Its `WindowGroup` shows the first view.

#### 2. Follow one tap

Pick one user action, such as tapping “Add to cart”. Follow it: the button in the screen → its `onClick` → the ViewModel function → the repository or API call → the state that changes → the UI that redraws. That single path teaches you most of the architecture.

#### 3. Draw the path

Sketch a box for each file or function and an arrow for each call: `CartScreen → viewModel.add() → CartRepository.add() → state → CartScreen redraws`. The drawing shows which parts are UI, which are logic and which are data.

#### 4. IDE navigation shortcuts

Reading code is mostly jumping around it.

**Android:** **Go to Declaration** (⌘B / Ctrl+B), **Find Usages** (⌥F7 / Alt+F7), **Search Everywhere** (Shift twice), and Back (⌘[ / Ctrl+Alt+←).

**iOS:** ⌘-click to jump to a definition, **Open Quickly** (⌘⇧O), **Find Call Hierarchy**, and Back (⌃⌘←).

**Questions students ask**

- **Where do I start in a big project?** At the entry point, then the first screen, then follow one button. Ignore everything else until you need it.

### Wed, 3 Mar · Architecture layers

*Week 8 · Wednesday*

**Topics today**

1. UI → ViewModel → Repository → data
2. Android's recommended architecture
3. MVVM on iOS
4. Reading reference apps

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Draw a restaurant: waiter, manager, storeroom. “Who should talk to the suppliers?” |
| 0:05 | Explain + show | The layers, then Android's recommended architecture with unidirectional data flow. |
| 0:25 | Students do | Students label the layers in their own quiz app. |
| 0:40 | Explain + show | MVVM on iOS, then a tour of Now in Android. |
| 0:55 | Lab | Students find one ViewModel and one repository in Now in Android and explain how they connect. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: changing code safely. |

**Say it like this**

> Layers mean each part of the app has **one job**. When something breaks, the job tells you which layer to look in.

**Topic notes**

#### 1. UI → ViewModel → Repository → data

Most well-built apps are layered. The **UI** draws state and sends events. The **ViewModel** holds state and decides what to do. The **repository** is the single place that fetches and saves a kind of data, from the network or the local database. Each layer only talks to the one below it.

*Say:* “Waiter (UI) → manager (ViewModel) → storeroom keeper (repository) → suppliers (API, database).”

#### 2. Android's recommended architecture

Google's official guide describes the same idea.

**Android:** A **UI layer** (composables + ViewModels), a **data layer** (repositories + data sources), and an optional **domain layer** for logic shared by several screens. State flows down to the UI and events flow up: **unidirectional data flow**.

#### 3. MVVM on iOS

On iOS the common pattern is **MVVM**: Model, View, ViewModel.

**iOS:** Views are SwiftUI structs; view models are `@Observable` classes; models are plain structs; services do the networking and storage. Apple's own samples often keep things simpler, which is fine for small apps.

#### 4. Reading reference apps

Read code written well on purpose. Look for the layers in it.

**Android:** **Now in Android** (github.com/android/nowinandroid): Google's full reference app, with modules for UI and data.

**iOS:** Apple's SwiftUI sample apps on developer.apple.com.

*Tip:* Clone it and run it first, then read it.

**Questions students ask**

- **Do small apps need all these layers?** Not always. But keeping UI, state and data apart pays off as soon as two people work on the same app.

### Thu, 4 Mar · Changing code safely

*Week 8 · Thursday*

**Topics today**

1. Work on a branch
2. One small change
3. Tests before and after
4. Read your own diff, and use AI as a map

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “You're new on a team and asked to change the GST rate. What could go wrong?” |
| 0:05 | Explain + show | Branch, one small change, tests before and after, live on a sample. |
| 0:25 | Students do | Students make one guided change on a branch and post their diff. |
| 0:40 | Explain + show | Reading the diff, and AI as a map, including one case where the AI points to the wrong file. |
| 0:55 | Lab | Students make an unguided change (add a field or a label) end to end. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: documenting and the live review. |

**Say it like this**

> Most real work is changing code that already exists without breaking it. The routine: **branch → small change → tests → read the diff**.

**Topic notes**

#### 1. Work on a branch

Before changing a project, create a branch: `git switch -c feature/show-price`. Main stays working and your experiment is isolated. If it goes wrong, switch back and delete the branch. This matters most before accepting AI changes, which can touch many files at once.

#### 2. One small change

Change one thing you can describe in one sentence, such as “show the item price in each cart row”. Small changes are easy to review, test and undo. Resist fixing unrelated things you notice: write them down for a separate change.

#### 3. Tests before and after

Run the tests **before** you start, to know the baseline (some may already fail), and **after**, to see what you broke. Any new failures are yours. Then add a test for the new behaviour.

**Android:** `./gradlew test`, or right-click the test folder → Run.

**iOS:** ⌘U.

#### 4. Read your own diff, and use AI as a map

Before committing, read `git diff` line by line: only the intended files, no debug logs, no secrets, no accidental reformatting. AI is useful as a map (“where is the cart total calculated?”), but it can name files that don't exist, so open the file and search for the function before trusting it.

*On mobile:* If `libs.versions.toml`, `build.gradle.kts` or `project.pbxproj` changed, understand why.

**Questions students ask**

- **Can I trust the AI's map of the project?** Use it as a starting point. Open the file and confirm the code is really there.

### Fri, 5 Mar · Documenting + the live code review

*Week 8 · Friday*

**Topics today**

1. Doc comments: KDoc and Swift ///
2. A README that works
3. Comments explain why
4. The code-review checklist and the live review

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show two comments: “// multiply by 1.05” and “// GST is 5% for restaurant food”. Which helps? |
| 0:05 | Explain + show | Doc comments, README structure, and comments that explain why. |
| 0:25 | Students do | Students document their Week 7 app and write the README. |
| 0:40 | Explain + show | The review checklist, then a demo live review with a volunteer. |
| 0:55 | Lab | Live reviews begin: 5 minutes each in breakout rooms with co-mentors. |
| 1:10 | Recap + doubts | Recap of Month 2. Doubts. Homework set. |

**Say it like this**

> **Documenting is leaving labels for the next tenant**: what each room is for, and which tap sticks. The next tenant might be you, in three months.

**Topic notes**

#### 1. Doc comments: KDoc and Swift ///

Documentation comments above a function or class show up when you hover over it, and tools can build reference docs from them. Describe what it does, its parameters, its result, and any surprises.

**Android:** **KDoc**: `/** … */`, with `@param subtotal` and `@return`.

**iOS:** `///`, with `- Parameter subtotal:` and `- Returns:`.

#### 2. A README that works

The front page of every repo: what the app does (a line and a screenshot), how to run it (requirements, steps, keys needed), the structure, features, known issues, and credits including AI usage. A good README lets a stranger run your app in 10 minutes.

*On mobile:* State the minimum versions (minSdk, iOS version), and how to supply backend keys without committing them.

#### 3. Comments explain why

Good code shows **what** it does through clear names. Comments explain **why**: business rules (“GST is 5% on restaurant food”), workarounds (“the API returns HTML entities, so decode here”), decisions (“shuffle in the ViewModel so options don't jump”). An outdated comment is worse than none.

#### 4. The code-review checklist and the live review

The checklist: explainable code, clear names, no warnings, edge cases (empty list, offline, rotation), nothing from the Week 4 unsafe list, tests pass, AI parts logged. In the live review, the student presents their app, the mentor points at three lines (“what does this do? what if I changed X?”) and asks for one small change made live.

*Say:* The method: “I'm looking for… here it is… this line does… if I change it, I expect… let's run it.”

**Questions students ask**

- **What if I can't explain an AI-written line in the review?** That's exactly what the review is for. Trace it, and rewrite it more simply if you need to.

**Homework · checkpoint:** **Month 2 live code review:** present your Week 7 app, explain any 3 lines the mentor picks, and make one small change live. Reviews run as 5-minute slots in breakout rooms today and in the recap slots of Week 9.

---

Next: [Month 3 — Real project (Weeks 9–12)](Month-3-Real-Project.md)
