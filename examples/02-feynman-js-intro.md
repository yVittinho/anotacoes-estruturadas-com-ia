# Introduction to JavaScript

> **Method:** Feynman | **Source:** [The Modern JavaScript Tutorial — An Introduction to JavaScript](https://javascript.info/intro) | **Diagram:** Included

## Core Concept in Plain Language

JavaScript is a programming language initially created to "make web pages alive." Its programs, called scripts, are written as plain text directly inside a web page's HTML and execute automatically as the page loads, requiring no special preparation or prior compilation. Although it was originally named "LiveScript" and renamed to position itself as a "younger brother" to Java, JavaScript evolved into a fully independent language governed by its own specification, ECMAScript, and has no relation to Java. Today, it runs not only inside web browsers, but also on servers and any device equipped with a JavaScript engine.

**Illustrative Analogy:** Think of a web page like a theater stage where HTML builds the set and CSS paints the scenery. JavaScript is the stage crew reading plain-text cue cards during the performance to move props, adjust lights, and respond to the audience in real time—operating within strict safety boundaries so they cannot leave the building or walk into another theater's room.

## Technical Breakdown

### JavaScript Engines and Execution Workflow

JavaScript executes on any device that has a JavaScript engine. Browsers contain an embedded engine sometimes referred to as a "JavaScript virtual machine." Common engine codenames include:

- **V8:** Used in Chrome, Opera, and Edge.
- **SpiderMonkey:** Used in Firefox.
- **Chakra:** Used in IE.
- **JavaScriptCore, Nitro, and SquirrelFish:** Used in Safari.

At a high level, a JavaScript engine runs code through a continuous cycle of parsing, compiling, executing, and optimizing:

```mermaid
flowchart LR
    A["Plain-Text Script"] -->|"Read and parse"| B["JavaScript Engine"]
    B -->|"Compile"| C["Machine Code"]
    C -->|"Execute"| D["Running Script"]
    D -->|"Watch and analyze data flow"| E["Runtime Optimization"]
    E -->|"Further optimize"| C
```

The engine applies optimizations at every stage of this process, monitoring the compiled script while it runs and analyzing the data flowing through it to further optimize the machine code.

### What Makes JavaScript Unique

JavaScript is the most widespread tool for creating browser interfaces because it is the only browser technology that combines three characteristics:

- Full integration with HTML and CSS.
- Simple tasks can be accomplished simply.
- Supported by all major browsers and enabled by default.

Beyond browser interfaces, JavaScript is also used to build servers, mobile applications, and other software.

### Languages Transpiled to JavaScript

Because JavaScript's syntax does not fit every project or developer preference, several languages have been created that transpile (convert) into JavaScript before running in the browser. Modern tooling performs this conversion quickly and transparently "under the hood." Even when using a transpiled language, understanding JavaScript remains necessary to fully comprehend how the resulting code behaves.

## Practical Application & Edge Cases

### Environment-Dependent Capabilities

Modern JavaScript is a "safe" programming language that does not provide low-level access to memory or the CPU, because browsers do not require it. Its exact capabilities depend on the execution environment:

- **In-Browser JavaScript:** Handles webpage manipulation (adding HTML, changing existing content, modifying styles), user interaction (reacting to mouse clicks, pointer movements, and key presses), network communication with remote servers including file downloads and uploads (AJAX and COMET technologies), managing cookies, displaying messages or questions to visitors, and storing data on the client side ("local storage").
- **Non-Browser Environments (e.g., Node.js):** Support functions that allow JavaScript to read and write arbitrary files and perform network requests without browser-imposed restrictions.

### In-Browser Security Restrictions and Edge Cases

To prevent malicious webpages from accessing private information or harming user data, in-browser JavaScript enforces strict safety boundaries:

- **File System and OS Access:** Scripts cannot read or write arbitrary files on the hard disk, copy files, execute programs, or directly call OS functions. File interaction is restricted to explicit user actions, such as dragging and dropping a file into the browser window or selecting it through an `<input>` tag. Accessing hardware like cameras or microphones requires explicit user permission.
- **Same Origin Policy (Tab and Window Isolation):** Separate browser tabs or windows generally do not know about each other. Even when one window opens another via JavaScript, code on one page cannot access the other if they come from different sites (a different domain, protocol, or port). Exchanging data across origins requires both pages to agree and contain dedicated JavaScript code to handle the exchange.
- **Cross-Origin Network Requests:** In-browser JavaScript can freely communicate with the server that served the current page, but receiving data from other sites or domains is severely limited and requires explicit agreement from the remote server via HTTP headers.
- **Extended Permissions:** Browser plugins and extensions can request extended permissions that go beyond standard webpage restrictions.

## Summary Table

The following languages are transpiled to JavaScript to address different development needs:

| Language | Primary Focus / Role | Developer / Origin |
| --- | --- | --- |
| **CoffeeScript** | "Syntactic sugar" offering shorter syntax for clearer, more precise code (often preferred by Ruby developers) | Not specified in source |
| **TypeScript** | Adds "strict data typing" to simplify the development and support of complex systems | Microsoft |
| **Flow** | Adds data typing using a different approach than TypeScript | Facebook |
| **Dart** | Standalone language with its own engine for non-browser environments (such as mobile apps) that can also transpile to JavaScript | Google |
| **Brython** | Python transpiler to JavaScript that enables writing applications in pure Python without JavaScript | Not specified in source |
| **Kotlin** | Modern, concise, and safe programming language capable of targeting the browser or Node | Not specified in source |