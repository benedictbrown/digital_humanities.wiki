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

Andreessen subsequently founded Netscape Communications and released the Netscape web browser.  Fearing that web browsers and the internet might threaten its Windows monopoly, Microsoft licensed Mosaic and used it as the basis for Internet Explorer.  The result was a fierce competition between Netscape and Microsoft for web browser dominance, with each browser introducing new tags and other features to one-up each other and encourage web sites to target on browser or the other.  Some of these include tables (still useful), frames (mostly replaced by <DIV> tags now), iframes (<DIV> tags have largely supplanted IE's original iframe tag, but iframes are now used for other purposes), the much-reviled <BLINK> tag, javascript, VBScript (Microsoft's effort to subvert javascript), CSS, and the document object model (DOM).

Modern HTML therefore

### CSS