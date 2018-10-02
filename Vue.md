## What is Vue?

Vue ([vuejs.org](vuejs.org)) is essentially a framework for breaking the client side of large, web apps into components and cleanly separating the presentation (HTML/CSS) from the logic (Javascript).  It is comparable to React and Angular.  Generally speaking, the history of web application frameworks looks something like this:

1. The web server dynamically generates a web page that the browser renders as a static web page.  Any user input is sent to the server for processing.  Because any change involves a request to the server, which takes a while, pages aren't very dynamic.  On the server side, various template frameworks exist for creating pages including SSI (server-side includes; the oldest and grossest option), CFML (Cold-Fusion Markup Language; a commercial product that was widely used for many years), JSP (Java Server Pages; based on Java, pushed by Sun, Netscape, and IBM), ASP (Active Server Pages, based on Visual Basic; pushed by Microsoft), PHP (open-source language derived from perl; extremely dominant for many years and still widely used), Jinja (the most common templating system for python-based server programming), and EJS (a common templating system for JavaScript-based servers).
2. Client-side interactivity implemented with raw JavaScript code.  Zillions of `onClick` attributes in your HTML and zillions of calls to `document.getElementyByX()` calls in your JavaScript to link everything together.  Also lots of strings in your JavaScript code containing HTML to inject into the page.  Not pretty at all.
3. JQuery.  JQuery is a JavaScript library that makes it easy to access and manipulate web page elements.  It is well documented, and its plug-in structure makes it easy to develop libraries of HTML components/widgets with rich, dynamic behavior that work together nicely.  Using JQuery, developing a web application starts to look like most other GUI application development: lay out pre-defined widgets on a page, and connect them together with your own logic.  For many years, nearly all web development frameworks were build on top of JQuery, or at least designed to be compatible with it.  It is still extremely widely used, but the latest generation of frameworks have jettisoned it for performance reasons.
4. Angular, React, Vue.  Components/widgets (such as text boxes, date pickers, etc.) are directly bound to underlying JavaScript variables.  So are component attributes, classes, and style elements.  Updating the variable automatically causes the web page to update and vice versa.  For example, editing the contents of a text box will automatically update the corresponding JavaScript variable--you don't have to do any special to make that happen--and updating the the JavaScript variable also automatically updates the contents of the text box.  Or, toggling a JavaScript variable tied to the text box's `display` style will cause the text box to appear and disappear automatically.  To create a new type of component, such as a datapicker, you create a new tag, such as &lt;date-picker&gt; that can be used like any other HTML tag.
    * Angular, backed by Google, was the first major framework to work this way.  Starting with Angular2, it migrated from JavaScript to TypeScript and became much more complex.  It's effectively impossible to use Angular2 outside a Node enviornment.
    * React is Facebook's new, faster equivalent, and is currently extremely popular.  It mixes the HTML and JavaScript together, is somewhat verbose, and has a fairly steep learning curve.  It's effectively impossible to use React outside a Node environment.
    * Vue doesn't have a huge corporate backer like Angular and React, but is very well liked and also extremely popular.  It has less syntactic overhead than React, and looks a lot like Angular 1.  Applications typically have an HTML file that contains everything related to the structure and a javascript file that contains everything related to the logic.  You can also create "single-file components" that put everything in one file, but the HTML, CSS, and JavaScript are still separate blocks within the file.  It's easy to use Vue outside a Node environment if your application is simple; once you need to create lots of components that should be in separate files, you need to use the vue-cli environment.

## How do I use Vue?

Start by working through the Essentials section of the (Vue.js Guide)[https://vuejs.org/v2/guide/].  You'll see that, at a basic level, Vue lets you create an HTML file with snippets of embedded JavaScript inside `{{` and `}}` double curly braces.  You get to access everything in the `data` map of the main Vue object in your JavaScript code.  Whenever you update any of those variables, your web page updates too.

You can also add the `v-for` attribute to an HTML element to make a copy of the element for every entry of an array.  You'll use this to create table rows or list items linked to an array.  When you update the array, the table or list updates automatically.  You can do lots of other cool things too, but this gives you the flavor.

*Components:* The "Components In-Depth" section of the guide explains the other major aspect of Vue.  You can create reusable components, such as a date picker, and create a custom tag to use in your HTML.  Now whenever you need a date picker, you can just include a `<date-picker/>` declaration with the appropriate attributes in your HTML.

There are numerous components available online--typically you'll install them in a Node environment via npm.  Check out (Bootstrap-Vue)[https://bootstrap-vue.js.org/], (awesome-vue)[https://github.com/vuejs/awesome-vue], (https://curated.vuejs.org/)[https://curated.vuejs.org/] for example.  Bootstrap-Vue in particular will probably give you most of what you need (except date pickers).  Boostrap is a very widely used web UI library backed by Twitter; bootstrap-vue integrates it with the vue framework.

## Node Integration

The Vue guide doesn't use Node, but in practice you'll need to for any reasonable size project.  You'll download third-party components through Node, you'll compile multi-file projects into a web-friendly format through Node, and you'll also need it to create single-file components.

Start by installing vue-cli globally.  Assuming you already have Node and npm installed on mac or linux, run:

`sudo npm install -g @vue/cli`

You will be prompted to enter your password.  On Windows, don't include the `sudo` part of the command, but you may need to run the Command Prompt as administrator.

Next, start the (vue-cli tutorial)[https://cli.vuejs.org/guide/prototyping.html] at the "Instant Prototyping" section.  (The overview is a bunch of gibberish, and the installation section is just the above install command.)  You'll see that you have access to a `vue` command for creating vue projects, running them, and so on.  The coolest feature is `vue ui` that opens up a GUI in your web browser for creating, starting, stopping, and configuring vue applications.  Under the hood, this creates a Node environment and installs and configures the necessary modules to create a vue application.  When you run the application through the GUI or via the `npm run serve` command, it should automatically rebuild your project and reload the server when you modify your code.

## Creating Your Own Components

Once you have vue-cli set up, check out the "Single File Component" section of the Vue.js Guide (not the vue-cli guide).  This shows you how to group the HTML, CSS, and JavaScript for a Vue component into a single .vue file.  When you create a vue application using vue-cli, you'll get a basic Hello, World application with just such a component (called "App.vue").

## Debugging

Vue maintains a chrome plugin called Vue.js devtools to help you debug your application.  You can find it through the Chrome plugin finder, and there is also a link to install it within the vue-cli GUI.

If you use Cloud9 for development, it's integrated JavaScript debugger also support Vue, and should work well.