There are three key aspects of web programming that are important to keep in mind:

### Web applications typically include many distinct parts that are written in distinct languages:

* Part of the application's logic runs on the server and can be written in any programming language.  Python, PHP, Perl, JavaScript, Java, C++, and C# are all common choices.  In the interests of minimizing the number of programming languages and tools we use in this class, we will use JavaScript on the server.  This does _not_ mean that JavaScript is otherwise the best choice, or even a good choice.

* Part of the application's logic runs in the user's web browser (a.k.a. "the client") and must be written in JavaScript.

* The server-side and client-side portions of the program communicate over the network using a protocol called HTTP.  Most of the work to send and receive communications via HTTP is handled by libraries on the server and client; as the programmer, you rarely need to worry about the details.  But some basic knowledge of the structure of HTTP is necessary.

* The _structure_ of each web page that is part of the application interface is defined using HTML.  Structure includes the page's text and links to images, and how the text is grouped into paragraphs, headings, lists, tables, and other categories that should be formatted in a particular way.  It also references files containing the javascript for the pages logic, and the CSS for its formatting.  Modern HTML shouldn't normally specify details such as fonts, color, or the position of different elements on a page.  However HTML once handled these formatting responsibilities, it is still able to, and many pages still specify most formatting in HTML.

* CSS, or Cascading Style Sheets, specify formatting details including fonts, colors, and positions of elements on the page.  It can also define new tags that extend HTML and induce quite extreme changes to a web pages appearance.  For instance, CSS is often use to redefine the appearance of certain bulleted lists to look (and act) like pull-down menus.  Web site "themes" are also typically implemented by swapping in different CSS files without modifying any of the HTML.

### JavaScript

JavaScript is generally regarded as a problematic programming language.  It isn't terribly difficult to learn, but it is quite different from Java, it can be very difficult to reason about a program's behavior, and it is surprisingly difficult for a computer to execute efficiently.  It's main advantage is that all major web browsers can execute JavaScript code, and it is the only programming language they can all execute.  Multiple units will be dedicated to different aspects of JavaScript programming, so stay tuned.

JavaScript is also known as ECMAScript.  Technically, JavaScript is the name of the proprietary programming language introduce in the Netscape web browser; ECMAScript is the version standardized by ECMA, which was originally an acronym for the European Computer Manufacturer's Association.  "JavaScript" is almost universally used colloquially; but the "ECMAScript" or "ES" often crops up when referring to specific versions of the language standard.  ECMAScript 2015, also called ES6, introduced major changes to reflect the way JavaScript is now used, and is the basis for "modern" JavaScript.  Updates have been released in June each year since then, so the latest version of language is officially called ECMAScript 2018/ES9.

### HTTP

