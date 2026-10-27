### E++ Wiki: The Basics

Welcome to E++. This page covers the foundational concepts of the language without diving into code syntax yet. Think of this as your conceptual map before you start building.

#### What Is E++?

E++ is a programming language designed to read like English. It treats code as conversation, not cryptography. There are no parentheses, no semicolons, no arcane symbols. Statements end with periods or newlines. Variables live in single quotes. Math uses bare words. Strings use double quotes. Comments are called "notes" and wrapped in square brackets.

The goal is readability as a first principle. If you can read it aloud and it sounds like a sentence, it’s probably valid E++.

#### The Three Golden Rules

Everything in E++ revolves around three non-negotiable rules:

1.  **NO quotes for math.** Bare numbers and operators evaluate. Quoted numbers are literal text.
2.  **SINGLE quotes for variables.** Variable names always live in single quotes. Double quotes for variables is an error.
3.  **DOUBLE quotes for strings.** Text you want printed literally goes in double quotes.

These rules are enforced consistently across all three engines. Violating them produces deterministic errors with specific codes, line numbers, and caret positions.

#### Project Files

E++ uses two file extensions:

-   `.enpp` — Code without any libraries. Plain E++.
-   `.enppl` — Code that uses one or more libraries.

This distinction is strict. The IDE and CLI enforce it. A file saved with the wrong extension will be rejected rather than misinterpreted.

Projects are sealed with encryption. Saving and opening projects requires keys managed by the Studio or CLI. Keys can be exported as keyrings and imported on other machines. A project file that E++ did not save is refused entirely—no partial reads, no silent corruption.

#### Libraries

Libraries extend E++’s vocabulary. They are added using human-readable syntax (`add the "X" library`). Each library unlocks new words and capabilities:

-   **Python** — Runs Python code natively (not pyodide). Gated behind explicit import. Multi-line blocks preserve indentation. Standard modules work; `turtle` is prohibited.
-   **Math / Random / Strings / Colors / Console / Time / Files / System** — Classic utilities: square roots, percentages, dice rolls, string manipulation, ANSI colors, timestamps, file I/O, system commands.
-   **Draw** — Sprite-based graphics with movement syntax. Pixel values are strings. Integrates with the Picture Book System.
-   **Game** — Actors, collisions, game loops, window management. Studio-only.
-   **Keyboard** — Key press detection with forgiving naming. Works in both Studio and standalone zip.
-   **ImprovedWait / ImprovedWaitLite** — Named waits, cancellable timers, actor control. Split between Studio (full) and zip (lite).

Libraries are not optional decorations—they gate functionality. Using a feature before adding its library produces a clear error.

#### The Three Engines

E++ runs on three engines that agree with each other:

-   **Native C++ engine** — Fastest. CLI-driven. Full project support.
-   **Python runtime** — Single-file. Portable. Same behavior as C++.
-   **Browser Studio** — Zero-dependency. Offline-capable. Includes tutorials, Game Library, and full ImprovedWait.

All three produce identical errors, identical output, and identical behavior. Code written in one runs unchanged in the others.

#### The Studio

The Studio is the web-based IDE. It includes:

-   Code editor with syntax highlighting
-   Console output
-   File management (new, import, save, download)
-   Key management
-   Tutorial system (card-by-card, output-checked)
-   Image panel for linking sprites to actor names
-   Feature suggestion button tied to public issue tracker
-   E++.zip download button for portable offline use

The Studio verifies and loads the lexer from `epp_language.zip` at startup. If missing, execution stops with a clear error.

#### Deterministic Diagnostics

Every error has a code (E101–E702), a reason, and a help message. Errors are identical across all three engines. No guessing. No engine-specific quirks. If something breaks, you know exactly what broke, where, and why.

#### What Comes Next

This page covered concepts, not syntax. The next wiki pages will cover:

-   Language reference (full syntax catalog)
-   Library reference (per-library word lists and examples)
-   Tutorial guide (how to use the card system)
-   CLI reference (commands, flags, keyring management)
-   Project structure (file layout, build tools, testing)

Start here. Understand the rules. Then write code that reads like English.