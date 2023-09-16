---
tags:
 - web
 - freeCodeCamp
---
# JavaScript Notes
## Table of Contents
- [Timeline / Dailies](javascript.md#Timeline%20/%20Dailies)
- [Operators](javascript.md#Operators)
- [Escape Sequences](javascript.md#Escape%20Sequences)

## Experiments / Stretch Goals
1. Rewrite [record-collection.js](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=/opt/study/studious-garbanzo/freeCodeCamp/javascript/record-collection.js) to use switch/case
	1. Testing Environment?
2. 

## Timeline / Dailies

> [!note]- 20221219
> Start [Declare Javascript Variables](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/declare-javascript-variables)
> Break [](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/understanding-case-sensitivity-in-variables)
> [Java Variable Data Types](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/declare-javascript-variables)
> - undefined
> - null
> - boolean
> - string
> - symbol
> - bigint
> - number
> - object

> [!note]- 20221220
> Start [Compound Assignment With Augmented Addition](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/compound-assignment-with-augmented-addition)
> [Escape Sequences](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/escape-sequences-in-strings)
> ```
> Code     Output
>  \'      single quote
>  \"      double quote
>  \\      backslash
>  \n      newline
>  \t      tab
>  \r      carriage return
>  \b      word boundary
>  \f      form feed
> ```
> 
> Break [Use Conditional Logic with If Statements](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/use-conditional-logic-with-if-statements)
> Stop [# Comparisons with the Logical Or Operator](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/comparisons-with-the-logical-or-operator)

> [!note]- 20221229
> freeCodeCamp/javascript/ for projects and other bits
> [Comparisons with the Logical Or Operator](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/comparisons-with-the-logical-or-operator) Start
> > [!bug] FreeCodeCamp Bug
> > indentation and cariage returns can change the correctness of the solution
> 
> Break Time [Accessing Object Properties with Dot Notation](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/accessing-object-properties-with-dot-notation)

> [!note]- 20221230
> Start [Accessing Object Properties with Dot Notation](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/accessing-object-properties-with-dot-notation)
> Migrated notes to separate file [Javascript Notes (This File)](javascript.md)
> End for now [Nesting For Loops](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/nesting-for-loops)

> [!note]- 20221231
> Start [Nesting For Loops](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/nesting-for-loops)
> Break after I leaned and lost my work
> [Profile Lookup](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/profile-lookup)
> Really struggling with this problem going to spend sometime with a different approach
> [Eloquent JavaScript](https://eloquentjavascript.net/) - El_js
> Start [Values, Types, and Operators](https://eloquentjavascript.net/01_values.html)
> [Program Structure](https://eloquentjavascript.net/02_program_structure.html)

> [!note]- 20230101
> Start 
> ### [Program Structure](https://eloquentjavascript.net/02_program_structure.html) Exercises
> > [!bug]- Checking Code
> > Unable/unwilling to run code in my environment so using https://eloquentjavascript.net/code
> 
> ###### - [Looping a Triangle](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/loopingTriangle.js)
> ###### - [FizzBuzz](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/fizzBuzz.js)
> ###### - [chessboard](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/chessboard.js)
> 
> ### [Functions](https://eloquentjavascript.net/03_functions.html) Exercises
> ###### - [Minimum](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/min.js)
> ###### - [Recursion](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/recur.js)
> ###### - [Bean counting](obsidian://shell-commands/?vault=studious-garbanzo&execute=f30bjw5aes&_vscode_=freeCodeCamp/javascript/bncnt.js)
> 
> End? [Data Structures: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

> [!note]+ 
> Start 
> ### [Data Structures: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

### 20230903 
- Starting the JavaScript Algorithms and Data Structures class after a couple of months
- 
## Operators


| Operator | Description | Example |
|:---:|:---|:---|
| `=` | Assignment | `let x = 5;` |
| `+` | Addition | `let x = 5;  let y = 2;  let z = x + y;` |
| `*` | Multiplication | `let x = 5;  let y = 2; let z = x * y;` |
| `**` | Exponentiation | |
| `/` | Division | |
| `%` | Modulus (Division Remainder) | |
| `++` | Increment | |
| `--` | Decrement | |


| Assignment Operator | Example | Same As |
|:---:|---|---|
| `=` | `x = y` | `x = y` |
| `+=` | `x += y` | `x = x + y` |
| `-=` | `x -= y` | `x = x - y` |
| `*=` | `x *= y` | `x = x * y` |
| `/=` | `x /= y` | `x = x / y` |
| `%=` | `x %= y` | `x = x % y` |
| `**=` | `x **= y` | `x = x ** y` |

| Comparison Operators | Description |
|:---:|---|
| `==` | equal to |
| `===` | equal value and equal type |
| `!=` | not equal |
| `!==` | not equal value or not equal type |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal to |
| `<=` | less than or equal to |
| `?` | ternary operator |

#### Ternary Operators
[Conditional (ternary) operator (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
```javascript
function getFee(isMember) {
  return (isMember ? '$2.00' : '$10.00');
}

console.log(getFee(true));
// expected output: "$2.00"

console.log(getFee(false));
// expected output: "$10.00"

console.log(getFee(null));
// expected output: "$10.00"

```
##### Ternary Syntax
```javascript
condition ? exprIfTrue : exprIfFalse
```
###### expIfFalse is _Falsy_ not strict False
The following table provides a complete list of JavaScript falsy values:
Src: [mdm web docs Glossary: Falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)

| Value | Description |
|:---:|:---|
| `false` | The keyword [`false`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#future_reserved_keywords_in_older_standards). |
|`0`|The [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) zero (so, also `0.0`, etc., and `0x0`).|
|`-0`|The [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) negative zero (so, also `-0.0`, etc., and `-0x0`).|
|`0n`|The [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) zero (so, also `0x0n`). Note that there is no [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) negative zero — the negation of `0n` is `0n`.|
|`""`, `''`, ` `` `|Empty [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) value.|
|[null](https://developer.mozilla.org/en-US/docs/Glossary/Null)|[null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) — the absence of any value.|
|[undefined](https://developer.mozilla.org/en-US/docs/Glossary/undefined)|[undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined) — the primitive value.|
|[NaN](https://developer.mozilla.org/en-US/docs/Glossary/NaN)|[NaN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN) — not a number.|
|[`document.all`](https://developer.mozilla.org/en-US/docs/Web/API/Document/all)|Objects are falsy if and only if they have the [[[IsHTMLDDA]]](https://tc39.es/ecma262/#sec-IsHTMLDDA-internal-slot) internal slot. That slot only exists in [`document.all`](https://developer.mozilla.org/en-US/docs/Web/API/Document/all) and cannot be set using JavaScript.|


### Escape Sequences
Reference: [Escape Sequences](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/escape-sequences-in-strings)

 ```
Code     Output
 \'      single quote
 \"      double quote
 \\      backslash
 \n      newline
 \t      tab
 \r      carriage return
 \b      word boundary
 \f      form feed
 ```