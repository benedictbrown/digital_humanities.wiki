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

### HTML

### CSS