# iOS Development with Swift & SwiftUI: Concept Notes

Revision and interview notes on the general iOS, Swift and SwiftUI concepts covered in a beginner-to-intermediate Udemy course (Xcode 16, iOS 18, Swift 6, SwiftUI). The course builds a small currency-converter app, but these notes leave out the app's own steps and keep only the ideas you can reuse.

---

## Table of Contents

1. [Thinking Like an App Developer](#1-thinking-like-an-app-developer)
2. [Xcode Essentials](#2-xcode-essentials)
3. [SwiftUI Fundamentals: Views and the View Protocol](#3-swiftui-fundamentals-views-and-the-view-protocol)
4. [Layout: Stacks, Spacer, Frames, Padding, Safe Area](#4-layout-stacks-spacer-frames-padding-safe-area)
5. [View Modifiers (and Why Order Matters)](#5-view-modifiers-and-why-order-matters)
6. [Core Built-in Views](#6-core-built-in-views)
7. [SF Symbols](#7-sf-symbols)
8. [Swift Basics: Properties, Types, Let vs Var](#8-swift-basics-properties-types-let-vs-var)
9. [Property Wrappers and Data Flow](#9-property-wrappers-and-data-flow)
10. [Reusable Custom Views and Instances](#10-reusable-custom-views-and-instances)
11. [Presenting Screens: Sheets and Dismiss](#11-presenting-screens-sheets-and-dismiss)
12. [Grids, Lazy Containers, and ForEach](#12-grids-lazy-containers-and-foreach)
13. [Models: Struct, Class, Enum](#13-models-struct-class-enum)
14. [Enums in Depth: Cases, Raw Values, CaseIterable, Identifiable](#14-enums-in-depth-cases-raw-values-caseiterable-identifiable)
15. [Computed Properties](#15-computed-properties)
16. [Control Flow: if, switch, guard](#16-control-flow-if-switch-guard)
17. [Collections: Arrays (and Friends)](#17-collections-arrays-and-friends)
18. [Functions](#18-functions)
19. [Scope and `self`](#19-scope-and-self)
20. [Observing Changes: onChange and FocusState](#20-observing-changes-onchange-and-focusstate)
21. [Optionals, nil, Errors, and `try?`](#21-optionals-nil-errors-and-try)
22. [Frameworks and Imports](#22-frameworks-and-imports)
23. [TipKit](#23-tipkit)
24. [The `.task` Modifier](#24-the-task-modifier)
25. [Testing: Preview vs Simulator vs Device](#25-testing-preview-vs-simulator-vs-device)
26. [Dark Mode and Orientation](#26-dark-mode-and-orientation)
27. [Coding Practices Checklist](#27-coding-practices-checklist)
28. [Xcode Keyboard Shortcuts](#28-xcode-keyboard-shortcuts)
29. [Interview Q&A](#29-interview-qa)

---

## 1. Thinking Like an App Developer

### The three parts of nearly every app
| Part | What it is | Examples |
|---|---|---|
| **View** | What the user sees and interacts with | Screens, text, buttons, images |
| **Data** | The resources and information the app uses | Images, text, the app icon, database records, values fetched from an API |
| **Logic (manipulation)** | The code between data and view. It prepares data for display and turns user input into data changes | Formatting values, converting numbers, marking a task complete |

This split is the idea behind the common iOS architecture patterns:
- **MVC**: Model–View–Controller (the classic UIKit pattern)
- **MVVM**: Model–View–ViewModel (common with SwiftUI)

If you work on a team, expect to follow one of these.

### Think from several perspectives
- **Developer**: where the data comes from, how files and code are organized, naming, documentation.
- **User**: layout, what should stand out, discoverability (can users tell what's tappable?), light and dark mode, small screens.
- **App Store reviewer**: is the app easy to review and understand, and does the reviewer need extra context or notes?
- **Other developers or investors**: is the code clean, readable and documented?

### Questions to ask before building
- **Data:** What data do I need, and what would be nice to have? Who provides it (me, a third party, or both)? Is it bundled with the app, fetched at launch, or fetched on demand? What format is it in?
- **View:** What gets shown, and how (one screen or several, list or grid)? What should be most prominent? Should the UI be split into small reusable views?
- **Logic:** Where does the transformation code live? Which parts of the code should be able to access or change the data?

### Two rules of programming
1. **Organize your project** in a way that makes sense, ideally following a common convention.
2. **DRY (Don't Repeat Yourself).** If you're typing the same or similar code twice, turn it into something reusable, such as a view, a function or a loop.

> Planning matters, but many decisions only become clear once you're building. Plan as much as you can, then adjust as you go.

---

## 2. Xcode Essentials

### Creating a project
| Field | Meaning |
|---|---|
| Product Name | Internal project name. It doesn't have to match the App Store name |
| Team | Your Apple ID or developer team. Needed to run on a real device or publish |
| Organization Identifier | Reverse-domain string, e.g. `com.yourname` |
| Bundle Identifier | `orgIdentifier.productName`. Must be unique across the App Store |
| Interface | **SwiftUI** (modern) or **Storyboard** (older UIKit approach) |
| Language | **Swift**. Objective-C is the older language |
| Testing System | Swift Testing (new), XCTest (older), or None |
| Storage | None, SwiftData, or Core Data |
| Source control | Option to create a Git repository |

### Project-level settings worth knowing
- **Build Settings → Swift Language Version:** new projects default to Swift 5 because Swift 6's strict concurrency checks break a lot of existing code. Switch to Swift 6 for new projects if you can.
- **Target → General:** supported destinations (iPhone, iPad, Mac, Vision Pro), minimum iOS version, and **Device Orientation** (untick landscape for portrait-only apps).

### Useful Xcode settings
- **Themes:** "Presentation" themes enlarge code, which helps when screen sharing.
- **Text Editing:** line numbers and the code folding ribbon.
- **Editing → Predictive Code Completion:** AI code suggestions (needs macOS 15+ and 16 GB RAM or more). Press **Tab** to accept a suggestion.
- **Indentation → Re-indent on paste.**
- **Behaviors → Running → "Generates output":** untick "Show debugger" if you don't want the console opening on every run.

### The Xcode window
| Area | Purpose |
|---|---|
| **Navigator** (left) | Project Navigator (files), Source Control, Bookmarks, Issues, and more |
| **Editor** (center) | Code. The **jump bar** at the top shows where you are and lets you navigate. **Minimap**: Editor → Minimap |
| **Canvas / Preview** (right of editor) | Live preview of SwiftUI views, driven by the `#Preview { }` block |
| **Inspectors** (right) | File, History, **Quick Help** (docs for the selected symbol), Accessibility, **Attributes** (edit modifiers visually; it writes code for you) |
| **Toolbar** | Run button and simulator/device picker |
| **Debug area** (bottom) | Console for `print` output. Choose **Previews** or **Executable** as the source |

### Preview canvas modes
- **Live mode:** the view actually runs, so buttons and text fields respond.
- **Selectable mode:** clicking a view highlights its code and draws a blue frame showing how much space it takes.
- Zoom options: "Zoom to fit" is the handy one.
- Canvas device settings let you switch **color scheme** (light/dark), orientation and more.
- A preview only renders what that view's `body` contains. It can't navigate to a parent view, so a `dismiss()` does nothing in a child's preview. Test flows from the parent view.

### App entry point
```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```
`@main` marks where the app starts.

### Asset Catalog (`Assets.xcassets`)
- Holds the **App Icon** and images. For the icon, set Appearances to **None** and Size to **Single Size** if you only want to supply one icon (iOS 18 can generate dark and tinted variants).
- Drag images in. Xcode generates a type-safe **`ImageResource`** for each one, so `Image(.background)` works instead of `Image("background")`.

### Developer documentation
- **Option-click** a symbol for quick help, or use the Quick Help inspector → "Open in Developer Documentation".
- Apple's docs aren't written for beginners. Skim them for the summary, the code samples and the "conforming to" requirements.

---

## 3. SwiftUI Fundamentals: Views and the View Protocol

```swift
import SwiftUI

struct ContentView: View {      // a struct that conforms to the View protocol
    var body: some View {       // the one requirement: a computed `body`
        Text("Hello")
    }
}

#Preview {
    ContentView()
}
```

- A **protocol** is a set of rules a type must follow. `View` requires a `body` computed property that returns `some View`.
- **"View-ception":** everything on screen is a view inside a view. Stacks, text, images, buttons and your own custom views are all views, and the whole screen is one too.
- Views are **reusable**. You can use `VStack`, `Text` or your own views as many times as you like.
- Declarative UI: you describe *what* the UI should look like for the current data, and SwiftUI redraws it when that data (state) changes.
- Xcode colors your own types differently from built-in SwiftUI types, which helps you tell them apart.

### Creating a new view file
- **File → New → File from Template → SwiftUI View** gives you `import SwiftUI`, the struct, `body` and `#Preview`.
- **New Empty File** gives you a bare `.swift` file. You add `import SwiftUI` yourself.
- **Option-drag** a file in the Project Navigator to duplicate it, then rename the file, struct and preview.

---

## 4. Layout: Stacks, Spacer, Frames, Padding, Safe Area

### The three stacks
| Stack | Direction | Mental model |
|---|---|---|
| `VStack` | Top to bottom | Each new view pushes the others up. The group stays centered |
| `HStack` | Left to right | Each new view pushes the others sideways |
| `ZStack` | Back to front | The first child is at the back, the last is at the front. Good for backgrounds |

**How to build a layout:** break the design down by zooming in on it. Find which elements sit back-to-front (ZStack), top-to-bottom (VStack) and side-by-side (HStack), then nest the stacks. Lay out the stacks with `// comment` placeholders before you add real views.

```swift
ZStack {
    Image(.background).resizable().ignoresSafeArea()   // back layer
    VStack {
        Text("Title")
        HStack {
            Text("Left")
            Image(systemName: "equal")
            Text("Right")
        }
        Spacer()
        Button("Info") { }
    }
}
```

- An empty stack takes up **no space** and isn't visible.
- A stack grows and shrinks to fit its children.
- **Alignment** is set on the stack: `VStack(alignment: .leading)`, `ZStack(alignment: .bottom)`.

### Spacer
`Spacer()` fills all the space it can, pushing other views away. To push a button to the right:
```swift
HStack {
    Spacer()
    Button { } label: { Image(systemName: "info.circle.fill") }
        .padding(.trailing)
}
```
Right-click a view → **Embed in HStack** to wrap it quickly.

### Frame
```swift
.frame(height: 200)                       // fixed height
.frame(width: 100, height: 100)
.frame(maxWidth: .infinity)               // stretch to the parent's width
```
**`.infinity` doesn't mean infinite.** It means "as wide as the parent allows". Inside a 100-pt-wide container, `.infinity` is 100.

### Padding
```swift
.padding()               // default padding on all edges
.padding(.trailing)      // one edge
.padding(.top, 20)
.padding(.bottom, -5)    // negative padding pulls views closer
```

### Safe area
The **safe area** is the region not used by system UI (status bar, Dynamic Island, home indicator). Content stays inside it by default.
- `.ignoresSafeArea()` is fine for **backgrounds** only. Keep interactive content inside the safe area.

### Debugging layout
- Use the canvas's selectable mode, or
- Add `.border(.blue)` to a container so you can see its bounds while staying in live mode. Comment it out (`⌘ /`) when you're done.

---

## 5. View Modifiers (and Why Order Matters)

A **modifier** is a method chained after a view that returns a new, modified view.

- **Visual modifiers:** `padding`, `font`, `foregroundStyle`, `background`, `frame`, and so on.
- **Functional modifiers:** `sheet`, `onTapGesture`, `onChange`, `task`, `focused`, `popoverTip`, and so on.
- Some modifiers only work on certain views. `.resizable()` is only for `Image`, so `Text` won't autocomplete it.
- A modifier on a **container** applies to all its children (e.g. `foregroundStyle`, `multilineTextAlignment`, `keyboardType`). Putting the same modifier on a child **overrides** the container's value for that child.

### Order matters
Each modifier wraps everything above it. Think of the view as being rendered at that point before the next modifier applies.

```swift
Text("Copper")
    .padding(3)
    .frame(maxWidth: .infinity)
    .background(.brown)      // background covers text + padding + full-width frame

Text("Copper")
    .background(.brown)      // background hugs only the text
    .padding(3)
    .frame(maxWidth: .infinity)
```

The same applies to `clipShape`, `border`, `shadow` and others. If something looks wrong, check the modifier order first.

---

## 6. Core Built-in Views

### Image
```swift
Image(.goldPiece)                 // type-safe asset (ImageResource): typos give compile errors
Image("goldpiece")                // string name: a typo just fails silently at runtime
Image(systemName: "star.fill")    // SF Symbol

Image(.logo)
    .resizable()                  // allow resizing (images render at full size by default)
    .scaledToFit()                // keep aspect ratio (scaledToFill crops)
    .frame(height: 200)           // width follows automatically because of scaledToFit
```
Prefer `ImageResource` (`.name`) over strings. You get autocomplete and compile-time checks.

### Text
```swift
Text("Exchange Rates")
    .font(.largeTitle)              // .title, .title3, .headline, .caption, ...
    .fontWeight(.bold)
    .foregroundStyle(.white)
    .tracking(3)                    // letter spacing
    .multilineTextAlignment(.center)
```

### Button
Two forms:
```swift
// 1. Title + action: simple text button
Button("Done") {
    dismiss()
}
.buttonStyle(.borderedProminent)
.tint(.brown.mix(with: .black, by: 0.2))   // mix colors for custom shades
.font(.largeTitle)
.foregroundStyle(.white)

// 2. Action + label: fully custom design
Button {
    showInfo.toggle()
} label: {
    Image(systemName: "info.circle.fill")
        .font(.largeTitle)
        .foregroundStyle(.white)
}
```
Tip: keep design modifiers **inside the `label`** where you can. Depending on the button style, modifiers on the label and on the button don't always behave the same.

### TextField
```swift
@State private var amount = ""

TextField("Amount", text: $amount)       // placeholder (title key) + binding
    .textFieldStyle(.roundedBorder)      // the default style is invisible
    .multilineTextAlignment(.trailing)
    .keyboardType(.decimalPad)           // .numberPad, .emailAddress, ...
```
- A text field's value is **always a `String`**, even if the user types digits.
- It needs a **binding** (`$amount`) because both your code and the user can change the value.

### Shapes, backgrounds, clipping, shadows, overlays
```swift
.background(.black.opacity(0.5))
.clipShape(.capsule)
.clipShape(.rect(cornerRadius: 25))
.shadow(color: .black, radius: 10)

// Rounded border (a plain .border won't follow rounded corners)
.overlay {
    RoundedRectangle(cornerRadius: 25)
        .stroke(lineWidth: 3)
        .opacity(0.5)
}
```
`overlay` puts a view **in front** of another, like a single-layer ZStack.

### Making any view tappable
```swift
HStack { Image(.coin); Text("Coin") }
    .onTapGesture {
        showPicker.toggle()
    }
```

---

## 7. SF Symbols

- Apple's built-in icon library. Browse it with the free **SF Symbols app** from Apple's developer site.
- Using them makes your app look native and gives you built-in support for weights, colors, effects and animations.
- Not part of your asset catalog. Load them with `systemName:`.
- They behave like **both text and images**: `.font()` sizes them, or `.resizable()` plus a frame.

```swift
Image(systemName: "equal")
    .font(.largeTitle)
    .foregroundStyle(.white)
    .symbolEffect(.pulse)        // built-in animation
```

---

## 8. Swift Basics: Properties, Types, Let vs Var

### let vs var
```swift
let maxRetries = 3      // constant: can't be changed after it's set
var score = 0           // variable: can change later
score += 1
```
- Default to `let`. Use `var` only when the value really needs to change.
- Xcode flags this: "cannot assign to value: 'x' is a 'let' constant" and offers to fix it.

### Common types
| Type | Holds | Example |
|---|---|---|
| `Bool` | `true` / `false` | `var isOn = false` |
| `Int` | Whole numbers | `var count = 5` |
| `Double` | Decimal numbers (use for money, measurements) | `var price = 4.99` |
| `String` | Text: any characters, including digits and emoji | `let name = "Boo"` |
| Custom | Your own structs and enums | `var currency: Currency = .goldPiece` |

### Type inference vs annotation
```swift
var amount = ""                       // inferred String
var flag = false                      // inferred Bool
var currency: Currency = .silverPiece // annotation needed: `.silverPiece` alone can't be inferred
var currency2 = Currency.silverPiece  // equivalent: fully qualified value
let image: ImageResource              // no initial value → annotation required
```
**Rule:** Swift always needs to know a property's **type** when it's declared, but not necessarily its **value**. If you give a value, Swift can usually infer the type, so don't repeat it unnecessarily.

### String interpolation and print debugging
```swift
print("showInfo value: \(showInfo)")
let msg = "We're on loop \(index)"
```
`print` writes to the console, which is quick for checking values. Remove debug prints when you're done.

### Bool toggle
```swift
isOn.toggle()   // true ↔ false
```

### Naming
Property names are up to you. Swift doesn't care, but **your future self and your teammates do**. Use short, descriptive names (`showExchangeInfo`, not `x1`). Match file names to type names.

### Comments
```swift
// single-line comment     (⌘ / toggles comments on the selected lines)
```
Commenting out code is a quick way to test without it.

---

## 9. Property Wrappers and Data Flow

A **property wrapper** (`@Something`) adds behavior around a property. SwiftUI views are **structs, which are immutable**, so you can't just change a `var` from inside `body` or a button action. You'll get **"Cannot assign to property: 'self' is immutable"**. Wrappers solve this.

### @State: a view's own changeable data
```swift
struct ContentView: View {
    @State private var showInfo = false      // the source of truth lives here

    var body: some View {
        Button("Info") { showInfo.toggle() } // changing it redraws the view
    }
}
```
- Lets a property be read **and written**, with storage managed by SwiftUI.
- When the value changes, SwiftUI **re-renders** the view's body (fast enough to look instant).

### Bindings and `$`: two-way communication
Putting `$` in front of a `@State` property gives a **`Binding`**, a read/write reference to the same storage. Use it whenever another view or control needs to *change* your value:
```swift
TextField("Amount", text: $amount)       // the user's typing updates `amount`
.sheet(isPresented: $showInfo) { ... }   // dismissing sets showInfo back to false
```

### @Binding: a child view that changes its parent's data
Without `@Binding`, passing a value down is **one-way**. The child gets a copy, and its changes never reach the parent.

```swift
// Child: doesn't own the data, it borrows it
struct Picker: View {
    @Binding var selection: Currency
    var body: some View {
        Text(selection.name)
            .onTapGesture { selection = .goldPiece }  // writes back to the parent
    }
}

// Parent: owns the source of truth
struct Parent: View {
    @State private var currency: Currency = .silverPiece
    var body: some View {
        Picker(selection: $currency)   // pass the binding with $
    }
}
```
- Decide **who owns the data** (the source of truth, usually the top-level view). Everyone else binds to it.
- Bindings can be chained through several levels (parent → child → grandchild). Each level only knows its direct neighbor, but the value flows all the way through.
- Property names don't need to match across views (`left` → `top` → `currency`).

### Previews with bindings: @Previewable
A preview can't pass a plain value to a `@Binding`. Create preview-only state:
```swift
#Preview {
    @Previewable @State var currency: Currency = .silverPiece
    Picker(selection: $currency)
}
```

### @Environment: read values SwiftUI provides
```swift
@Environment(\.dismiss) var dismiss   // must be `var`

Button("Done") { dismiss() }          // call it as a function, with ()
```
- `@Environment(\.keyPath)` exposes built-in values or actions such as `dismiss`, `colorScheme` and others. You can also define your own.
- `dismiss` closes the current presentation (sheet, navigation push).
- You must declare it in **each view** that needs it.

### @FocusState: track which field has focus
```swift
@FocusState private var leftTyping: Bool    // Bool is implied

TextField("Amount", text: $leftAmount)
    .focused($leftTyping)                   // true while the cursor is in this field
```
See [Section 20](#20-observing-changes-onchange-and-focusstate) for a practical use.

### Choosing a wrapper
| Situation | Use |
|---|---|
| A value the view owns and changes | `@State` (usually `private`) |
| A value owned by a parent that the child must change | `@Binding` |
| A value passed in that never changes inside the view | Plain `let` |
| A system-provided value or action | `@Environment` |
| Keyboard or field focus | `@FocusState` |

---

## 10. Reusable Custom Views and Instances

### Extract Subview
Right-click a piece of view code → **Extract Subview**. Xcode moves it into a new struct (named `ExtractedView`) in the same file.
- **⌘-click** a type to jump to its definition.
- Moving it to its own file changes nothing at runtime. It's purely organization (but do it, so files stay small and findable).
- Rename safely with **right-click → Refactor → Rename**, which updates every usage across the project.

### Parameterize with `let` properties
```swift
struct ExchangeRate: View {
    let leftImage: ImageResource      // no default: the caller must provide it
    let text: String
    let rightImage: ImageResource

    var body: some View {
        HStack {
            Image(leftImage).resizable().scaledToFit().frame(height: 33)
            Text(text)
            Image(rightImage).resizable().scaledToFit().frame(height: 33)
        }
    }
}

// Usage: one definition, many instances
ExchangeRate(leftImage: .goldPiece,  text: "1 Gold Piece = 4 Gold Pennies",   rightImage: .goldPenny)
ExchangeRate(leftImage: .silverPiece, text: "1 Silver Piece = 4 Silver Pennies", rightImage: .silverPenny)
```
- Use `let` here because, within **one instance**, the values never change after creation. Different instances can still hold different values.
- A view can't be shown until all its stored properties have values, so the compiler makes callers (including `#Preview`) supply them. Use the "Fix" button to insert the arguments.
- Declaring a property isn't enough. It only appears on screen once you **use it inside `body`**.

### Instances
An **instance** is one concrete copy built from a type. Every `Text("...")` you write is a separate instance of `Text` with its own content, and the same goes for your custom views. Instances are independent: changing one doesn't affect another (unless they share a binding).

---

## 11. Presenting Screens: Sheets and Dismiss

```swift
struct ContentView: View {
    @State private var showInfo = false

    var body: some View {
        ZStack {
            Button("Info") { showInfo.toggle() }
        }
        .sheet(isPresented: $showInfo) {   // watches the Bool
            ExchangeInfo()
        }
    }
}

struct ExchangeInfo: View {
    @Environment(\.dismiss) var dismiss
    var body: some View {
        Button("Done") { dismiss() }
    }
}
```
- A sheet is driven by **state, not by the button**. It watches the Bool from anywhere in the view, so you can attach `.sheet` to any view in the body. A common convention is the **outermost container**.
- It needs a **binding** because dismissing (swipe down or `dismiss()`) must set the Bool back to `false`.
- Users can swipe down to dismiss, but add an explicit **Done** button too for clarity.
- You can stack several `.sheet` modifiers, one per Bool.

---

## 12. Grids, Lazy Containers, and ForEach

### LazyVGrid
```swift
let columns = [GridItem(), GridItem(), GridItem()]   // 3 columns

LazyVGrid(columns: columns) {
    ForEach(Currency.allCases) { currency in
        CurrencyIcon(image: currency.image, name: currency.name)
    }
}
```
- Each `GridItem` is a column. Items fill left to right, then wrap to a new row.
- `GridItem(.flexible())`, `.fixed(100)` and `.adaptive(minimum:)` control sizing.
- `LazyHGrid` grows horizontally.

### Lazy vs regular containers
- `VStack` / `HStack` create **all** children immediately, even off-screen ones.
- `LazyVStack`, `LazyHStack`, `LazyVGrid` and `LazyHGrid` create children **only when they're about to appear**, which saves memory and processing for long scrolling content (hundreds or thousands of items).
- For a small, always-visible set, lazy vs eager makes no practical difference.

### ForEach
A container **view** that builds its content once per element of a collection or range. You write the content once (DRY).

```swift
ForEach(0..<5) { _ in            // `_`: we don't need the index
    Text("Hello")
}

ForEach(0..<5) { index in        // named: we use it
    Text("We're on loop \(index)")
}

ForEach(items) { item in ... }   // collection of Identifiable values
```

### Ranges
| Syntax | Name | Includes |
|---|---|---|
| `0..<5` | Half-open `Range` | 0, 1, 2, 3, 4 |
| `0...4` | `ClosedRange` | 0, 1, 2, 3, 4 |

`ForEach` accepts a half-open `Range<Int>`, not a `ClosedRange`.

### Zero-based counting
Programming counts from **0** (array indexes, default enum raw values, ranges). It started as an efficiency choice and is now universal.

### `_` as a placeholder name
`_` means "this value exists, but I don't need to name or use it". It's used in closures (`{ _ in }`), function argument labels, and ignored tuple parts.

---

## 13. Models: Struct, Class, Enum

A **model** describes a kind of thing in code: its data (properties) and behavior (functions). It's a **blueprint**. You create **instances** from it. Swift's own `String`, `Int` and `Double` are models (structs) too.

```swift
struct Puppy {
    let breed: Breed          // never changes → let
    let furColors: [Color]
    var name: String
    var age = 0               // default value: type inferred, can be omitted when creating

    func eat() { /* ... */ }
    func takeBath() { /* ... */ }
}

enum Breed { case labrador, poodle, dalmatian }

let pongo = Puppy(breed: .dalmatian,
                  furColors: [.black, .white],
                  name: "Pongo")              // age uses default 0
pongo.eat()                                   // only Pongo eats
```

| Kind | When to use |
|---|---|
| `struct` | **Default choice** (Apple recommends it). Value type with stored properties and functions; unlimited instances |
| `class` | When you need class-specific features (reference semantics, inheritance, shared mutable state) |
| `enum` | A **fixed, known set of options** (compass directions, planets, currencies). Has **cases**, not stored properties |

- Don't set defaults in a model unless *every* instance should start with that value.
- One model often needs others (`Puppy` needs `Breed`).
- For long initializers, put each argument on its own line for readability.
- Properties and functions can be split across files (e.g. with extensions) for organization. They're still part of the same model.

---

## 14. Enums in Depth: Cases, Raw Values, CaseIterable, Identifiable

```swift
enum Currency: Double, CaseIterable, Identifiable {
    case copperPenny = 6400
    case silverPenny = 64
    case silverPiece = 16
    case goldPenny   = 4
    case goldPiece   = 1          // base unit

    var id: Currency { self }     // satisfies Identifiable
}
```

### Cases and dot syntax
```swift
let c: Currency = .goldPiece      // the type is known, so `.case` is enough
let d = Currency.goldPiece
```

### Raw values
- Attach one value of a single type to each case: `enum X: String`, `: Int`, `: Double`.
- Access it with `.rawValue`: `Currency.goldPenny.rawValue // 4.0`
- Raw values must be **unique**.
- If you don't set them, Swift auto-assigns: numbers count up from **0**, and `String` raw values default to the **case name**.
- Raw values let you attach data (like an exchange rate) to each fixed option.

### Think of cases as subtypes
You can create any number of instances of `.silverPenny`. An enum just guarantees every instance is *one of* the listed cases.

### CaseIterable
Gives you `Currency.allCases`, an **array of every case** in declaration order. Ideal for `ForEach`, pickers and lists.

### Identifiable
`ForEach` needs to tell elements apart. Conform to `Identifiable` by providing an `id` property. Swift is **type safe**, so even if your values are obviously unique, you must *declare* that they are.
```swift
var id: Currency { self }        // each case is unique
// or
var id: Double { rawValue }      // works if raw values are unique
```
Enums can't have stored properties, so `id` is a computed property.

---

## 15. Computed Properties

A property whose value is **calculated each time it's accessed** rather than stored.

```swift
extension Currency {
    var name: String {
        switch self {
        case .copperPenny: "Copper Penny"
        case .silverPenny: "Silver Penny"
        case .silverPiece: "Silver Piece"
        case .goldPenny:   "Gold Penny"
        case .goldPiece:   "Gold Piece"
        }
    }

    var image: ImageResource {
        switch self {
        case .copperPenny: .copperpenny
        case .silverPenny: .silverpenny
        case .silverPiece: .silverpiece
        case .goldPenny:   .goldpenny
        case .goldPiece:   .goldpiece
        }
    }
}
```
- Must be `var` (the value can differ on every access) and must have an **explicit type**.
- `body` in every SwiftUI view is a computed property.
- Enums use computed properties to attach extra data (names, images, colors) to each case.

| Stored property | Computed property |
|---|---|
| Holds a value in memory | Calculates on access |
| `let` or `var` | Always `var` |
| Can be wrapped (`@State`, ...) | Not wrapped with storage wrappers |
| Type can be inferred | Type must be written |

---

## 16. Control Flow: if, switch, guard

### `=` vs `==`
- `=` **assigns** a value: `x = 5`
- `==` **compares** for equality: `if x == 5`

### if / else if / else
```swift
if house == redHouse {
    goLeft()
} else if house == yellowHouse {
    goStraight()
} else {
    goRight()          // runs when nothing above matched
}
```
- Conditions are checked top to bottom, and only the **first** matching branch runs.
- If there's no `else` and nothing matches, nothing runs.
- For a Bool, skip `== true`: write `if isTyping { ... }`.

Inside SwiftUI `body`, `if/else` chooses which views to build:
```swift
if selected == currency {
    CurrencyIcon(...).shadow(color: .black, radius: 10)
} else {
    CurrencyIcon(...).onTapGesture { selected = currency }
}
```

### switch
```swift
switch direction {
case .north: print("Up")
case .south: print("Down")
default:     print("Sideways")   // catch-all
}
```
- Must be **exhaustive**: cover every case or add `default`.
- Shorter than long if/else chains, especially with enums.
- Xcode can auto-fill all enum cases when you type `switch self` and choose the suggestion.
- `switch` cases are unrelated to `enum` cases despite the shared word.

### guard: exit early when something isn't valid
```swift
guard let value = Double(input) else {
    return ""          // bail out instead of crashing
}
// `value` is safely available from here on
```
- Reads as "make sure this is true, otherwise leave".
- `else` is required and must exit the scope (`return`, `throw`, `break`, `continue`).
- Validate user input instead of assuming it's correct. Users *will* type letters into number fields.

---

## 17. Collections: Arrays (and Friends)

Swift's three main collection types:
| Type | Description |
|---|---|
| **Array** | **Ordered** list of same-typed values, accessed by index |
| **Set** | Unordered, unique values |
| **Dictionary** | Key–value pairs |

```swift
let fixed = ["Pongo", "Purdy", "Beethoven"]   // known contents
var puppies: [Puppy] = []                      // empty: type must be written
puppies.append(newPuppy)

fixed[0]     // "Pongo": indexes start at 0
fixed[1]     // "Purdy"
```
- Use `var` if you'll add, remove or reorder items.
- `ForEach` takes a collection (often an array of `Identifiable` values).

---

## 18. Functions

```swift
func closeEyes() { ... }                      // no input, no output

func hangOut(at address: String) { ... }      // input parameter

func convert(_ amountString: String, to currency: Currency) -> String {
    guard let amount = Double(amountString) else { return "" }
    let converted = (amount / self.rawValue) * currency.rawValue
    return String(format: "%.2f", converted)
}

// Call site reads like English:
let result = leftCurrency.convert(leftAmount, to: rightCurrency)
```

### Terminology
- **Parameters**: inputs declared in the function definition.
- **Arguments**: values passed when you call it.
- **`-> Type`**: the return type. **`return`** sends the value back. If you declare a return type, every path must return.
- A function that declares no return type returns nothing (`Void`).

### Argument labels vs parameter names
```swift
func convert(_ amountString: String, to currency: Currency)
//           ^ label         ^ name    ^label ^ name
```
- **Argument label**: used at the **call site**. `_` means no label.
- **Parameter name**: used **inside** the function body.
- With only one name, it's used for both.
- Use labels to make calls read naturally (`convert(x, to: y)`).

### Functions vs computed properties
Both run code on demand, but functions can **take parameters**, and computed properties can't.

> No compiler errors doesn't mean correct behavior. A placeholder `return ""` compiles but does nothing useful. Always test the logic.

### Number formatting
```swift
String(format: "%.2f", 2.0)    // "2.00": limit a Double to 2 decimal places
```
`Double`s can show long, imprecise decimals (`2.0000000001`), so format them before displaying.

---

## 19. Scope and `self`

### Scope
Scope is a piece of code's "circle of awareness". When you use a name, Swift looks in the **nearest scope first** (e.g. inside a `ForEach` closure), then moves outward (stack → view struct → file). It **stops at the first match**.

- Two properties with the same name in **different scopes** is allowed (**shadowing**), but the inner one wins.
- Two properties with the same name in the **same scope** is a compile error ("invalid redeclaration").
- A view can't access another view's properties directly. Pass data in or use bindings.

### self
`self` is **the current instance**: the one this code is running on. Every struct, class and enum instance has it automatically.

```swift
struct Grid: View {
    @Binding var currency: Currency
    var body: some View {
        ForEach(Currency.allCases) { currency in        // shadows the property
            if self.currency == currency { ... }        // self.currency = the struct's property
        }
    }
}
```
Use `self.` to reach the type's own property when a local name shadows it. Alternatively, choose distinct names (e.g. `selectedCurrency`).

In an enum, `switch self` means "whichever case this instance is".

---

## 20. Observing Changes: onChange and FocusState

### onChange: run code when a value changes
```swift
.onChange(of: leftAmount) {
    rightAmount = leftCurrency.convert(leftAmount, to: rightCurrency)
}
```
- It watches a property, not a view. Like `.sheet`, it can be attached anywhere in the body, and a common convention is the top-level container.
- Watch every input that should trigger a recalculation (both amounts **and** both selections).

### The feedback-loop problem
Two `onChange` handlers that update each other's values cause a ping-pong effect. For example, A changes B, B's handler changes A, and rounding drifts (5 → 0.31 → 4.96).

**Fix:** only react when the user is actually editing that field.
```swift
@FocusState private var leftTyping: Bool
@FocusState private var rightTyping: Bool

TextField("Amount", text: $leftAmount).focused($leftTyping)
TextField("Amount", text: $rightAmount).focused($rightTyping)

.onChange(of: leftAmount) {
    if leftTyping {
        rightAmount = leftCurrency.convert(leftAmount, to: rightCurrency)
    }
}
.onChange(of: rightAmount) {
    if rightTyping {
        leftAmount = rightCurrency.convert(rightAmount, to: leftCurrency)
    }
}
.onChange(of: leftCurrency) {
    leftAmount = rightCurrency.convert(rightAmount, to: leftCurrency)
}
.onChange(of: rightCurrency) {
    rightAmount = leftCurrency.convert(leftAmount, to: rightCurrency)
}
```
Every `TextField` has a hidden "is focused" Bool. `.focused($prop)` binds it to your `@FocusState` property.

---

## 21. Optionals, nil, Errors, and `try?`

### Optionals
```swift
var message: Text?           // either a Text value or nil
var nickname: String?        // defaults to nil when no value is given
```
- `Type?` means "a value of this type, **or no value**".
- `nil` = no value at all. Only optionals can be `nil`.
- Use an optional whenever a value might legitimately be absent.
- Conversions that can fail return optionals: `Double("abc")` is `nil`, which is why `guard let` / `if let` are used to **unwrap** them safely.

### Throwing functions and try
- A function marked `throws` can fail by **throwing an error**.
- You must call it with `try` (and handle the error), or:
- **`try?`**: attempt it and, if it throws, return `nil` and carry on. No crash, but you lose the error details.

```swift
try? Tips.configure()   // if configuration fails, tips just won't show
```
(`do / try / catch` is the full error-handling form.)

---

## 22. Frameworks and Imports

- Apple ships hundreds of frameworks (SwiftUI, TipKit, MapKit, SwiftData, and many more). See *Developer Documentation → Technologies*.
- Each file **imports only what it needs** (`import SwiftUI`, `import TipKit`). Loading everything everywhere would make builds slow.
- **"Cannot find type 'X' in scope"** often means a missing import. For example, `ImageResource` lives in SwiftUI (via DeveloperToolsSupport), so a plain Swift model file using it needs `import SwiftUI`.
- A file can import several frameworks.

---

## 23. TipKit

Apple's framework for **contextual feature-discovery tips** (e.g. "You can tap this").

### 1. Define a tip
```swift
import TipKit

struct CurrencyTip: Tip {
    var title = Text("Change Currency")                 // required
    var message: Text? = Text("Tap the left or right currency to change it.")  // optional
    var image: Image? = Image(systemName: "hand.tap.fill")                    // optional
}
```
`title` is the only requirement. `message` and `image` must be optionals (`Text?`, `Image?`) because the `Tip` protocol defines them that way.

### 2. Configure TipKit once, early
```swift
.task {
    try? Tips.configure()      // must run before any tip can display
}
```

### 3. Attach the tip to a view
```swift
let currencyTip = CurrencyTip()

HStack { ... }
    .popoverTip(currencyTip, arrowEdge: .bottom)   // attach to the view the arrow should point at
    .onTapGesture {
        showPicker.toggle()
        currencyTip.invalidate(reason: .actionPerformed)  // user learned it, so hide it for good
    }
```
- Unlike `.sheet` or `.onChange`, `popoverTip` **must** be attached to the specific view it points at.
- Invalidate the tip once the user has done the action, so it doesn't keep nagging them.
- Tips can be unreliable in previews and the simulator. **Deleting and reinstalling the app** resets their state.

---

## 24. The `.task` Modifier

```swift
.task {
    // runs when the view appears (async-capable)
}
```
- Runs code when the view appears, and supports `async` work. It's cancelled automatically if the view disappears.
- Useful for setup work (configuring frameworks, loading data). Unrelated to TipKit itself; it's just a good place to call `Tips.configure()`.

---

## 25. Testing: Preview vs Simulator vs Device

| | Preview | Simulator | Real device |
|---|---|---|---|
| Speed | Fastest | Medium | Slower to deploy |
| Realism | Limited to that view's body | Close to real | Real |
| Use for | Building UI, quick logic checks | Full app flows, keyboards, rotation | Final checks, performance, hardware |

Always run the finished app on the **simulator** (or a device). Previews hide problems.

### Simulator tips
- **I/O → Keyboard → Connect Hardware Keyboard:** untick it to use the on-screen keyboard like a real iPhone.
- Toolbar: **Home**, **Screenshot** (saved to Desktop, handy for App Store listings), **Rotate**.
- **File → Record Screen** for demo videos.
- **Features:** toggle dark mode, Face ID and location simulation.
- Delete the app from the simulator home screen to reset its stored state.
- Console noise from Apple frameworks is normal. Only dig into it when something's actually broken.

### Edge cases to test
- Wrong input (letters in a number field): the app should not crash.
- Both input paths (typing in either field, changing either selection).
- Dismissing sheets both ways (swipe and button).
- Dark mode, rotation, small screens.

---

## 26. Dark Mode and Orientation

### Dark mode
- Toggle **color scheme** in the canvas device settings, or Features → Toggle Appearance in the simulator.
- Default text colors adapt (black ↔ white), which can make text unreadable on a fixed-color background image.
- Fix it by setting `foregroundStyle` on the container, and override on individual children where needed:
```swift
VStack { ... }
    .foregroundStyle(.black)       // applies to all text inside

Button("Done") { }
    .foregroundStyle(.white)       // overrides for this view
```

### Orientation
Target → General → **Device Orientation**: untick Landscape Left/Right for portrait-only apps.

---

## 27. Coding Practices Checklist

- [ ] Lay out the structure first (stacks and comments), then fill in views.
- [ ] Use the design breakdown approach: find ZStack/VStack/HStack groupings by "zooming in".
- [ ] **DRY**: extract repeated UI into custom views, and use `ForEach` for repeated items.
- [ ] One view per file, with the file name matching the type name.
- [ ] Descriptive, concise names.
- [ ] Put properties at the top of a type (convention).
- [ ] Prefer `let`, and use `var` only when needed.
- [ ] Use type-safe `ImageResource` (`.name`) over string image names.
- [ ] Rename with **Refactor → Rename**, never by hand.
- [ ] Decide the **single source of truth** (`@State` in the owner), and give children `@Binding`.
- [ ] Validate input with `guard`, and never assume the user types what you expect.
- [ ] Format numbers for display.
- [ ] Remember that modifier order matters.
- [ ] Attach state-driven modifiers (`sheet`, `onChange`, `task`) where they make sense to you. The top-level container is a clean convention.
- [ ] Keep interactive content inside the safe area.
- [ ] Test light and dark mode, and lock orientation if landscape isn't designed.
- [ ] Make tappable things discoverable (TipKit, visual cues).
- [ ] Remove debug `print`s and `.border`s before shipping.
- [ ] Test on the simulator or a device, not just the preview.

---

## 28. Xcode Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘ R` | Run |
| `⌘ C / ⌘ V / ⌘ X` | Copy / paste / cut |
| `⌘ Z` / `⌘ ⇧ Z` | Undo / redo |
| `⌘ /` | Toggle comment on the selected lines |
| `⌘ + click` | Jump to definition |
| `⌥ + click` | Quick Help popup for a symbol |
| `⌥ + drag file` | Duplicate a file in the navigator |
| `Tab` | Accept a predictive code suggestion / move to the next placeholder |
| `Enter` on autocomplete | Expand the full snippet |
| Right-click → Extract Subview | Move view code into its own struct |
| Right-click → Refactor → Rename | Rename everywhere |
| Right-click → Embed in HStack/VStack | Wrap a view in a stack |

---

## 29. Interview Q&A

**Q: What is SwiftUI, and how does it differ from UIKit?**
SwiftUI is Apple's declarative UI framework. You describe the UI as a function of state, and SwiftUI updates the screen when state changes. UIKit (with storyboards) is imperative: you create and mutate view objects manually. SwiftUI gives you live previews and needs far less code.

**Q: Why are SwiftUI views structs?**
They're lightweight value types that are cheap to create and throw away. SwiftUI recreates them often, and the persistent state lives outside the struct in storage managed by SwiftUI (via `@State` and friends).

**Q: What does `some View` mean?**
An opaque return type: "this returns one specific type that conforms to `View`". The compiler knows the concrete type, but callers don't need to.

**Q: Explain `@State` vs `@Binding`.**
`@State` owns a value and triggers re-renders when it changes. `@Binding` is a reference to someone else's state, so a child can read and write the parent's value. Pass a binding with `$`.

**Q: Why do I get "self is immutable" when changing a property in a view?**
Views are structs, and `body` can't mutate them. Wrap the property in `@State` (or `@Binding`) so SwiftUI manages its storage.

**Q: What is the `$` prefix?**
It accesses a property wrapper's *projected value*. For `@State`, `@Binding` and `@FocusState`, that's a `Binding`, giving two-way access.

**Q: What does `@Environment(\.dismiss)` do?**
It reads the dismiss action from the view's environment. Calling `dismiss()` closes the current sheet or navigation destination. It has to be declared with `var`.

**Q: How does `.sheet(isPresented:)` work?**
It watches a Bool binding: `true` presents the content and `false` dismisses it. Because it's state-driven, it can be attached anywhere in the view hierarchy.

**Q: Why does modifier order matter?**
Each modifier wraps the view produced by everything before it. `padding` then `background` colors the padded area, while `background` then `padding` colors only the original content.

**Q: `let` vs `var`?**
`let` is a constant that can't change once set. `var` is a variable. Prefer `let` for safety and clarity.

**Q: Stored vs computed property?**
A stored property keeps a value in memory. A computed property calculates its value every time it's accessed, must be `var`, and must declare its type.

**Q: struct vs class vs enum?**
A struct is a value type and the default choice. A class is a reference type with inheritance, used when you need shared identity. An enum models a fixed set of cases, optionally with raw or associated values.

**Q: What are raw values?**
A fixed value of one type attached to each enum case (e.g. `case gold = 1.0`), accessed via `.rawValue`. They must be unique. Integer types auto-increment from 0, and strings default to the case name.

**Q: What do `CaseIterable` and `Identifiable` give you?**
`CaseIterable` synthesizes `allCases`, an array of every case. `Identifiable` requires an `id` so SwiftUI (e.g. `ForEach`, `List`) can uniquely track each element.

**Q: Why does `ForEach` need identifiable data?**
So SwiftUI can tell elements apart across updates and correctly insert, remove or animate items.

**Q: What does "lazy" mean in `LazyVStack` / `LazyVGrid`?**
Children are created only when they're about to appear on screen. It saves memory and CPU for large collections.

**Q: `0..<5` vs `0...4`?**
Half-open range vs closed range. Both cover 0–4, but `ForEach` requires a half-open `Range`.

**Q: What is `_` used for?**
It ignores a value or name you don't need: unused closure parameters, or omitting an argument label (`func f(_ x: Int)`).

**Q: Argument label vs parameter name?**
The label is used at the call site and the name inside the function. `func convert(_ amount: String, to currency: Currency)` is called as `convert("5", to: .gold)`.

**Q: What does `guard` do, and how is it different from `if`?**
`guard` checks a condition and must exit the scope if it fails. Unwrapped values stay available afterward. It's used for early exit and validation, and keeps the "happy path" unindented.

**Q: `if` vs `switch`?**
Both are conditionals. `switch` must be exhaustive and is cleaner for many discrete cases, especially enums. `if` suits simple boolean conditions.

**Q: What is an optional?**
A type that can hold either a value or `nil` (`String?`). Unwrap it safely with `if let`, `guard let` or `??`.

**Q: What's the difference between `try`, `try?` and `try!`?**
`try` requires handling the error (in `do/catch` or by propagating it). `try?` turns an error into `nil`. `try!` crashes on error, so avoid it.

**Q: What is `self`?**
The current instance. Use it to tell a type's property apart from a shadowing local variable, or in `switch self` inside enums.

**Q: What is scope?**
The region of code where a name is visible. Lookup goes from the innermost scope outward, and the first match wins.

**Q: How do you stop two `onChange` handlers updating each other forever?**
Gate each update on which field the user is editing, using `@FocusState` and `.focused()`.

**Q: What does `@FocusState` do?**
It tracks keyboard or field focus. Bind it with `.focused($state)` to read (or set) which field is active.

**Q: What is `.task` used for?**
To run (async) work when a view appears. It's cancelled automatically when the view disappears.

**Q: What is TipKit?**
A framework for showing feature-discovery tips. Define a `Tip` (a title is required), call `Tips.configure()` at startup, attach it with `.popoverTip()` or `TipView`, and call `invalidate(reason:)` once the user performs the action.

**Q: What is the safe area?**
The part of the screen not covered by system UI. Keep content inside it, and use `.ignoresSafeArea()` only for decorative backgrounds.

**Q: How do you convert user text to a number safely?**
`guard let value = Double(text) else { return }`. The initializer returns an optional, so invalid input becomes `nil` instead of crashing the app.

**Q: How do you format a Double to 2 decimal places?**
`String(format: "%.2f", value)`, or the modern `value.formatted(.number.precision(.fractionLength(2)))`.

**Q: MVC vs MVVM?**
Both separate data (Model) from UI (View). MVC uses a Controller to mediate (classic UIKit). MVVM uses a ViewModel that exposes view-ready state, which fits SwiftUI's data-binding style.

**Q: What is DRY?**
"Don't Repeat Yourself." Extract repeated code into reusable views, functions or loops so changes happen in one place.
