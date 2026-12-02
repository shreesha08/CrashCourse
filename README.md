# Code + AI Crash Course — Mobile Track (iOS + Flutter)

A week-by-week walkthrough of the 12-week **Code + AI Crash Course** (Program Overview, 28 Nov 2026), adapted so every topic is taught through **mobile apps**. Each week has a parallel **iOS (Swift + SwiftUI)** and **Flutter (Dart)** path.

The course structure is unchanged:

| Month | Theme | Weeks |
|---|---|---|
| [Month 1 — Foundations](Month-1-Foundations.md) | Read and observe real code. No AI yet. | 1 Design · 2 Pseudocode · 3 Hosting · 4 Security |
| [Month 2 — Build with AI](Month-2-Build-with-AI.md) | AI as a pair programmer, then judging what it writes | 5 Prompting · 6 Checking AI code · 7 Building features · 8 Understanding projects |
| [Month 3 — Real project](Month-3-Real-Project.md) | Team project: backend, sprints, hosting, demo day | 9 Backend · 10 Sprint 1 · 11 Sprint 2 · 12 Demo day |

Every week file uses the same layout:

- **Goal (from the programme):** the topic and student activity exactly as the PDF defines them
- **The mobile angle:** what the topic means for an app instead of a website
- **Explain it like this:** a plain-language explanation with an everyday analogy, a 5-minute talk track you can say almost word for word, and the questions students usually ask, with answers. **Read this block first when preparing a class.**
- **iOS walkthrough** and **Flutter walkthrough:** session plan, code to read, and things to change and observe
- **Watch for:** misconceptions and, from Month 2 onwards, common AI mistakes
- **Assignment and checkpoint:** what the mentor reviews that week

---

## Choosing a track (read this before enrolment)

This is the main practical decision. The programme only asks for "a laptop", but **iOS development needs a Mac**: Xcode runs only on macOS.

| | iOS track (Swift + SwiftUI) | Flutter track (Dart) |
|---|---|---|
| Laptop | Mac (Apple silicon recommended) | Windows, macOS or Linux |
| No-install option for Month 1 | Swift Playground app (free, iPad or Mac) | DartPad in any browser (dartpad.dev) |
| Runs on | iPhone, iPad, Mac | Android, iOS, web, desktop from one codebase |
| Gets a "live link" for the certificate by | TestFlight public link (needs a paid Apple Developer account) | `flutter build web` hosted on Firebase Hosting / Netlify: a normal URL |
| AI tools built in | Xcode 26/27 coding intelligence: ChatGPT, Claude, Gemini; Xcode 27 adds agentic coding | Dart & Flutter MCP server, which works with Gemini CLI, Antigravity, Cursor, Copilot and Claude Code |

**Recommendation:** make **Flutter the default track** for a mixed batch of students aged 16+ in Goa, where most will have Windows laptops. It runs on any laptop, and its web build gives the "hosted live" URL that the final assessment and certificate need, with no app-store fees. Offer **iOS as an option** for students who already have a Mac. Month 1 teaches both side by side either way. Seeing the same idea in two languages is the point of a course built around reading code.

### Setup checklist (Week 0 / Goa orientation, 9 Jan 2027)

**Both tracks**
- GitHub account (use the student email; GitHub Education gives students free Copilot access)
- Git installed (`git --version`)
- Join the batch's GitHub organisation

**iOS track**
- macOS + Xcode 26 or later from the Mac App Store. Xcode 27 is current as of Dec 2026. Apple has required Xcode 26 / the iOS 26 SDK for App Store uploads since 28 Apr 2026.
- Optional: the Swift Playground app on an iPad
- A free Apple ID is enough to run apps on your own iPhone. TestFlight and the App Store need the paid Apple Developer Program, so plan for **one academy team account** that students are added to.

**Flutter track**
- Flutter SDK, stable channel (Flutter 3.50 / Dart 3.14, released 11 Nov 2026), then run `flutter doctor`
- VS Code with the Dart + Flutter extensions, or Android Studio
- Chrome, for running the web build
- Android: an emulator, or a phone with USB debugging
- iOS builds of Flutter apps need a Mac, or a cloud macOS builder such as Codemagic (free tier)

---

## How this maps to the final assessment

The four things checked on demo day (PDF p.4) are taught on purpose across the 12 weeks:

| Assessment check | Where it's built |
|---|---|
| The project works (hosted, runs live) | Wk 3 (concept) → Wk 11 (full hosting) |
| The student understands the code | Wk 1–2 (reading) → Wk 8 (explain line by line) → Wk 12 (live change drill) |
| AI was used well | Wk 5–6: the **AI log** each student keeps from Week 5 onwards |
| Basic security and hosting | Wk 4 (spot unsafe code) → Wk 9 (row-level security) → Wk 11 (security checklist) |
| Teamwork | Wk 10: branches, pull requests, reviews in Git history |

---

## Sources

Checked on 1 Dec 2026.

- Flutter release notes / what's new (3.50 + Dart 3.14, 11 Nov 2026): https://docs.flutter.dev/release/whats-new
- Dart and Flutter MCP server: https://docs.flutter.dev/ai/mcp-server
- Flutter extension for Gemini CLI: https://docs.flutter.dev/ai/gemini-cli-extension
- Apple newsroom, WWDC26 (Xcode 27 agentic coding, Swift 6.4, MCP): https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/
- Xcode 26 coding intelligence (ChatGPT / Claude): https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes
- Swift Playground: https://developer.apple.com/swift-playground/
- SwiftUI Pathway + Develop in Swift tutorials: https://developer.apple.com/pathways/swiftui/
- DartPad: https://dart.dev/tools/dartpad
- Swift Testing: https://developer.apple.com/xcode/swift-testing
- Flutter widget testing: https://docs.flutter.dev/cookbook/testing/widget/introduction
- OWASP MASVS (8 control groups): https://mas.owasp.org/MASVS/
- Supabase + Flutter quickstart: https://supabase.com/docs/guides/getting-started/quickstarts/flutter
- Supabase + iOS/SwiftUI quickstart: https://supabase.com/docs/guides/getting-started/quickstarts/ios-swiftui
- Flutter web deployment: https://docs.flutter.dev/deployment/web
- Flutter web → Firebase Hosting with GitHub Actions: https://www.freecodecamp.org/news/how-to-deploy-a-flutter-web-app-to-firebase-hosting-with-github-actions/
- Building iOS apps without a Mac (Codemagic): https://blog.codemagic.io/how-to-build-and-distribute-ios-apps-without-mac-with-flutter-codemagic/
- Material 3 for Flutter: https://m3.material.io/develop/flutter
- Flutter for SwiftUI developers: https://docs.flutter.dev/get-started/flutter-for/swiftui-devs
