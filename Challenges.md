# Challenges to Face
This project will not come without its challenges. This page will contain possible constraints that may be encountered during development. If there are potential solutions to these problems, they will be listed below.

### How do we access pages?
We can use JavaScript to access pages (via HTTP protocol commands) with functions like fetch(). 

### How do we get definitions from a page?
We could perhaps parse through the current page's HTML (via JavaScript HTML DOM, JQuery, etc.) and find the information we need.

### What happens when a definition can't be found AND there's a status 200 OK?
We could look for a certain element within the HTML code that tells our extension that no definition exists.

### How can we use design patterns like MVC in this project?

### What algorithms and data structures may we use?

### How can we test our code?
We can use several libraries for JavaScript to test our code. (WIP)

### What if the user decides to highlight a sentence or even an entire website?
This is a bit tricky. Some French words or expressions contain more than one word. For now, all I can think off is to rely on search results from the websites themselves. (So that we do not have to do the work).

### What additional features could we add to this extension?
Typically, features would be discussed between developers and the clients. However, since this a self-developed project, I currently act as both client and developer. I may decide to add, remove, or alter features over time. 

Some ideas in mind:
- instructions page
- thesaurus (as an option)
- pronunciation (as an option)
- favourites

### What about other languages? And English-French?
Currently, I only have a French-English version in mind. However, if I have the time, I may consider supporting additional languages.