### E++ Wiki: The Basics (Code in Action)

This page shows how E++ code actually works in practice, beyond the Golden Rules. These are the building blocks you’ll use in every program.

#### Comments (Notes)

Comments are called **notes** and use square brackets:
```epp
note [This is a comment in E++]
note [Notes are ignored during execution]
say "Hello". note [Inline notes work too]
```
Using `//` or `#` triggers error `E101`. Only square brackets are valid.

#### Variables & Assignment

Variables are defined with `let`, `define`, or `ask`:
```epp
let 'x' be 10.
define 'name' as Adonis.
ask "What is your name?" and save answer as 'username'.
```
Variable references always use single quotes: `say 'x'` prints the value of `x`. Bare words without quotes are treated as math or keywords, never as variable names.

#### Conditionals

IF blocks use `then` and support multi-line actions with `and`:
```epp
if 'score' is greater than 90 then say "Excellent!".

if 'score' is greater than 90 then
    say "Excellent!"
    and say "Keep it up!".
otherwise say "Try again!".
```
`otherwise` must be on its own line immediately after the `if` block. Putting it on the same line as `then` triggers `E103`. Chained conditionals use `and` to connect multiple actions under one condition.

#### Loops

E++ supports two loop types:
```epp
repeat 5 times:
    say "Hello!".
end repeat.

while 'counter' is less than 10 do:
    increase 'counter' by 1.
end while.
```
Both use colon-delimited blocks and explicit end markers. There are no braces or indentation-based scoping.

#### Saying Things

`say` handles output with automatic spacing:
```epp
say "Score: " plus 'score' plus "!".
say 1 plus 1.
say "Result: " plus 2 times 3.
```
Multiple parts separated by `plus` are concatenated with a single space between them. Math expressions evaluate before printing. Quoted text prints literally.

#### Adding Libraries

Libraries unlock new vocabulary:
```epp
add the "Math" library.
say the square root of 144.

add the "Python" library.
run the python code "print('Hello from Python')".
```
Using a library feature before adding it triggers `E301`. Library names are case-sensitive and must match exactly.

#### Project File Types

-   `.enpp` files contain plain E++ with no libraries
-   `.enppl` files contain E++ that uses one or more libraries

The IDE enforces this distinction. Saving a file with libraries as `.enpp` will fail. Opening a `.enppl` file without the required key will trigger `E5xx` errors.

#### What’s Next

Now that you’ve seen code in action, check out:
-   **Language Reference** – Full syntax catalog with every keyword and operator
-   **Library Reference** – Per-library word lists and examples
-   **Tutorial Guide** – How to use the card-based learning system
-   **CLI Reference** – Commands, flags, and keyring management