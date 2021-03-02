## Annotations JavaScript Fundamentals

**Loading the script**

- At the bottom of the HTML
- Or: at the top, in the head with:

  - `<script defer src="js/main.js"></script>`

    - Makes the script wait to be carried out until after all HTML has been loaded

  - `<script type = 'module' src="js/main.js"></script>`
    - With type module the script automatically defers
    - Main script **needs** to have type module to work

<br/>

**Modules**

- Modules are scoped
- Modules only work on a web server or local host
- Modules are deferred by default
- Main script **needs** to have type module to work

<br/>

**Scope**

- **_Local scope_**

  - _Block scope_

    - `{ const heading = document.querySelector('h1') }`
    - A `const` within curly brackets can only be used within those brackets

  - _Function scope_ or _Lexical scope_
    - `function getHeading { var heading = (..); }`
    - A variable within this function can only be used within this function

- **_Global scope_** - `const` - A `const` outside of any functions can be used within the entire document

<br/>

**Hoisting**

- Hoisting code up 'above' the functions

<br/>

**Function declarations**

- `function one() { (..) }`

**Function expression**

- `const func = function (one) { (..) }`

<br/>

**General**

- `[array literal]`
- `{object literal}`

- Browser -> sources

  - Shows which things 'live' inside a scope

- Call stack -> waitinglist 
