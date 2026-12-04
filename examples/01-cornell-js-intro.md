# An Introduction to JavaScript

> **Method:** Cornell | **Source:** [The Modern JavaScript Tutorial — An Introduction to JavaScript](https://javascript.info/intro) | **Diagram:** Included

## Key Questions & Cues
* What is JavaScript, how did it originate, and how does it relate to Java and ECMAScript?
* What are JavaScript engines, which engines power major browsers, and how do they execute scripts?
* What operations can in-browser JavaScript perform compared to non-browser environments like Node.js?
* Which security restrictions limit in-browser JavaScript?
* What three characteristics make JavaScript unique among browser technologies?
* Which languages transpile to JavaScript, and what problem does each address?

## Detailed Notes

### Core Definition, History, and Engines
* **Origin and Naming:** Initially created to make web pages alive, JavaScript programs are called scripts, written as plain text inside a web page's HTML and executed automatically as the page loads without special preparation or compilation. Originally named LiveScript, it was renamed to position it as a younger brother to Java, though it evolved into an independent language governed by the ECMAScript specification with no relation to Java.
* **Execution Environments:** JavaScript runs in browsers (via an embedded engine sometimes called a JavaScript virtual machine), on servers, and on any device equipped with a JavaScript engine.
* **Engine Codenames:**
  * **V8:** Chrome, Opera, and Edge.
  * **SpiderMonkey:** Firefox.
  * **Chakra:** IE.
  * **JavaScriptCore, Nitro, and SquirrelFish:** Safari.
* **Engine Execution Workflow:**

```mermaid
flowchart LR
    A["Plain-Text Script"] -->|"Parse"| B["JavaScript Engine"]
    B -->|"Compile"| C["Machine Code"]
    C -->|"Execute"| D["Running Script"]
    D -->|"Watch and analyze data flow"| E["Runtime Optimization"]
    E -->|"Further optimize"| C
```

### Unique Browser Characteristics
JavaScript is the most widespread tool for creating browser interfaces because it is the only browser technology that combines three characteristics:
* Full integration with HTML and CSS.
* Simple tasks can be accomplished simply.
* Supported by all major browsers and enabled by default.

### Environment Capabilities vs. In-Browser Security Boundaries
Modern JavaScript is a safe language without low-level access to memory or the CPU, and its exact capabilities depend on the host environment:
* **In-Browser Capabilities:** Manipulates HTML content and styles; reacts to mouse clicks, pointer movements, and key presses; sends network requests and downloads or uploads files via AJAX and COMET; gets and sets cookies, displays messages, and asks visitor questions; stores client-side data in local storage.
* **Non-Browser Capabilities:** Server environments such as Node.js support functions to read and write arbitrary files and perform network requests without browser restrictions.
* **In-Browser Security Restrictions:**
  * **File System and Hardware Access:** Scripts cannot read or write arbitrary files on the hard disk, copy files, execute programs, or directly call OS functions. File interaction requires explicit user actions (dropping a file into a browser window or selecting it via an `<input>` tag), and camera or microphone access requires explicit user permission.
  * **Same Origin Policy:** Separate browser tabs or windows generally do not know about each other. Even when one window opens another via JavaScript, one page cannot access the other if they come from different sites (different domain, protocol, or port) unless both pages agree and include dedicated JavaScript code to handle the data exchange.
  * **Cross-Origin Network Requests:** Scripts communicate easily with the server that served the current page, whereas receiving data from other sites or domains is severely limited and requires explicit agreement from the remote server via HTTP headers.
  * **Extended Permissions:** Browser plugins and extensions can request extended permissions beyond standard webpage limits.

### Languages Transpiled to JavaScript
To address different project requirements and syntax preferences, several languages transpile (convert) to JavaScript transparently via modern build tools before running in the browser, though understanding JavaScript remains necessary to comprehend how the resulting code behaves:

| Language | Primary Focus / Role | Developer / Origin |
| --- | --- | --- |
| **CoffeeScript** | Syntactic sugar offering shorter syntax for clearer, more precise code (often preferred by Ruby developers) | Not specified in source |
| **TypeScript** | Adds strict data typing to simplify developing and supporting complex systems | Microsoft |
| **Flow** | Adds data typing using a different approach than TypeScript | Facebook |
| **Dart** | Standalone language with its own engine for non-browser environments (such as mobile apps) that can also transpile to JavaScript | Google |
| **Brython** | Python-to-JavaScript transpiler that enables writing applications in pure Python without JavaScript | Not specified in source |
| **Kotlin** | Modern, concise, and safe programming language capable of targeting the browser or Node | Not specified in source |

## Executive Summary
JavaScript is an ECMAScript-standardized scripting language originally built to make web pages interactive through plain-text scripts executed automatically without prior compilation, which now operates across browsers, servers, and any device equipped with a JavaScript engine. Powered by engines such as V8 and SpiderMonkey that continuously parse, compile, execute, and optimize machine code at runtime, JavaScript stands out as the only browser technology combining full HTML/CSS integration, simplicity for simple tasks, and default support across major browsers. While in-browser JavaScript enables DOM manipulation, user interaction, network requests, cookies, and local storage, it enforces strict safety boundaries—blocking arbitrary file system and OS access, isolating cross-origin windows via the Same Origin Policy, and restricting cross-origin network responses—and serves as the compilation target for languages such as TypeScript, Flow, Dart, CoffeeScript, Brython, and Kotlin.