HTTP, or Hypertext Transfer Protocol, is the set of commands that your computer/web browser (the client) uses to communicate with the web server.  For the most part, you don't need to deal directly with HTTP, except at a very high level, so you only need to get a little flavor of it.  To that end, read [CS50's notes on HTTP](https://docs.cs50.net/2017/fall/notes/6/lecture6.html), and watch the first 53 minutes of [CS50's lecture video on HTTP](https://www.youtube.com/watch?v=PUPDGbnpSjw).  Feel free to watch at high speed, and **focus especially on using the network tab Chrome's developer tools to see the HTTP requests**.  And remember, you're trying to get a feel for what is going on behind the scenes, not more.

Concretely, you will end up caring about only a few aspects of HTTP, not all of which are covered in the CS50 lecture.  You'll be able to learn them as you need them, but here is a quick overview:

* **GET** requests: The basic way to request a file (including a web page) from a web server is a GET request.  This type of request just includes a URL, possibly followed by URL-encoded parameters, `https://cs112.cs.yale.edu/18sp/admin/dashboard.html?user=bb746` (no, this URL doesn't actually work).  The `?user=bb746` at the end of URL provides extra information to the web server, specifically that we are requesting the dashboard for user bb746.  It's equivalent to passing arguments to a function, and is a simple way to send small pieces of information to the server.  Every web server development framework includes an API to easily access the get parameters, so you don't have to worry about the icky bits.

* **POST** requests: When you need to provide lots of information to the server, such as submitting the contents of a form or uploading a file, a POST request allows you to provide the data in the _body_ of the uploaded request.  Post requests are also useful when you don't want the extra parameters to show up as part of the URL. 
 They look a lot like the response to a get request, with a set of headers followed by the web page you asked the server to provide, except the client sends it to the server.  As with GET parameters, you will have APIs to access the POST data conveniently on the server side.  Note also that it is perfectly possibly to have GET-style, URL-encoded parameters on a POST request, in addition to the uploaded data.

* **Custom Headers**: The HTTP protocol defines a series of standard headers, but you can also add arbitrary headers of your own.  APIs on the client/web-browser side help you to specify those headers, and server APIs help you access them.  A very common uses of custom headers is supplying authentication information to prove your identity, but they come up in some other situations as well.

### HTML and the DOM

HTML, or Hypertext Markup Language, is the format for specifying the content of web pages.  If you aren't already familiar with it, [read the HTML section of the CS50 notes](https://docs.cs50.net/2017/fall/notes/6/lecture6.html) and continue with the [CS50 lecture video](https://www.youtube.com/watch?v=PUPDGbnpSjw) to 1:22:30.  The CS50 IDE referred to in the notes and video is based on the Cloud 9 IDE (www.c9.io) that we will help you set up in class and recommend you use.  w3schools.com also has a [good HTML tutorial](https://www.w3schools.com/html/default.asp).

As HTML has evolved, its intended scope has yo-yo'd, leading to a somewhat messy result.  It was created to [simplify access to information with CERN](https://webfoundation.org/about/vision/history-of-the-web/) via a text-based browser.  It had no support for graphics, and included tags such as <EM> (for emphasize) and <STRONG> that indicated semantic intent rather than appearance.  Early, text-based web browsers typically rendered EM as underlined and STRONG as bold-face.  Graphical web browser, on the other hand, usually render EM tags as italic.

In short order, a team led by Marc Andreessen at NCSA developed the graphical [NCSA Mosaic](http://www.ncsa.illinois.edu/enabling/mosaic) web browser, considered the granddaddy of all modern web browsers.  New tags started showing up for images and to describe the presentation (rather than purpose) of text, such as the <B> and <I> tags for bold and underline.

Andreessen subsequently founded Netscape Communications and released the Netscape web browser.  Fearing that web browsers and the internet might threaten its Windows monopoly, Microsoft licensed Mosaic and used it as the basis for Internet Explorer.  The result was a fierce competition between Netscape and Microsoft for web browser dominance, with each browser introducing new tags and other features to one-up each other and encourage web sites to target on browser or the other.  Some of these include tables, frames (mostly replaced by &lt;DIV&gt; tags now), iframes (&lt;DIV&gt; tags have largely supplanted IE's original iframe tag, but iframes are now used for other purposes), the much-reviled &lt;BLINK&gt; tag, javascript, vbscript (Microsoft's effort to subvert javascript), CSS, and the document object model (DOM).

Modern HTML and javascript are fortunately more rational and consistent across browsers, but still retain the jumble of old tags.  There's nothing wrong with using most of them, but think of the tags as providing the structure of the document.  The actual appearance is now usually specified in CSS (see below).  In other words, you now get to specify whether the &lt;I&gt; tag should indicate italics, underlining, or something else entirely in an accompanying CSS file.

Even better, you can invent a new tag and define its behavior using CSS and/or javascript.  When a browser sees a tag it doesn't recognize, like

`<NEWTAG>Digital Humanities Rock</NEWTAG>`

it will behave by default as if the tag does not exist.  But you are free to specify the formatting for &lt;NEWTAG&gt; using CSS, and you can fiddle with it from javascript.

The core bits of HTML to focus on now are therefore less the tags themselves, than certain attributes you can supply to them.  Specifically, any tag can include an id attribute and a class attribute.  For example:

`<NEWTAG id="benedict" class="yale harvard">Digital Humanities Rock</NEWTAG>`

The id attribute should be unique, and lets you easily format or manipulate a specific tag.  The class does not have to be unique, and lets you specify or manipulate groups of tags.  You can list more than one class for a tag by separating them with spaces.  The example above applies two classes to the passage: "yale" and "harvard".

**DOM**: Associated with HTML is the Document Object Model, or DOM.  The DOM is just a way of accessing and manipulating parts of a document from within CSS and javascript.  It lets you easily access all tags of the same type--all &lt;IMG&gt; tags, for example--all tags of a specific class, or a specific tag based on its id.  The term DOM pops up frequently, but isn't worth worrying about in more detail than this.

### CSS

The final piece of the puzzle for a modern web page is Cascading Style Sheets.  Now review the rest of the [CS50 HTTP lecture notes](https://docs.cs50.net/2017/fall/notes/6/lecture6.html) and [watch the remainder of the lecture](https://www.youtube.com/watch?v=PUPDGbnpSjw) (1:22:30 to the end).  Once again, w3schools has [a good CSS tutorial](https://www.w3schools.com/css/default.asp), but it's not important to rush into learning CSS immediately.  The basic things to keep in the back of your mind for now are:

* `tag_name { ... }` specifies the style to apply to `<tag_name>`
* `.class_name { ... }` with a . before the class name specifies the style to apply to any tag with a `class="class_name"` attribute
* `#id_name { ... }` specifies the style to apply to the single tag with the `id="id_name"` attribute

CSS is applied in layers.  Every new tag layers its style on top of the styles applied by surrounding tags.  When the multiple conflicting styles apply, the style associated with the innermost tag normally wins.  For any particular tag, styles might come from surrounding tags, styles associated with the particular tag, styles associated with one or more of the tags classes, and styles associated with the tag's id.  Frequently, the many applicable styles directly conflict with each other.  For example:

`<span class="yale "harvard">some text</span>`

looks perfectly innocuous.  But suppose the "yale" style specifies blue text and the "harvard" style specifies crimson text.  Will "some text" show up as blue or crimson?  There are well-defined rules for these situations, but they're pretty inscrutable.

The best way to sort out which styles apply and design new styles is to once again turn to the browser's developer tools.  Along with the Network pane, Chrome has an "Elements" pane that shows the page's HTML and CSS.  Firefox and Safari have similar facilities.  Click on a tag in the HTML source, and the styles sub-pane will show you all the CSS that applies.  Better yet, any styling that has been replaced by one of the other style rules is crossed out.  Hover over a style rule, and a checkbox will appear to let you turn it on and off.  You can even edit the style rules or add new ones to immediately see their effect.  (Your changes will not be saved when you reload the page, so don't forget to copy any changes you want to keep into the appropriate CSS file.)

Here's a screenshot of part of the Elements view for this page:

![Chrome's Elements developer tool](https://github.com/benedictbrown/web_development_tutorial/blob/wiki-images/elements.png)