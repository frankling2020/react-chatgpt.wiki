 ## React Features
 * Javascript: 
   - JavaScript (JS) is a lightweight interpreted (or [just-in-time](https://en.wikipedia.org/wiki/Just-in-time_compilation) compiled) programming language with [first-class functions](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function). While it is most well-known as the scripting language for Web pages, [many non-browser environments](https://en.wikipedia.org/wiki/JavaScript#Other_usage) also use it, such as [Node.js](https://developer.mozilla.org/en-US/docs/Glossary/Node.js), [Apache CouchDB](https://couchdb.apache.org/) and [Adobe Acrobat](https://opensource.adobe.com/dc-acrobat-sdk-docs/acrobatsdk/). JavaScript is a [prototype-based](https://developer.mozilla.org/en-US/docs/Glossary/Prototype-based_programming), multi-paradigm, [single-threaded](https://developer.mozilla.org/en-US/docs/Glossary/Thread), [dynamic](https://developer.mozilla.org/en-US/docs/Glossary/Dynamic_typing) language, supporting object-oriented, imperative, and declarative (e.g. functional programming) styles. 
 * DOM and BOM
 * Prototype
 * Inheritance
 * Event and handler  
 * Closure
   - A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.
   - ```javascript
     function MyObject(name, message) {
       this.name = name.toString();
       this.message = message.toString();
     }
     MyObject.prototype.getName = function () {
       return this.name;
     };
     MyObject.prototype.getMessage = function () {
       return this.message;
     };
     ```
   - Situations where you might want to do this are particularly common on the web. Much of the code written in front-end JavaScript is      event-based. You define some behavior, and then attach it to an event that is triggered by the user (such as a click or a keypress).      The code is attached as a callback (a single function that is executed in response to the event).
 * Promise (resolve and reject), Async, and Await
 * Garbage Collection
   - Reference
   - Mark-and-sweep algorithm


[Reference to MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)