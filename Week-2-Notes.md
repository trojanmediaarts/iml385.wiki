## Lecture - HTML and Tim Berners Lee article

* Imagine having to explain the internet…to scientists!!
* From the introduction ( not the best technology…what does this mean to you?)
	* From paragraph 1, as the project changed the documentation required minimal change.

### Important Notes:
1. Type of server does not affect data
2. Can link to anything, inlcuding objects, queries and directories
3.  Can expand to multimedia content
4. Lots of different client programs, but the data is transmitted in mark-up form.  Eliminate proprietary data formats and clients can do what they need to do in order to display the content in the best way possible. It is the Republican model of computing.

* Interesting side note, figure 54-1 is the operating system that revolutionized Apple Computers.

### Protocol Defined

HTTP - Hyper Text Transfer Protocol 
	* Play act an HTTP Session ??
	* Is a request / response protocol
	* Stateless
		* Only depends on the resource that you are requesting. The same object is returned when you call the URI (mostly).
	* Operations (Get, Put, Post, Delete)
	* MIME for specifying non text and non standard formats is possible. 
	** Look at an HTTP request?? (Using chrome)
	* Ignoring what you don’t understand !! Very important for making the net robust (doesn’t crash) and scalable ( can add and grow without reworking the underlying protocol…the protocol that worked in the ’92 still works!!)
	P 796 “ …it allows a certain limited confidence that, if an architecture can encompass older systems and allow transition to current systems, it will, by induction, be able to provide a transition to newer and better ideas as they rare invented.”

HTML - Hyper Text Markup Language
	* Common language for the interchange of text
URI - NOT URL 
	* (Find article that explains difference between URL and URI)


## Lecture - HTML

### Document and Structure

If you think about any document you can consider 2 aspects of how it is organized. Its conceptual structure and its formal structure. By conceptual structure I mean how the ideas, the argument, thesis, and supporting evidence are organized. This structure may or may not be visible in the document. For instance reading an academic article you might see labelled sections and subsections like, ‘Abstract’, ‘Introduction’, and ‘Methods’. These labels are examples of formal structure. Think of it as making the organization of the document explicitly clear. In the case of documents where this structure is not explicit, think of a New York Times news article,  the structure is hidden in the words of the article. Through reading the article you can gather what the journalists position is, the supporting evidence that she has gathered and the conclusions that they are deriving.

Why does this matter for our purposes. There are 2 things that are necessary to share anything via computer. 1) The people involved in the sharing have to agree on what and how the things are going to be shared and 2) The computer has to be able to do something with the data that is being shared.  This is where HTTP and HTML come into play for sharing over the web. HTTP gets computers on the same “page”. HTML gets people and their software programs (web clients) speaking the same language. We won’t get into the specifics of HTTP in this class. HTML specifies a set of tags that can be used to annotate (markup) sections of a document. Using these tags, web clients can treat different parts of a document differently. The tags can help identify different conceptual and formal parts of a document. Once these parts are identified then the computer (through the users programming) can customize how these parts are displayed or treated. For instance important sections of text can be bolded, displayed in red, and blink! (Too bad the blink tag is no longer supported :-( 

There are over ### HTML tags in the standard. You can make do with less than a dozen of these. There are some newer HTML tags called semantic tags that we will be looking at as well. But there are only a handful of them and there use is more a design choice than a technical requirement.

The 10 HTML Tags you need to know.
<h1> … <h6>
<a>
<img>
<div>
<span>
<ul><ol>
<li>
<p>

…

### Documents as Trees

Understanding the term structure of HTML is very important for all things in web development, javascript, jQuery and CSS. Fortunately it is very straightforward. And you are used to using it all the time. This is the same structure that you use to navigate folders on your hard drive we will just be using terms that may not seem familiar.

HTML essentially maps all documents into a tree structure. Think of this as HTML treating your document like an outline that can be navigated like a File structure.

[Show them Scrivener - Outline View]

This relationship is described like a family. Parent, Child and sibling tags.

First let’s look at an HTML tag structure. You have an opening tag and a closing tag. The opening and closing tags have the same string name but the closing tag prepends a ‘/‘ in front of the string: For example

``` html
<html>
</html>
```
The body opening and closing tag

A child tag is contained within a parent tag. For instance the following ``body`` tag is the child of the parent ``html`` tag:

``` html
<html>
<body>
</body>
</html>
```

And in the following example the ‘div’ and the ‘h1’ tags are siblings because they share the same parent, ‘body’.

``` html
<html>
<body>
<h1></h1>
<div></div>
</body>
</html>
```
 
Converting a document to HTML or creating an HTML document from scratch simply amounts to organizing the information and concepts into a hierarchy that can be marked with HTML. Hard stop.  There is no right way to do this, but there are conventions that people use which make it easier to interpret the content, style the content and reuse / improve the design of the content and presentation.

A parent tag contains other tags.

Well, there are many ways to interpret the structure of a document. In order for 

## Workshop

* You have now been introduced to how HTML works. The idea of tags, attributes and marking text to indicate the structure of the document.  

You have the rules of HTML. Pretty simple. Now we have to learn and apply the vocabulary of HTML. That means we need to learn HTML tags. The good news is you only need to be very comfortable with about ## tags:

1. Move things over to Storm
2. Organizing files on Storm
	- Provide a default directory structure
	- Introduce the concept of index pages
	- Introduce the concept of paths
		- Root
		- Absolute
		- Relative
3. As an example copy the Good, Bad and Ugly Template to Storm.
	- Use the proper directory structure.
	
— Choose a signature color and modify the course home page…Add a div to the homepage with the proper class….and a url to your STORM Account. (Next week )