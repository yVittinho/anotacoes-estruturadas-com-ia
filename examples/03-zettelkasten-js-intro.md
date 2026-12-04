# An Introduction to JavaScript

> **Method:** Zettelkasten | **Source:** [The Modern JavaScript Tutorial — An Introduction to JavaScript](https://javascript.info/intro) | **Diagram:** Included

## Core Thesis
JavaScript is an ECMAScript-standardized scripting language originally built to make web pages interactive without prior compilation, which now runs across browsers, servers, and other engine-equipped devices while balancing browser interface capabilities against strict user-safety boundaries.

## Key Arguments & Mechanics

### Origin, Independence, and Unique Position
* **Naming and Evolution:** Originally named LiveScript, it was renamed to position itself as a "younger brother" to Java during Java's popularity, though it evolved into a completely independent language governed by the ECMAScript specification with no relation to Java.
* **Plain-Text Execution:** Scripts are written directly inside a web page's HTML as plain text and execute automatically as the page loads without special preparation or compilation.
* **Three Unique Browser Characteristics:** JavaScript is the most widespread tool for creating browser interfaces because it is the only browser technology that combines full integration with HTML and CSS, simple execution for simple tasks, and default support across all major browsers.

### JavaScript Engines and Runtime Optimization
JavaScript runs on any device containing a JavaScript engine (referred to in browsers as an embedded engine or "JavaScript virtual machine"). Known engine codenames include V8 (Chrome, Opera, Edge), SpiderMonkey (Firefox), Chakra (IE), and JavaScriptCore, Nitro, and SquirrelFish (Safari).

```mermaid
flowchart LR
    A["Plain-Text Script"] -->|"Parse"| B["JavaScript Engine"]
    B -->|"Compile"| C["Machine Code"]
    C -->|"Execute"| D["Running Script"]
    D -->|"Watch and analyze data flow"| E["Runtime Optimization"]
    E -->|"Further optimize"| C
```

Engines apply optimizations at every step, watching the compiled script during execution and analyzing the flowing data to further optimize machine code.

### Environment Capabilities vs. In-Browser Security Boundaries
Modern JavaScript is a safe language without low-level access to memory or the CPU, and its permissions depend on the host environment:
* **In-Browser Capabilities:** Manipulates HTML content and styles; reacts to mouse clicks, pointer movements, and key presses; sends network requests and downloads or uploads files via AJAX and COMET; gets and sets cookies, displays messages, and asks visitor questions; stores client-side data in local storage.
* **Non-Browser Capabilities:** Server environments such as Node.js support functions to read and write arbitrary files and perform network requests without browser restrictions.
* **In-Browser Security Restrictions:**
  * **File System and Hardware Access:** Scripts cannot read or write arbitrary files on the hard disk, copy files, execute programs, or directly call OS functions. File interaction requires explicit user actions (dropping a file into a browser window or selecting it via an `<input>` tag), and camera or microphone access requires explicit user permission.
  * **Same Origin Policy:** Separate browser tabs or windows generally do not know about each other. Even when one window opens another via JavaScript, one page cannot access the other if they come from different sites (different domain, protocol, or port) unless both pages agree and include dedicated JavaScript code to handle the data exchange.
  * **Cross-Origin Network Requests:** Scripts communicate easily with the server that served the current page, whereas receiving data from other sites or domains is severely limited and requires explicit agreement from the remote server via HTTP headers.
  * **Extended Permissions:** Browser plugins and extensions can request extended permissions beyond standard webpage limits.

### Languages Transpiled to JavaScript
To support different project needs and syntax preferences, several languages transpile (convert) to JavaScript transparently via modern build tools before running in the browser, though knowing JavaScript remains necessary to understand the resulting behavior:
* **CoffeeScript:** Introduces syntactic sugar with shorter syntax for clearer, more precise code (often favored by Ruby developers).
* **TypeScript:** Adds strict data typing to simplify developing and supporting complex systems (developed by Microsoft).
* **Flow:** Adds data typing using a different approach than TypeScript (developed by Facebook).
* **Dart:** Standalone language with its own engine for non-browser environments (such as mobile apps) that can also transpile to JavaScript (developed by Google).
* **Brython:** Python-to-JavaScript transpiler that enables writing applications in pure Python without JavaScript.
* **Kotlin:** Modern, concise, and safe programming language capable of targeting the browser or Node.

## Conceptual Links
* **ECMAScript Specification**
* **JavaScript Engines (V8, SpiderMonkey, Chakra, JavaScriptCore, Nitro, SquirrelFish)**
* **Node.js (Server-Side Runtime)**
* **AJAX and COMET Technologies**
* **Client-Side Local Storage and Cookies**
* **Same Origin Policy and Cross-Origin HTTP Headers**
* **Transpiled Languages (CoffeeScript, TypeScript, Flow, Dart, Brython, Kotlin)**