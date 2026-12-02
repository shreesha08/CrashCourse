# Month 1 — Foundations (Weeks 1–4)

> Part of the [Code + AI Crash Course mobile teaching plan](README.md). Classes run Mon–Fri, 1 h 20 min each. Every topic is explained for **Android** (Kotlin, Jetpack Compose, Android Studio) and **iOS** (Swift, SwiftUI, Xcode). The same content, with a calendar and search, is in [course-site.html](course-site.html).

Read and observe real Android and iOS code. **No AI this month.** Students learn to read code, predict what a change will do and check whether they were right, so that in Month 2 they can judge what AI writes. The daily habit is **Predict → Change → Observe → Explain**.

## This month

| Week | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| **1. Design** | 11 Jan: [How an app gets planned](#mon-11-jan--how-an-app-gets-planned) | 12 Jan: [Design systems: Material 3 and Apple HIG](#tue-12-jan--design-systems-material-3-and-apple-hig) | 13 Jan: [Screens, fingers and safe areas](#wed-13-jan--screens-fingers-and-safe-areas) | 14 Jan: [Design → code: boxes in Compose and SwiftUI](#thu-14-jan--design--code-boxes-in-compose-and-swiftui) | 15 Jan: [Read a real screen + Week 1 checkpoint](#fri-15-jan--read-a-real-screen--week-1-checkpoint) |
| **2. Pseudo programming** | 18 Jan: [Algorithms and flowcharts](#mon-18-jan--algorithms-and-flowcharts) | 19 Jan: [Variables and kinds of data](#tue-19-jan--variables-and-kinds-of-data) | 20 Jan: [Conditions and the boundary bug](#wed-20-jan--conditions-and-the-boundary-bug) | 21 Jan: [Loops and trace tables](#thu-21-jan--loops-and-trace-tables) | 22 Jan: [Functions + the bridge to apps](#fri-22-jan--functions--the-bridge-to-apps) |
| **3. Hosting** | 25 Jan: [How the internet finds your app](#mon-25-jan--how-the-internet-finds-your-app) | 26 Jan (holiday): [APIs, JSON and the backend](#tue-26-jan--apis-json-and-the-backend) | 27 Jan: [Git by hand](#wed-27-jan--git-by-hand) | 28 Jan: [GitHub, CI and reading a workflow](#thu-28-jan--github-ci-and-reading-a-workflow) | 29 Jan: [Build, sign, ship: how an app goes live](#fri-29-jan--build-sign-ship-how-an-app-goes-live) |
| **4. Security** | 1 Feb: [Passwords, hashing and tokens](#mon-1-feb--passwords-hashing-and-tokens) | 2 Feb: [Storing secrets on the phone](#tue-2-feb--storing-secrets-on-the-phone) | 3 Feb: [HTTPS and data on the move](#wed-3-feb--https-and-data-on-the-move) | 4 Feb: [Anything in the app is public](#thu-4-feb--anything-in-the-app-is-public) | 5 Feb: [MASVS + the spot-the-unsafe-code gate](#fri-5-feb--masvs--the-spot-the-unsafe-code-gate) |

## Week 1 — Design

*11 Jan – 15 Jan 2027.* **Goal:** How apps are planned, UI and layout, how a design becomes code. Students read real Compose and SwiftUI screens and watch each change show up.

### Mon, 11 Jan · How an app gets planned

*Week 1 · Monday*

**Topics today**

1. Problem → user → screens → user flow
2. Wireframe, mockup, prototype
3. Sketching screens and the thumb zone
4. Figma: frames, layers, components, reading a design

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open WhatsApp. Type in chat: how many boxes do you see on screen, from top to bottom? |
| 0:05 | Explain + show | Problem → user → screens → flow for the canteen app, drawn on the whiteboard. |
| 0:25 | Students do | Students sketch 3 screens (menu, cart, order status) on paper and post a photo. |
| 0:40 | Explain + show | Open the canteen design in Figma: frames, layers, components, and reading spacing and colours. |
| 0:55 | Lab | Pairs compare their sketches with the Figma design and list 5 differences. |
| 1:10 | Recap + doubts | Recap: plan before code. Doubts. Tomorrow: why Android and iPhone apps look different. |

**Say it like this**

> **Every screen is boxes inside boxes, like a tiffin carrier.** The whole carrier is the screen. Boxes stacked top to bottom are a **column**; side by side, a **row**.
>
> A **design** is the plan drawn before cooking. **Code** is the cooking. Android and iOS cook the same plan with different ingredients.

**Topic notes**

#### 1. Problem → user → screens → user flow

Every app starts as a problem for a specific person, not as a screen. Write the problem in one sentence: “Hostel students lose 20 minutes queuing at the canteen.” Describe the user: hungry, on a phone, between lectures, maybe on weak mobile data. Only then list the screens, and the **user flow**: the path of taps from opening the app to reaching the goal.

*On mobile:* Phones are used one-handed, in short bursts, outdoors and on patchy networks. The main task should take three taps or fewer.

*Example:* Open app → Menu → tap “Masala Dosa” → Cart → Place order → “Ready in 8 min”.

#### 2. Wireframe, mockup, prototype

A **wireframe** is a grey-box sketch: where things go, with no real colours or fonts. A **mockup** is the final look. A **prototype** is a mockup you can tap through. Teams agree on the wireframe first because changing a box on paper takes a minute, while changing coded screens takes days.

*On mobile:* Draw at real phone size: about 360–412 dp wide for most Android phones and about 390 points for a modern iPhone. Then you can see what fits without scrolling.

#### 3. Sketching screens and the thumb zone

Sketch on paper first. It's fast, nobody gets attached to it, and it forces you to think about content instead of colours. Draw the phone outline, then the boxes: top bar, content, bottom navigation. Label what each box shows and what a tap does, and draw arrows between screens.

*On mobile:* On large phones the bottom-middle of the screen is easiest to reach with a thumb. Put main actions (Add to cart, Place order) at the bottom, not in the top corners.

*Say:* “Ugly is fine. If you can't sketch it, you can't build it.”

#### 4. Figma: frames, layers, components, reading a design

**Figma** is the design tool most app teams use, free for students and teachers. A **frame** is one screen at phone size. **Layers** are the boxes inside it, nested like the code will be. **Components** are reusable parts: change the main one and every copy updates. To read a design, select a layer and look at the right-hand panel for size, colour, font and spacing (hold Alt/Option and hover over another layer to see the gap).

*On mobile:* Designs are measured in dp (Android) or points (iOS), not pixels. A 16 gap in Figma becomes `Modifier.padding(16.dp)` in Compose and `.padding(16)` in SwiftUI: the same number. Figma has official kits for both platforms: Google's Material 3 Design Kit and Apple's iOS design resources.

**Questions students ask**

- **Do I need to learn Figma?** Only enough to read a design: spacing, colours and font sizes. Designing isn't the goal. Translating a design into boxes is.

### Tue, 12 Jan · Design systems: Material 3 and Apple HIG

*Week 1 · Tuesday*

**Topics today**

1. Why design systems exist
2. Material 3 on Android
3. Apple's Human Interface Guidelines
4. Type scale, colour tokens and the 8-point grid

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the same app (e.g. Instagram) on an Android phone and an iPhone. Type 3 differences in chat. |
| 0:05 | Explain + show | Why design systems exist, then Material 3 vs HIG side by side: navigation, back behaviour, buttons, icons. |
| 0:25 | Students do | Students open 2 apps on their own phone and name which system each follows. |
| 0:40 | Explain + show | Type scale, colour tokens and the 8-point grid, shown in a real app screenshot. |
| 0:55 | Lab | Students mark up a screenshot: label the text sizes, colours and spacing. |
| 1:10 | Recap + doubts | Recap: each platform has its rules. Doubts. Tomorrow: fingers, screens and safe areas. |

**Say it like this**

> Google and Apple each publish rules for how apps should look and behave, like **driving on the left in India**. Nothing stops you breaking the rule, but everyone else expects it.

**Topic notes**

#### 1. Why design systems exist

A **design system** is a shared set of rules and ready-made parts: colours, fonts, spacing, icons, buttons. It keeps screens consistent and lets teams move fast. Users benefit too: a switch looks like a switch in every app, so nobody relearns basic controls.

*On mobile:* Each platform ships its own: Google's **Material Design 3** for Android and Apple's **Human Interface Guidelines (HIG)** for iOS. Using the platform's standard components gives you correct behaviour, accessibility and dark mode for free.

#### 2. Material 3 on Android

Material 3 patterns: a **navigation bar** at the bottom (3–5 destinations), a **top app bar**, a **floating action button (FAB)** for the single most important action, cards, chips, and **dynamic colour**, where Android 12+ can take the app's colours from the user's wallpaper.

**Android:** Jetpack Compose's Material 3 library gives these directly: `Scaffold`, `TopAppBar`, `NavigationBar`, `FloatingActionButton`, `Card`. Dynamic colour comes from `dynamicLightColorScheme(context)` on Android 12+.

#### 3. Apple's Human Interface Guidelines

HIG patterns: a **tab bar** at the bottom for top-level sections, a **navigation stack** for drilling into details (large title, back button top-left, swipe from the left edge to go back), **sheets** that slide up for focused tasks, and **SF Symbols**, Apple's library of thousands of icons that match the system font.

**iOS:** SwiftUI gives these directly: `TabView`, `NavigationStack`, `.sheet`, and `Image(systemName: "cart")` for SF Symbols.

*On mobile:* An app that copies Android patterns onto iPhone (or the reverse) feels foreign to users. Follow each platform's own rules.

#### 4. Type scale, colour tokens and the 8-point grid

A **type scale** is a fixed set of named text sizes (headline, title, body, label), so text never gets random sizes. **Colour tokens** are colours named by their job (primary, surface, on-surface, error) instead of by hex value. An **8-point grid** means spacing in multiples of 8 (8, 16, 24, 32, with 4 for tight spots).

**Android:** `MaterialTheme.typography.titleLarge`, `bodyMedium`; colours from `MaterialTheme.colorScheme.primary`.

**iOS:** `.font(.title)`, `.headline`, `.body`, `.caption`, which grow with the user's Dynamic Type setting.

**Questions students ask**

- **Why does iOS look different from Android?** Different companies with different rules, and users expect apps to follow their own phone's rules.
- **Can one app follow both?** Native apps follow their own platform. Cross-platform apps often use one style with small tweaks per platform.

### Wed, 13 Jan · Screens, fingers and safe areas

*Week 1 · Wednesday*

**Topics today**

1. dp and points: why not pixels
2. Touch targets and the thumb
3. Safe areas, system bars and edge-to-edge
4. Dark mode and semantic colours

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Hold up two phones of different sizes. “Why does the same app look the same size on both?” |
| 0:05 | Explain + show | dp, points and sp, then touch targets: measure a real button on screen. |
| 0:25 | Students do | Students find one too-small button in an app they use and post a screenshot. |
| 0:40 | Explain + show | Safe areas and edge-to-edge, then dark mode with semantic colours. |
| 0:55 | Lab | Students switch their phone to dark mode, check 3 apps, and note what breaks. |
| 1:10 | Recap + doubts | Recap: design for fingers, notches and both themes. Doubts. Tomorrow: real code. |

**Say it like this**

> **Design for the thumb, not the mouse.** A phone is held in one hand, used in sunlight and in the dark, on screens of every size. Good mobile design works in all of those.

**Topic notes**

#### 1. dp and points: why not pixels

Phones have very different pixel densities. If we sized things in pixels, a button would be tiny on a sharp screen and huge on a cheap one. So we use units that look the same everywhere: **dp** (density-independent pixels) on Android and **points** on iOS. Text on Android uses **sp**, which also grows with the user's font-size setting.

**Android:** `16.dp` for sizes and spacing, `16.sp` for text.

**iOS:** Plain numbers in SwiftUI are points: `.padding(16)`, `.frame(width: 44)`.

#### 2. Touch targets and the thumb

Fingers are imprecise. Material says anything tappable should be at least **48 × 48 dp**, and Apple says at least **44 × 44 points**. The icon can look smaller, but the tappable area can't be. Leave space between tap targets so people don't hit the wrong one.

**Android:** Material components like `IconButton` already have a 48 dp touch area.

**iOS:** Standard SwiftUI buttons get correct tap areas, and `.contentShape(Rectangle())` makes a whole row tappable.

#### 3. Safe areas, system bars and edge-to-edge

The **safe area** is the part of the screen not covered by the status bar, the camera cut-out or Dynamic Island, the gesture bar or the home indicator. Content must stay inside it, even if backgrounds can stretch to the edges.

**Android:** Apps targeting Android 15 are drawn **edge-to-edge** by default, behind the system bars. In Compose, `Scaffold` passes `innerPadding` to keep content clear; use it.

**iOS:** SwiftUI keeps content inside the safe area automatically. Backgrounds can extend with `.ignoresSafeArea()`.

#### 4. Dark mode and semantic colours

Both platforms have a system-wide dark mode, and apps should follow it. **Semantic colours** are named by purpose (“text on surface”, “secondary text”, “background”), and each has a light and a dark value, so the app switches automatically. Hard-coded black text vanishes on a dark background.

**Android:** Read colours from `MaterialTheme.colorScheme`, and provide both light and dark schemes in your theme (Android Studio's template does this for you).

**iOS:** `Color.primary`, `.secondary` and `Color(.systemBackground)` adapt by themselves. Preview dark mode with `.preferredColorScheme(.dark)`.

**Questions students ask**

- **Why is dp different from px?** A pixel is a physical dot, and phones have very different numbers of dots per inch. dp keeps sizes physically similar on every phone.

### Thu, 14 Jan · Design → code: boxes in Compose and SwiftUI

*Week 1 · Thursday*

**Topics today**

1. Composables and views are the boxes
2. Column, Row, Box ↔ VStack, HStack, ZStack
3. Modifiers: order matters on both platforms
4. Previews and Predict → Change → Observe

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the profile card running on both platforms. “Where in the code is the gap between photo and name?” |
| 0:05 | Explain + show | Composables and views, then the three containers, mapped line by line to the boxes on screen. |
| 0:25 | Students do | Predict → Change → Observe drills 1–2: students vote, then you change it live. |
| 0:40 | Explain + show | Modifier order on both platforms, then previews. |
| 0:55 | Lab | Students edit the card in Android Studio (Mac owners: Xcode too): 5 changes, predicting each first. |
| 1:10 | Recap + doubts | Recap: every box is a line of code. Doubts. Tomorrow: inspecting real screens. |

**Say it like this**

> Each line of code describes one box. Change a line, the preview redraws, and you check your prediction. **Your prediction is the experiment; the preview is the result.**

**Topic notes**

#### 1. Composables and views are the boxes

In code, every box on screen is a small function or struct that describes what to draw. Jetpack Compose calls them **composables**, and SwiftUI calls them **views**. Both are **declarative**: you describe what the screen should look like for the current data, and the framework works out how to draw it and update it.

**Android:** A composable is a Kotlin function marked `@Composable`: `Text`, `Image`, `Button`, `Card`.

**iOS:** A view is a struct with a `body`: `Text`, `Image`, `Button`.

*Say:* “We don't tell the phone how to draw. We describe the result, like ordering food instead of cooking it.”

#### 2. Column, Row, Box ↔ VStack, HStack, ZStack

Three containers do most of the layout: **vertical**, **horizontal** and **layered** (one on top of another). **Spacing** is the gap between children. **Padding** is space inside a box's own edge. **Alignment** decides where children sit.

**Android:** `Column`, `Row`, `Box`. Gaps with `verticalArrangement = Arrangement.spacedBy(12.dp)`; alignment with `horizontalAlignment`.

**iOS:** `VStack`, `HStack`, `ZStack`. `VStack(alignment: .leading, spacing: 12)`.

#### 3. Modifiers: order matters on both platforms

Both frameworks change a box with **modifiers**: padding, size, background, border, tap handling. Each modifier wraps the result of the one before it, so **order changes the outcome**. This is one of the few ideas that's almost identical on both platforms.

**Android:** `Modifier.padding(16.dp).background(Color.Yellow)` paints only the inner area yellow. `Modifier.background(Color.Yellow).padding(16.dp)` paints the padding yellow too.

**iOS:** `Text("Hi").padding().background(.yellow)` gives a big yellow box; `.background(.yellow).padding()` gives a tight one with space around it.

#### 4. Previews and Predict → Change → Observe

Both IDEs draw a screen next to its code without running the whole app. That's what makes mobile great for learning by observing. The habit for Month 1: before every change, say what you think will happen, make **one** change, and look. If you were wrong, find out why before moving on.

**Android:** A composable marked `@Preview` renders in Android Studio's design pane. **Live Edit** can push changes to a running emulator.

**iOS:** The `#Preview` block renders in Xcode's canvas, and can show several devices, dark mode and large text side by side.

**Show on screen**

*Android · Kotlin*

```kotlin
@Composable
fun ProfileCard() {
    Card(modifier = Modifier.padding(16.dp)) {
        Column(
            modifier = Modifier.padding(24.dp),                 // space inside the card
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.spacedBy(12.dp)   // 12 dp gaps
        ) {
            Icon(
                imageVector = Icons.Filled.AccountCircle,
                contentDescription = null,
                modifier = Modifier.size(64.dp),
                tint = MaterialTheme.colorScheme.primary
            )
            Text("Asha Naik", style = MaterialTheme.typography.titleLarge)
            Text("Class 12 · Panaji", color = MaterialTheme.colorScheme.onSurfaceVariant)
        }
    }
}

@Preview(showBackground = true)
@Composable
fun ProfileCardPreview() { ProfileCard() }

// Predict, then change:
// 1. Column → Row (Row uses verticalAlignment + horizontalArrangement)
// 2. spacedBy(12.dp) → spacedBy(40.dp)
// 3. Modifier.padding(16.dp).background(Color.Yellow)
//    vs Modifier.background(Color.Yellow).padding(16.dp)
```

*iOS · Swift*

```swift
struct ProfileCard: View {
    var body: some View {
        VStack(spacing: 12) {                       // a vertical column, 12 pt gaps
            Image(systemName: "person.crop.circle.fill")
                .font(.system(size: 64))
                .foregroundStyle(.tint)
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

// Predict, then change:
// 1. VStack → HStack
// 2. spacing: 12 → spacing: 40
// 3. Move .padding(24) below .background(...)
```

**Questions students ask**

- **Why does moving padding change the size?** Each modifier wraps the result of the one before, so order changes what gets painted.
- **Why are Compose and SwiftUI so similar?** They're both declarative UI frameworks from the same era. Learn the idea once and you can read both.

### Fri, 15 Jan · Read a real screen + Week 1 checkpoint

*Week 1 · Friday*

**Topics today**

1. Inspecting a running app
2. Text, images and icons
3. Lists on screen (recognise only)
4. Week 1 checkpoint: the box tree

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a broken layout (text cut off). “How do we find which box is wrong?” |
| 0:05 | Explain + show | Layout Inspector and View Hierarchy on a real screen, then text, images and icons. |
| 0:25 | Students do | Students inspect their own card and find the size of 3 boxes. |
| 0:40 | Explain + show | Lists: recognise the LazyColumn / List pattern in a real screen. |
| 0:55 | Lab | Students start the box-tree homework in pairs. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> This week you learned to **see** an app as boxes, and to find each box in code. That's the foundation for everything else.

**Topic notes**

#### 1. Inspecting a running app

When a layout looks wrong, inspect the running app instead of guessing from the code.

**Android:** **Layout Inspector** in Android Studio shows the live tree of composables, with each one's size and modifiers. Click a box on screen and it highlights the code.

**iOS:** Xcode's **Debug View Hierarchy** shows an exploded 3D view of the running screen. In the Preview canvas, selecting a view highlights its code.

#### 2. Text, images and icons

Most screens are text, images and icons. Images need a size and a scaling rule (fit inside, or fill and crop). Icons come from the platform's library so they match the system style. Every meaningful image needs a description for screen readers.

**Android:** `Image(painterResource(R.drawable.dosa), contentDescription = "Masala dosa", contentScale = ContentScale.Crop)`; icons from `Icons.Filled.*` (Material Symbols).

**iOS:** `Image("dosa").resizable().scaledToFill()` with `.accessibilityLabel("Masala dosa")`; icons from SF Symbols.

#### 3. Lists on screen (recognise only)

Most apps are mostly lists: chats, orders, products. A list screen is one row design repeated for every item in the data. We'll build lists properly later. Today, just recognise the pattern in code.

**Android:** `LazyColumn { items(orders) { order -> OrderRow(order) } }`. “Lazy” means it only builds the rows currently on screen.

**iOS:** `List(orders) { order in OrderRow(order: order) }`, which is also lazy.

#### 4. Week 1 checkpoint: the box tree

Students take one screen from an app on their phone and draw its **box tree**: which boxes are columns, which are rows, where the padding and spacing are. Then they rebuild it by **editing** the profile-card sample. This proves they can read a design and map it to code, which is the skill the whole of Month 1 builds on.

*Tip:* Mark the work on the tree, not on pixel-perfect looks.

**Questions students ask**

- **Do we need to know how to make lists yet?** No, just recognise them. We build lists properly in Week 7.

**Homework · checkpoint:** Pick one screen of any app on your phone. Sketch its box tree on paper, then rebuild it by **editing** the profile-card sample (Android Studio, or Xcode on a Mac). Submit before/after screenshots with one sentence per change: what I changed → what I predicted → what happened.

## Week 2 — Pseudo programming

*18 Jan – 22 Jan 2027.* **Goal:** Logic, flowcharts, pseudocode, variables, conditions, loops, functions. Students trace Kotlin and Swift line by line and predict changes.

### Mon, 18 Jan · Algorithms and flowcharts

*Week 2 · Monday*

**Topics today**

1. An algorithm is a recipe
2. Flowchart symbols
3. Pseudocode words
4. Tracing a flowchart by hand

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Write the steps to make chai” in chat. Show how vague most steps are for a computer. |
| 0:05 | Explain + show | Algorithms and the 4 flowchart shapes: draw “make chai” together. |
| 0:25 | Students do | Students draw a flowchart for crossing a road and share 2 in chat. |
| 0:40 | Explain + show | Pseudocode words, then the pass-count example. Trace it by hand together. |
| 0:55 | Lab | Students write pseudocode for “count how many students passed” and trace it with 3 inputs. |
| 1:10 | Recap + doubts | Recap: computers follow steps exactly. Doubts. Tomorrow: variables. |

**Say it like this**

> **A program is a recipe, and the computer is a cook who does exactly what's written: nothing more, nothing less.**

**Topic notes**

#### 1. An algorithm is a recipe

An **algorithm** is a precise list of steps that solves a problem and always finishes. Precise means no guessing: “add some sugar” isn't an algorithm, but “add 2 teaspoons of sugar” is. Every app feature is an algorithm underneath: calculating a bill, sorting a list, checking a password.

*Example:* Order total: for each item, multiply price by quantity; add them up; add 5% GST; round to 2 decimal places.

#### 2. Flowchart symbols

A **flowchart** draws an algorithm so you can see its branches and loops. **Oval** = start/end. **Rectangle** = a step. **Diamond** = a yes/no question with two labelled exits. **Parallelogram** = input or output. **Arrows** = order. Every diamond needs both exits labelled, and every path must reach End.

*Tip:* Draw on paper, or use draw.io (diagrams.net), which is free in the browser.

#### 3. Pseudocode words

**Pseudocode** is structured English with a few fixed words, so the logic is unambiguous: **SET** (store), **IF / ELSE** (decide), **FOR EACH / WHILE** (repeat), **INPUT**, **PRINT**, **RETURN**. Indent what belongs inside an IF or a loop. There's no official standard, so consistency matters more than the exact words.

*On mobile:* In Week 5 an AI turns your pseudocode into Kotlin or Swift. Clearer pseudocode means better code that's easier to check.

#### 4. Tracing a flowchart by hand

To check a flowchart, run it yourself with real inputs: put your finger on Start, follow the arrows, and write down every value as it changes. Try normal inputs, edge inputs (exactly 40) and odd ones (an empty list). If any path never reaches End, or gives a wrong answer, you've found a bug before writing a single line of code.

**Show on screen**

```text
SET marks TO [72, 45, 88, 91, 30]
SET passed TO 0
FOR EACH m IN marks
    IF m >= 40 THEN
        ADD 1 TO passed
PRINT "Passed: " + passed

Flowchart symbols
  oval          start / end
  rectangle     a step ("ADD 1 TO passed")
  diamond       a yes/no decision ("m >= 40?")
  parallelogram input or output ("PRINT")
```

**Questions students ask**

- **Is pseudocode a real language?** No. It's plain English with a few fixed words, so anyone can read the logic before we pick Kotlin or Swift.

### Tue, 19 Jan · Variables and kinds of data

*Week 2 · Tuesday*

**Topics today**

1. Variables are labelled jars
2. val / var and let / var
3. Types: numbers, text, true/false, lists
4. Null safety: the “maybe empty” jar

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “What does your phone need to remember while you play a game?” Collect answers: score, lives, level… |
| 0:05 | Explain + show | Variables as jars, then val/var and let/var. |
| 0:25 | Students do | Students run small snippets at play.kotlinlang.org (or Swift Playground) and predict each output first. |
| 0:40 | Explain + show | Types and type inference, then null safety and the “maybe empty” jar. |
| 0:55 | Lab | Students fix 5 snippets that don't compile because of type or null mistakes, explaining each one. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: making decisions. |

**Say it like this**

> A **variable** is a labelled jar. `var passed = 0` puts 0 in the jar labelled *passed*. A `?` on the type means the jar might be empty, and the language makes you check before you use it.

**Topic notes**

#### 1. Variables are labelled jars

A **variable** is a named place in memory that holds one value. Name it for what it holds (`totalPrice`, not `x`). **Assignment** replaces the old value, because a jar holds one thing at a time. Reading a variable doesn't empty it.

*Example:* On a quiz screen, `score`, `currentQuestion` and `secondsLeft` are variables, and the screen always shows their current values.

#### 2. val / var and let / var

Both languages separate values that never change from values that can.

**Android:** Kotlin: `val maxSeats = 40` can't change; `var count = 0` can.

**iOS:** Swift: `let maxSeats = 40` can't change; `var count = 0` can.

*Tip:* Prefer `val`/`let`. When the compiler knows something never changes, it stops you changing it by accident. Android Studio and Xcode both suggest it when a `var` is never changed.

#### 3. Types: numbers, text, true/false, lists

Every value has a **type**, and the type decides what you can do: numbers add, text joins, true/false decides IFs, lists hold many values in order. Both languages work out the type from the first value (**type inference**) and refuse to mix types by accident.

**Android:** `Int`, `Double`, `String`, `Boolean`, `List`.

**iOS:** `Int`, `Double`, `String`, `Bool`, `[Int]`.

#### 4. Null safety: the “maybe empty” jar

Sometimes a value might be missing: a user with no profile photo, a search with no result. Kotlin and Swift both mark this in the type with `?`: `String?` means “text, or nothing”. The compiler then forces you to handle the nothing case, which prevents the most common crash in older languages.

**Android:** `val photo: String? = null`; use `photo ?: "default.png"` or `photo?.length`.

**iOS:** `let photo: String? = nil`; use `photo ?? "default.png"` or `if let photo { … }`.

**Questions students ask**

- **Why would anything be null?** Real data has gaps: no photo, no middle name, no internet result. Null safety makes you decide what to do in that case instead of crashing.

### Wed, 20 Jan · Conditions and the boundary bug

*Week 2 · Wednesday*

**Topics today**

1. if / else
2. Comparison and logic operators
3. The boundary bug
4. when (Kotlin) and switch (Swift)

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Free delivery above ₹199. Is ₹199 free?” Vote in chat. |
| 0:05 | Explain + show | if/else, then the operators, in Kotlin and Swift side by side. |
| 0:25 | Students do | Students predict the output of 5 conditions, then run them. |
| 0:40 | Explain + show | The boundary bug, then when / switch. |
| 0:55 | Lab | Students write a delivery-fee rule with 3 bands and test the edges (199, 200, 499, 500). |
| 1:10 | Recap + doubts | Recap: test the edges. Doubts. Tomorrow: loops. |

**Say it like this**

> **Condition** = a fork in the road: “*if* the milk is boiling, turn off the gas, *otherwise* wait.” Bugs love the exact spot where the road splits.

**Topic notes**

#### 1. if / else

A **condition** chooses which steps run. IF the test is true, run the first block; ELSE run the other. ELSE IF chains several tests from top to bottom, and the first true one wins. Every possible input should land in exactly one branch.

**Android:** `if (marks >= 40) { … } else { … }`. In Kotlin, `if` can also give a value: `val result = if (marks >= 40) "Pass" else "Fail"`.

**iOS:** `if marks >= 40 { … } else { … }`, with no brackets around the condition.

#### 2. Comparison and logic operators

Comparisons give true or false: `==` equal, `!=` not equal, ``, `=`. Note that `=` means “store” and `==` means “compare”. Combine conditions with `&&` (and), `||` (or) and `!` (not): `age >= 16 && hasLaptop`.

#### 3. The boundary bug

“40 and above passes” is `>= 40`. Writing `> 40` fails exactly the student who scored 40. Mistakes at the edge like this are some of the most common real bugs, and AI makes them too.

*Example:* “Free delivery above ₹199”: is an order of exactly ₹199 free? The code must match the business rule word for word.

#### 4. when (Kotlin) and switch (Swift)

When there are many cases, a chain of if/else gets messy. Both languages have a cleaner form that checks one value against many cases, top to bottom.

**Android:** `when { marks >= 75 -> "Distinction"; marks >= 40 -> "Pass"; else -> "Fail" }`.

**iOS:** `switch marks { case 75...: "Distinction" case 40..&lt;75: "Pass" default: "Fail" }`. Swift insists every possible value is covered.

**Questions students ask**

- **Why does Swift complain my switch isn't exhaustive?** Swift makes you cover every possible value, so no input can fall through unnoticed. Add a default case.

### Thu, 21 Jan · Loops and trace tables

*Week 2 · Thursday*

**Topics today**

1. for-each loops
2. Ranges and the off-by-one bug
3. while loops and loops that never end
4. Trace tables

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the pass-count program. “What does it print?” Everyone answers before you run it. |
| 0:05 | Explain + show | for-each loops and ranges, then fill in the trace table together. |
| 0:25 | Students do | Students trace a second version by hand with a different list, then run it to check. |
| 0:40 | Explain + show | Off-by-one: 0..size vs 0 until size, and while loops. |
| 0:55 | Lab | Boundary drill: add 40 and change >= to >. Predict, run, explain. Then 2 more puzzles. |
| 1:10 | Recap + doubts | Recap: tracing shows why. Doubts. Tomorrow: functions. |

**Say it like this**

> **Loop** = “do this for every roti on the plate”: the same steps once per item, then stop. Today you'll **be** the computer and fill in the trace table.

**Topic notes**

#### 1. for-each loops

A **loop** repeats steps. A for-each loop runs its block once for each item in a list, with a variable holding the current item.

**Android:** `for (m in marks) { … }`.

**iOS:** `for m in marks { … }`.

*On mobile:* Lists on screen are loops too: `LazyColumn` and `List` draw one row per item.

#### 2. Ranges and the off-by-one bug

To count, loop over a range. The classic bug is going one step too far, past the end of a list, which crashes.

**Android:** `0..5` includes 5; `0 until 5` (or `0..&lt;5`) stops at 4. For list positions use `for (i in items.indices)`.

**iOS:** `0...5` includes 5; `0..&lt;5` stops at 4. For list positions use `for i in items.indices`.

#### 3. while loops and loops that never end

A **while** loop repeats as long as a condition stays true, for when you don't know in advance how many times (keep asking until the guess is right). Something inside the loop must eventually make the condition false, or the loop never ends and the app freezes.

#### 4. Trace tables

A **trace table** is the computer's memory on paper: one column per variable (plus the condition being tested), one row per step. Go line by line and write a value only when it changes. When your table matches the real output, you understand the code. Where it differs is exactly the misunderstanding.

*Tip:* Trace with 2–3 items first, and always include a boundary value like 40.

**Show on screen**

*Android · Kotlin*

```kotlin
fun main() {
    val marks = listOf(72, 45, 88, 91, 30)
    var passed = 0
    for (m in marks) {
        if (m >= 40) passed++
    }
    println("Passed: $passed")
}

// Run it at play.kotlinlang.org
// Drill: add 40 to the list and change >= to >. What prints?
```

*iOS · Swift*

```swift
let marks = [72, 45, 88, 91, 30]
var passed = 0
for m in marks {
    if m >= 40 { passed += 1 }
}
print("Passed: \(passed)")

// Run it in the Swift Playground app or an Xcode playground
// Drill: add 40 to the list and change >= to >. What prints?
```

**Trace table**

<table><tr><th>step</th><th>m</th><th>m &gt;= 40?</th><th>passed</th></tr><tr><td>start</td><td>–</td><td>–</td><td>0</td></tr><tr><td>1</td><td>72</td><td>yes</td><td>1</td></tr><tr><td>2</td><td>45</td><td>yes</td><td>2</td></tr><tr><td>3</td><td>88</td><td>yes</td><td>3</td></tr><tr><td>4</td><td>91</td><td>yes</td><td>4</td></tr><tr><td>5</td><td>30</td><td>no</td><td>4</td></tr></table>

**Questions students ask**

- **Why trace by hand when I can just run it?** Running tells you what happens; tracing tells you why. In Month 2, tracing is how you'll know whether the AI's code is right.

### Fri, 22 Jan · Functions + the bridge to apps

*Week 2 · Friday*

**Topics today**

1. A function is a named mini-recipe
2. Parameters and return values
3. Order of checks inside a function
4. The bridge: a loop over data is a list on screen

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Make chai for 3 people” vs writing every step 3 times. Why name a recipe? |
| 0:05 | Explain + show | Functions: parameters, return values. Read grade() in Kotlin and Swift. |
| 0:25 | Students do | Students predict the 3 outputs, then run them. |
| 0:40 | Explain + show | Order of checks (swap the lines and see what breaks), then the bridge to lists on screen. |
| 0:55 | Lab | Students write pseudocode for the 3 homework programs and swap with a partner to check. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> A **function** is a named mini-recipe: “*make chai* (for 3 people)”. Keep this week's pseudocode safe: in Week 5 an AI will turn it into real code, and you'll check whether it got it right.

**Topic notes**

#### 1. A function is a named mini-recipe

A **function** bundles steps under a name so you write them once and use them many times. That means less repetition, one place to fix a bug, and names that explain intent: `calculateTotal()` reads better than ten lines of maths.

*On mobile:* Every app is made of functions. What happens on a tap is a function, and composables and SwiftUI views are functions the framework calls to draw the screen.

#### 2. Parameters and return values

**Parameters** are the inputs a function needs, and the **return value** is the result it hands back. A function with clear inputs and an output is easy to test in Week 6: give it 40, expect “Pass”.

**Android:** `fun grade(marks: Int): String`. Default and named arguments: `total(price = 50.0, qty = 2)`.

**iOS:** `func grade(for marks: Int) -> String`. Argument labels make calls read like English: `grade(for: 72)`.

#### 3. Order of checks inside a function

In an if / else-if chain (or `when`/`switch`), **the first true condition wins**. So check from most specific to least: Distinction (≥ 75) before Pass (≥ 40). If they're reversed, 80 matches Pass first and never reaches Distinction.

*On mobile:* AI-generated code often gets this order wrong when rules overlap. You'll hunt for it in Week 6.

#### 4. The bridge: a loop over data is a list on screen

Here's how this week connects to apps: **a list on screen is a loop over data that draws one box per item**. The data is a list, and the UI is a for-each that turns each item into a row. Next month you'll write these yourself.

**Android:** `LazyColumn { items(orders) { Text(it.item) } }`

**iOS:** `List(orders) { Text($0.item) }`

**Show on screen**

*Android · Kotlin*

```kotlin
fun grade(marks: Int): String =
    when {
        marks >= 75 -> "Distinction"
        marks >= 40 -> "Pass"
        else -> "Fail"
    }

fun main() {
    println(grade(80))   // ?
    println(grade(40))   // ?
    println(grade(39))   // ?
}

// Drill: swap the first two lines inside when. Which inputs now give the wrong answer?
```

*iOS · Swift*

```swift
func grade(for marks: Int) -> String {
    if marks >= 75 { return "Distinction" }
    else if marks >= 40 { return "Pass" }
    else { return "Fail" }
}

print(grade(for: 80))   // ?
print(grade(for: 40))   // ?
print(grade(for: 39))   // ?

// Drill: swap the first two checks. Which inputs now give the wrong answer?
```

**Questions students ask**

- **Why did swapping the checks break 80 marks?** 80 is also ≥ 40, so the Pass check catches it first and the Distinction check is never reached.

**Homework · checkpoint:** Write pseudocode + a flowchart for 3 programs you'll build with AI in Week 5: a bill splitter with tip, a canteen-order total with a discount rule, and a guess-the-number game. Mentor checks clear names, complete conditions (edge values!) and loops that end.

## Week 3 — Hosting

*25 Jan – 29 Jan 2027.* **Goal:** Domains, servers, APIs, Git and GitHub, how an app goes live. Students follow one change from edit to an installable app.

### Mon, 25 Jan · How the internet finds your app

*Week 3 · Monday*

**Topics today**

1. Client and server
2. Domains, DNS and IP addresses
3. Requests, responses and status codes
4. URL anatomy and deep links

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “When you open Swiggy, where does the menu come from?” Collect answers. |
| 0:05 | Explain + show | Client/server, then domain → DNS → IP, drawn as one picture. |
| 0:25 | Students do | Students run nslookup and ping and post the IP they got. |
| 0:40 | Explain + show | Requests, responses, status codes, then URL anatomy. |
| 0:55 | Lab | Students label scheme, domain, path and query in 3 share-links from apps they use. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: APIs and JSON. |

**Say it like this**

> **Server** = a shop open 24 hours. **Domain** = the name on its signboard. **DNS** = the phone book that turns the name into the shop's real address.

**Topic notes**

#### 1. Client and server

The **client** is the program the user holds: your app on their phone. The **server** is a computer elsewhere that stores shared data and does work for many clients. The client asks and the server answers.

*On mobile:* The app is installed once, but the data it shows comes from servers every time you open it. That's why apps show a spinner, or yesterday's data, when you're offline.

#### 2. Domains, DNS and IP addresses

Every server has an **IP address**, a number like 142.250.183.14. Humans use **domain names** instead. **DNS** is the global phone book: the phone asks “where is api.canteen.in?”, gets the IP, then connects. Answers are cached for a while, which is why DNS changes take time to spread.

*On mobile:* The phone's OS does this lookup automatically before every request your app makes.

#### 3. Requests, responses and status codes

A **request** carries a method (**GET** fetch, **POST** create, **PUT/PATCH** update, **DELETE**), a URL, headers (like the login token) and sometimes a body. The **response** returns a **status code** and a body: 200 OK, 201 Created, 400 bad request, 401 not logged in, 403 not allowed, 404 not found, 429 too many requests, 500 server error.

#### 4. URL anatomy and deep links

Take `https://api.canteen.in/menu?day=monday`: the **scheme** (https), the **domain** (which server), the **path** (which thing), and the **query** (options after ?).

**Android:** **App Links** let a URL like https://canteen.in/order/42 open your app straight at order 42.

**iOS:** **Universal Links** do the same on iPhone.

**Show on screen**

```bash
# Ask the "phone book" (DNS) where a domain lives
nslookup shreesha-rao.netlify.app

# Is the server answering? (Ctrl+C to stop)
ping shreesha-rao.netlify.app

# Anatomy of a URL
https://api.canteen.in/menu?day=monday
└─┬─┘   └─────┬──────┘└─┬─┘└────┬───┘
scheme      domain     path   query
```

**Questions students ask**

- **Is my laptop a server?** It can be while it runs one, but real servers stay on 24/7 at a fixed address.

### Tue, 26 Jan · APIs, JSON and the backend

*Week 3 · Tuesday*

> **Holiday:** Republic Day. Suggested make-up: Sat 30 Jan.

**Topics today**

1. The backend
2. APIs and endpoints
3. JSON, a first look
4. What lives on the phone vs the server

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Open a public API URL in the browser. “What is this? Which parts make sense?” |
| 0:05 | Explain + show | Backend, APIs and endpoints, with the delivery-app analogy. |
| 0:25 | Students do | Students open 2 public API URLs and identify the keys and values in the JSON. |
| 0:40 | Explain + show | JSON structure, then the phone-vs-server rule. |
| 0:55 | Lab | Students sort 10 pieces of canteen-app data into “phone” or “server” and justify each. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: Git. |

**Say it like this**

> **An API is like ordering through a delivery app.** Your app sends a request, and the kitchen sends back a packet of data in **JSON**, a labelled list a bit like a contact card.

**Topic notes**

#### 1. The backend

The **backend** is everything behind the app: servers, database, login system, file storage. The app (the **frontend**) is only the window. A backend can be your own server code, or a managed service like **Supabase** or **Firebase** that gives you a database, login and an API without running servers yourself.

*On mobile:* We use Supabase in Month 3, from both Android and iOS.

#### 2. APIs and endpoints

An **API** is a server's menu: a set of URLs (**endpoints**) you can call, what to send, and what comes back. Public APIs (weather, trivia) are open to anyone; private ones (your backend) need a login. Most mobile APIs are **REST**: URLs plus HTTP methods plus JSON.

#### 3. JSON, a first look

**JSON** is the text format APIs use: objects in `{ }` with `"key": value` pairs, lists in `[ ]`, and values that are text, numbers, true/false or null. Because it's just text, apps have to convert it into real types, which you'll do in Week 7.

*Example:* `{ "item": "Masala Dosa", "price": 60, "available": true }`

#### 4. What lives on the phone vs the server

Some data belongs on the phone: settings, drafts, a cache for offline use. Some belongs on the server: anything shared between users or devices (orders, messages), and anything that must be trusted (prices, who's an admin). The rule: if another person or device needs it, or if it must be trusted, it lives on the server.

**Questions students ask**

- **Why not keep everything on the phone?** Your friend's phone needs to see the order you placed. Shared data has to live somewhere everyone can reach.

### Wed, 27 Jan · Git by hand

*Week 3 · Wednesday*

**Topics today**

1. Why version control
2. Repo, stage, commit, log, diff
3. Writing good commit messages
4. .gitignore: what never goes in Git

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show a folder named final_v2_REAL_final. “Why do people end up with this?” |
| 0:05 | Explain + show | Version control, then init / add / commit / log / diff live in the terminal. |
| 0:25 | Students do | Students make 3 commits on their Week 1 project and post their git log. |
| 0:40 | Explain + show | Commit messages and .gitignore, then the Git panel in Android Studio and Xcode. |
| 0:55 | Lab | Students add a .gitignore and rate each other's commit messages in pairs. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: GitHub. |

**Say it like this**

> **Git** is a save-game system for code. Every **commit** is a save point with a note, and you can always go back.

**Topic notes**

#### 1. Why version control

Without version control, people email zip files and overwrite each other's work. **Version control** records every change: who, when, what and why. You can compare versions, undo mistakes and work in parallel. **Git** is the standard almost every company uses.

*On mobile:* An Android Studio or Xcode project is a folder of files, so Git works for apps exactly as it does for websites. Both IDEs have a built-in Git panel.

#### 2. Repo, stage, commit, log, diff

A **repository** is the project folder plus its history (in a hidden `.git` folder). **Staging** (`git add`) chooses what goes into the next save. A **commit** is a save point with a message and a unique ID. **log** lists commits. **diff** shows exactly which lines changed.

#### 3. Writing good commit messages

Write an instruction in the present tense, under about 50 characters: “Add GST to cart total”. Explain why on a second paragraph if it isn't obvious. Avoid “update” and “fix”. One idea per commit makes it easy to understand and easy to undo.

*On mobile:* On demo day the mentor reads your history to see your share of the work.

#### 4. .gitignore: what never goes in Git

Build output, personal settings and secrets must not be committed. `.gitignore` lists them. Add it before the first commit, because Git keeps tracking anything already committed.

**Android:** Android Studio's template ignores `build/`, `.gradle/` and `local.properties`. Also ignore keystores (`*.jks`, `*.keystore`): these are your app-signing keys.

**iOS:** Ignore `DerivedData/` and `xcuserdata/`.

**Show on screen**

```bash
git init                         # start tracking this folder
git add .                        # choose what goes in the save point
git commit -m "Add profile card" # make the save point, with a note
git log --oneline                # list all save points
git diff                         # what changed since the last save?
git remote add origin https://github.com/<you>/profile-card.git
git push -u origin main          # upload to GitHub

# .gitignore for Android (Android Studio creates most of this)
build/
.gradle/
local.properties      # your SDK path, and often API keys
*.jks
*.keystore            # signing keys: never commit these

# .gitignore for iOS
DerivedData/
xcuserdata/
```

**Questions students ask**

- **Should I use the terminal or the IDE buttons?** Learn the commands first so you know what the buttons do. Then use whichever is faster.

### Thu, 28 Jan · GitHub, CI and reading a workflow

*Week 3 · Thursday*

**Topics today**

1. Push, pull and signing in
2. Reading history and blame
3. CI/CD: a robot that builds every push
4. Reading a workflow, and secrets

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Push a change live and open the Actions tab. “What's that yellow dot?” |
| 0:05 | Explain + show | Push, pull, signing in, then reading history and blame on a real repo. |
| 0:25 | Students do | Students push their project and read 5 commits of Now in Android. |
| 0:40 | Explain + show | CI/CD, then read the workflow line by line while it runs. |
| 0:55 | Lab | Students answer: which line decides when it runs? Where's the APK? Why are keys in secrets? |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: how an app reaches people's phones. |

**Say it like this**

> **GitHub** is an online locker for your save points. **CI** is a robot that picks up every save, builds it and tests it, so nobody forgets a step.

**Topic notes**

#### 1. Push, pull and signing in

`git push` uploads your commits to GitHub (the remote is usually called `origin`), and `git pull` downloads your teammates' commits. GitHub doesn't accept passwords on the command line: use a personal access token, an SSH key, or sign in through Android Studio, Xcode or GitHub Desktop.

#### 2. Reading history and blame

GitHub's Commits tab tells the story of a project, and **blame** shows who last changed each line and why. Reading real history is a great way to learn how a project grew.

**Android:** Google's **Now in Android** sample (github.com/android/nowinandroid) is a full, modern Compose app to read.

**iOS:** Apple's sample code on developer.apple.com and the SwiftUI tutorials are good to read.

#### 3. CI/CD: a robot that builds every push

**Continuous Integration** builds and tests every push on a clean machine, catching “works on my laptop” problems. **Continuous Delivery** ships it automatically if everything passes. Common tools: GitHub Actions, Xcode Cloud (Apple's own), and Codemagic or Bitrise (mobile-focused).

#### 4. Reading a workflow, and secrets

A workflow is a YAML file in `.github/workflows/`. `on:` says when it runs, `runs-on:` picks the machine, and `steps:` run in order. A red ✗ on GitHub means a step failed, so read the log from the first error. Keys (like signing passwords) go in **GitHub Secrets**, never in the file.

**Android:** Android builds run on Linux: `./gradlew test` then `./gradlew assembleDebug`.

**iOS:** iOS builds need a Mac machine (`runs-on: macos-latest`), which uses free minutes faster.

**Show on screen**

```yaml
# .github/workflows/android.yml (read it; you'll use it in Week 11)
name: Android build
on:
  push:
    branches: [main]              # every push to main triggers this
jobs:
  build:
    runs-on: ubuntu-latest        # GitHub lends us a Linux machine
    steps:
      - uses: actions/checkout@v4             # 1. get the code
      - uses: actions/setup-java@v4           # 2. install Java for Gradle
        with:
          distribution: temurin
          java-version: 17
      - run: ./gradlew test                   # 3. run the unit tests
      - run: ./gradlew assembleDebug          # 4. build the APK
      - uses: actions/upload-artifact@v4      # 5. keep the APK as a download
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk

# iOS needs a Mac machine: runs-on: macos-latest, or Xcode Cloud
# iOS path: Product → Archive → Distribute → App Store Connect → TestFlight
```

**Questions students ask**

- **Is GitHub the same as Git?** No. Git is the tool on your laptop and works offline. GitHub is one website that stores Git history online.

### Fri, 29 Jan · Build, sign, ship: how an app goes live

*Week 3 · Friday*

**Topics today**

1. Builds: APK, AAB and IPA
2. Signing: proving it's really you
3. The stores: Play Console and App Store Connect
4. Application ID and bundle ID

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “How long does it take for a change to reach your phone: website vs app?” Discuss. |
| 0:05 | Explain + show | Builds and signing, showing the APK coming out of Android Studio and installing it on a phone. |
| 0:25 | Students do | Students build and install their own debug APK on their phone or emulator. |
| 0:40 | Explain + show | The stores: Play Console tracks and App Store Connect/TestFlight, shown on the mentor's screen. |
| 0:55 | Lab | Students draw the full path from laptop to a user's phone, naming every stage. |
| 1:10 | Recap + doubts | Recap of the week. Doubts. Homework set. |

**Say it like this**

> A website lives on **your** server, so a change is live in a minute. An app lives on millions of phones and passes through a store that checks it first. That's why apps take longer, and why signing keys matter so much.

**Topic notes**

#### 1. Builds: APK, AAB and IPA

A **build** turns code into something a phone can run. **Debug** builds are for development (slower, debuggable). **Release** builds are optimised for users.

**Android:** Gradle compiles Kotlin and packs everything into an **APK** (installs directly) or an **AAB** (Android App Bundle, uploaded to Google Play, which makes a small APK for each phone). Release builds are shrunk and obfuscated by **R8**.

**iOS:** Xcode compiles Swift into an `.app`, which ships as an **IPA**.

#### 2. Signing: proving it's really you

Every app is **signed** with a key that proves who built it. Phones refuse updates signed with a different key, so nobody can replace your app with a fake.

**Android:** You create a **keystore** file. Lose it, or its password, and you can't update your app outside Play (Play App Signing protects you on the store). Back it up and never commit it.

**iOS:** Apple issues certificates and provisioning profiles through your developer account. Xcode's “Automatically manage signing” handles most of it.

#### 3. The stores: Play Console and App Store Connect

Stores check apps before they reach millions of phones.

**Android:** **Google Play Console** (US$25 one-time) has testing tracks: internal, closed and open, then production. New personal accounts must run a closed test with at least 12 testers for 14 days before releasing to production.

**iOS:** **App Store Connect** (paid Apple Developer Program): upload → processing → **TestFlight** for testers → App Review → App Store. Review usually takes about a day.

#### 4. Application ID and bundle ID

Every app has a permanent reverse-domain ID, such as `com.academy.canteen`. Stores, login providers and backends use it to recognise your app, and after publishing it can never change, because a new ID makes a new app.

**Android:** `applicationId` in `app/build.gradle.kts`.

**iOS:** The **bundle identifier** in the target's Signing & Capabilities.

**Questions students ask**

- **What if I lose my Android keystore?** On Google Play, Play App Signing lets you reset the upload key. Outside Play, users can't update to your new builds, so back it up.

**Homework · checkpoint:** Draw the path of one change from your laptop to a user's phone, for Android and for iOS, naming every stage. Push your Week 1 project to GitHub with at least 5 meaningful commits and a .gitignore. The mentor reads the messages.

## Week 4 — Security

*1 Feb – 5 Feb 2027.* **Goal:** Passwords, secure storage, HTTPS, permissions, common attacks. Students spot unsafe code and explain the fix.

### Mon, 1 Feb · Passwords, hashing and tokens

*Week 4 · Monday*

**Topics today**

1. Never store passwords
2. Hashing: a one-way blender
3. The server checks, not the app
4. Tokens: the cinema wristband

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “How does an app remember you're logged in after you close it?” Collect guesses. |
| 0:05 | Explain + show | Password → server → token, as the cinema wristband story; then hashing. |
| 0:25 | Students do | Students list 3 apps they're logged into and guess what each stores on the phone. |
| 0:40 | Explain + show | The server checks, not the app, with examples of bypassed client checks. |
| 0:55 | Lab | Pairs design the canteen login flow on paper: what's sent, what's stored, where. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: where secrets live on the phone. |

**Say it like this**

> **Passwords are checked at the bank, not at your house.** The app sends the password once, the server gives back a **token** like a cinema wristband, and the app keeps the wristband, never the password.

**Topic notes**

#### 1. Never store passwords

If an app or database stores passwords in readable form, one leak exposes every user, and people reuse passwords for email and banking. So the app sends the password once, securely, and forgets it, and the server stores only a hash.

*On mobile:* Even better, avoid handling passwords at all: OTP login (very common in India), Sign in with Google or Apple, passkeys, or a login service like Supabase Auth.

#### 2. Hashing: a one-way blender

A **hash** turns a password into a fixed scramble that can't be reversed. The server stores the hash, and at login it hashes what you typed and compares. Proper password hashing (bcrypt, Argon2) is deliberately slow and adds a random **salt**, so identical passwords get different hashes.

*Say:* “You can turn mangoes into juice, but never juice back into mangoes. You can only blend a new mango and see if the juice matches.”

#### 3. The server checks, not the app

Anything the app checks can be bypassed: users control their phones, can modify apps, and can send requests without the app. The app may check for **convenience** (“password too short”), but the server must check for **security**. The same goes for prices, discounts and “is this user an admin?”.

#### 4. Tokens: the cinema wristband

After login the server returns a **token** (often a JWT): a signed string saying “this is user 42, valid until 10:30”. The app sends it with every request, and the server checks the signature without needing the password again. Tokens expire, and a **refresh token** quietly gets a new one. Logging out deletes them.

*On mobile:* This is how apps keep you logged in for weeks without storing your password.

**Questions students ask**

- **If the password is hashed, can the app store the hash?** The app shouldn't hold passwords at all. The server checks them, and the app holds only the token.

### Tue, 2 Feb · Storing secrets on the phone

*Week 4 · Tuesday*

**Topics today**

1. Plain storage: fine for settings, never for secrets
2. Android Keystore
3. iOS Keychain
4. OTP, 2FA and passkeys

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “Where on your phone would you hide a house key?” Lead into lockers vs drawers. |
| 0:05 | Explain + show | Plain storage vs secure storage, then Android Keystore. |
| 0:25 | Students do | Students find where 3 sample apps store their token (in provided code) and mark each safe or unsafe. |
| 0:40 | Explain + show | iOS Keychain, then OTP, 2FA and passkeys. |
| 0:55 | Lab | Pairs decide where each of 8 pieces of data should be stored, and justify it. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: HTTPS. |

**Say it like this**

> **Secure storage is a locker inside the phone. Normal app storage is a drawer** that anyone with the phone, or its backup, can open.

**Topic notes**

#### 1. Plain storage: fine for settings, never for secrets

Both platforms have simple key-value storage for small things like “dark mode on”. It's a plain file inside the app's folder and ends up in backups, so it must never hold passwords or tokens.

**Android:** `SharedPreferences` and its modern replacement **DataStore**.

**iOS:** `UserDefaults`.

#### 2. Android Keystore

The **Android Keystore** keeps cryptographic keys in secure hardware where possible: the app can use a key to encrypt and decrypt, but can't read the key itself out. To store a token safely, encrypt it with a Keystore key and save the encrypted result (for example in DataStore).

**Android:** The old Jetpack `EncryptedSharedPreferences` library is now deprecated. Use the Keystore directly or Google's Tink library with DataStore, or let your login SDK store the session.

#### 3. iOS Keychain

The **Keychain** is encrypted storage managed by iOS and protected by the device passcode. It's the standard place for tokens and passwords on iPhone.

**iOS:** Use the Security framework's Keychain APIs or a small wrapper library. Many SDKs (including supabase-swift) use the Keychain automatically.

#### 4. OTP, 2FA and passkeys

An **OTP** is a one-time code by SMS or email. **2FA** combines two proofs: something you know plus something you have. **Passkeys** replace passwords with a key stored on the phone and unlocked by fingerprint or face, and they can't be phished. Risks to know: SIM-swap fraud, and scammers asking people to read out an OTP.

**Android:** The **Credential Manager** API handles passwords, passkeys and Sign in with Google. The SMS Retriever API can read an OTP automatically.

**iOS:** `.textContentType(.oneTimeCode)` lets the keyboard autofill the SMS code. Passkeys use the AuthenticationServices framework.

**Questions students ask**

- **Why was EncryptedSharedPreferences deprecated?** It had reliability problems across different phones. Android now recommends using the Keystore directly or Tink.

### Wed, 3 Feb · HTTPS and data on the move

*Week 4 · Wednesday*

**Topics today**

1. HTTP is a postcard, HTTPS is a sealed envelope
2. Certificates and the padlock
3. Both platforms block HTTP by default
4. The wrong fix

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show an http:// and an https:// site side by side. “What's the visible difference?” |
| 0:05 | Explain + show | Postcard vs envelope, then certificates and the padlock. |
| 0:25 | Students do | Students check 5 sites they use for https and post any without it. |
| 0:40 | Explain + show | Both platforms block HTTP: show the error on Android and iOS, then the tempting wrong fix. |
| 0:55 | Lab | Students write 3 sentences for a friend: why switching off cleartext/ATS is wrong. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the app is public. |

**Say it like this**

> **HTTP is a postcard; HTTPS is a sealed envelope.** Phones refuse to send postcards by default. Fix the address, never the protection.

**Topic notes**

#### 1. HTTP is a postcard, HTTPS is a sealed envelope

**HTTP** sends everything as plain text: anyone between the phone and the server (the café router, a fake hotspot) can read or change it. **HTTPS** wraps the traffic in TLS encryption, so outsiders can see which domain you're talking to, but not what you say.

*On mobile:* Phones hop between unknown Wi-Fi networks all day, so this matters even more for apps.

#### 2. Certificates and the padlock

The server proves it's really api.canteen.in with a **certificate** signed by a trusted Certificate Authority, and the phone checks it against the authorities built into its OS. Padlock = encrypted **and** identity verified. Certificates are free (Let's Encrypt), and hosts like Supabase set them up for you.

*On mobile:* Phones check certificates automatically. High-risk apps (banking) add **certificate pinning**: they only accept one specific certificate.

#### 3. Both platforms block HTTP by default

If your app tries plain `http://`, it fails on purpose.

**Android:** Since Android 9, **cleartext traffic** is blocked unless the app's network security config allows it.

**iOS:** **App Transport Security (ATS)** blocks plain HTTP unless Info.plist declares an exception.

#### 4. The wrong fix

When an http:// request fails, AI tools and old forum answers often suggest switching the protection off for the whole app: `android:usesCleartextTraffic="true"` on Android or `NSAllowsArbitraryLoads = YES` on iOS. The right fix is to use the https:// URL. If one server truly can't, allow only that domain, and expect store reviewers to ask why.

*Say:* “If the smoke alarm beeps, you don't pull out the battery. You find the smoke.”

**Questions students ask**

- **Is HTTPS enough to be safe?** It protects data while it travels. You still need safe storage on the phone and rules on the server.

### Thu, 4 Feb · Anything in the app is public

*Week 4 · Thursday*

**Topics today**

1. Apps can be unpacked
2. Leaked keys
3. Permissions and privacy
4. SQL injection and phishing

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | “If I hide a password inside my app, who can see it?” Vote: nobody / hackers / everyone. |
| 0:05 | Explain + show | Apps can be unpacked: open a sample APK with jadx live. Then leaked keys. |
| 0:25 | Students do | Students list every string in a provided sample app that shouldn't be there. |
| 0:40 | Explain + show | Permissions and privacy on both platforms, then SQL injection and phishing. |
| 0:55 | Lab | Students review the permissions of 3 apps on their phone and judge each one. |
| 1:10 | Recap + doubts | Recap. Doubts. Tomorrow: the Month 1 security gate. |

**Say it like this**

> **An app you publish is like a house you give a copy of to every stranger.** They can open every cupboard in their copy, so never hide a key in the house.

**Topic notes**

#### 1. Apps can be unpacked

An `.apk` or `.ipa` is essentially a zip file. Anyone can download your app and unpack it, and its resources, config files and text are readable.

**Android:** Tools like jadx turn an APK back into readable Java-like code. R8 shrinks and renames code in release builds, which makes reading harder, not impossible.

**iOS:** iOS binaries can be inspected the same way.

*On mobile:* So secrets belong on the server. The app should only ever get what each user is allowed to have.

#### 2. Leaked keys

Developers accidentally commit API keys, and bots scan public GitHub repos within minutes to abuse them. GitHub's **secret scanning** catches many key formats, but not all. If a key leaks, deleting the commit isn't enough: **rotate the key immediately**.

**Android:** Moving a key into `local.properties` and `BuildConfig` keeps it out of Git, but it's still inside the APK. That's fine for a key that's meant to be public (and restricted to your app), never for a secret.

#### 3. Permissions and privacy

Ask only for permissions a feature needs, at the moment it needs them, and explain why. Camera to scan a QR code: yes. Contacts for a canteen app: no. India's DPDP Act (2023) requires clear consent and purpose limits, and verifiable parental consent for under-18s.

**Android:** Declare permissions in `AndroidManifest.xml`, and request dangerous ones at runtime. Google Play requires a **Data safety** form.

**iOS:** Every sensitive permission needs a usage text in Info.plist (e.g. `NSCameraUsageDescription`); asking without one crashes the app. The App Store requires privacy labels.

#### 4. SQL injection and phishing

**SQL injection:** if a server pastes user text into a database query, an input like `' OR 1=1 --` can change the query and dump data. The fix, on the server, is parameterised queries, which Supabase's query builder does for you. **Phishing** tricks people instead: fake “KYC update” SMS messages, look-alike login pages, calls asking for an OTP.

*On mobile:* Fake copies of real apps circulate on third-party APK sites, so install only from official stores.

**Questions students ask**

- **Who would attack a student's app?** Mostly bots that scan GitHub for keys automatically, within minutes of a push. Nobody needs to target you personally.

### Fri, 5 Feb · MASVS + the spot-the-unsafe-code gate

*Week 4 · Friday*

**Topics today**

1. OWASP MASVS: the 8 groups
2. A method for reading code for risks
3. Spot the unsafe code (A–D)
4. Month 1 review

**Run sheet · 80 minutes**

| Time | Block | What happens |
|---|---|---|
| 0:00 | Hook | Show the 4-line sample. “Each line is a security bug. You have 3 minutes.” |
| 0:05 | Explain + show | The MASVS groups, then the 4-question method. |
| 0:25 | Students do | Students find and explain bugs A–D in chat, mapping each to a MASVS group. |
| 0:40 | Explain + show | Month 1 review: the four skills, and what changes next week. |
| 0:55 | Lab | Gate lab: a 40-line login + profile screen with 6 planted issues. Find and explain, no fixing. |
| 1:10 | Recap + doubts | Recap. Doubts. Month 2 starts Monday. |

**Say it like this**

> Next week an AI starts writing code for you. AI writes code that **works**; it doesn't always write code that's **safe**. You're the one who has to notice.

**Topic notes**

#### 1. OWASP MASVS: the 8 groups

The **OWASP MASVS** is the industry checklist for mobile app security, with 8 groups: **STORAGE**, **CRYPTO**, **AUTH**, **NETWORK**, **PLATFORM** (permissions, deep links, WebViews), **CODE**, **RESILIENCE** (anti-tampering, for high-risk apps) and **PRIVACY**. Its companion guide, the MASTG, explains how to test each one.

*Tip:* For student apps, STORAGE, AUTH, NETWORK and PRIVACY cover most risks.

#### 2. A method for reading code for risks

Follow the data through four questions: **where does data come in** (input, network)? **Where is it stored** (plain or secure)? **Where is it sent** (HTTPS? to whom)? **Where is it printed** (logs)? Most mobile security bugs show up in one of those four places.

**Android:** Logcat is readable over USB, so `Log.d` with a token is a leak.

**iOS:** `print` output appears in device logs and crash reports.

#### 3. Spot the unsafe code (A–D)

The sample has four classic mistakes: a secret key in the app (A: STORAGE/CODE), a password saved in plain storage (B: STORAGE/AUTH), http:// with the password in the URL (C: NETWORK), and a token printed to the log (D: CODE/PRIVACY). Students explain each risk and what the fix needs, without writing the fix. That's Month 2.

#### 4. Month 1 review

This month students learned to **see** apps as boxes in code, to **trace** logic by hand, to follow a change from **laptop to phone**, and to **spot** unsafe code. These are exactly the skills that let them judge AI output from Monday.

**Show on screen**

*Android · Kotlin*

```kotlin
const val API_KEY = "sk_live_51HxQ..."                            // A
getSharedPreferences("auth", MODE_PRIVATE).edit()
    .putString("password", password).apply()                      // B
val url = URL("http://api.canteen.in/login?pwd=$password")        // C
Log.d("Login", "Logged in, token = $token")                       // D

// For each line: what's the risk, and what does the fix need?
```

*iOS · Swift*

```swift
let apiKey = "sk_live_51HxQ..."                                    // A
UserDefaults.standard.set(password, forKey: "password")            // B
let url = URL(string: "http://api.canteen.in/login?pwd=\(password)")!  // C
print("Logged in, token = \(token)")                                // D

// For each line: what's the risk, and what does the fix need?
```

**Questions students ask**

- **Do we have to memorise MASVS?** No. Know the group names well enough to label a problem, and look up the details when you need them.

**Homework · checkpoint:** **Month 1 gate:** find the 6 planted issues in the login + profile screen (Android or iOS version) and write a fix description for each, with its MASVS group. Pass mark: 5 of 6 found and correctly explained.

---

Next: [Month 2 — Build with AI (Weeks 5–8)](Month-2-Build-with-AI.md)
