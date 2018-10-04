# Challenges to Face
This project will not come without its challenges. This page will contain possible constraints that may be encountered during development. If there are potential solutions to these problems, they will be listed below.

### How do we access pages?
We can use JavaScript to access pages (via HTTP protocol commands) with functions like fetch(). 

### How do we get definitions from a page?
We could perhaps parse through the current page's HTML (via JavaScript HTML DOM, JQuery, etc.) and find the information we need.

### What happens when a definition can't be found AND there's a status 200 OK?
We could look for a certain element within the HTML code that tells our extension that no definition exists.

