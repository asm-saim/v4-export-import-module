#
const name="Wasi";
const profession="student;

const info={name:name,profession:profession}

#shorthand:
const info={name, profession}

# ES6 modules:
ES6 Modules (also called ECMAScript Modules or ESM) let you split your code into multiple files and share code between them.

Think of it like this:One file writes the code (export), another file uses it (import).


# Name Export:
Ex:
import { sum } from "./math";

Meaning:
Import the export named sum from math.js.No object is being destructured.


#Types of exports:
1.Named Export - Can export multiple things.
2. Default Export - Only one per file.


# Name Export:
uses {}, do not mean that it;s destructuring.  
file is multiple.
name must have matched.
rename during export, rename after export both possible.


# default export:
React components usually use default export.
default export do not use {} curly braces,  
Because there is only one default export, so JavaScript already knows which one you want.

## Why do they use the same {}?
Because the JavaScript language designers wanted a similar-looking syntax for selecting 
specific named items.

Rules to remember
✅ Use named exports when a file exports multiple functions, constants, or helpers.
✅ Use default export when a file has one main thing (commonly a React component).
✅ A file can have many named exports.
✅ A file can have only one default export.
✅ Named imports use {}.
✅ Default imports do not use {}.

React components → Usually export default.
Helper functions, constants, utilities → Usually named exports (export { ... }).