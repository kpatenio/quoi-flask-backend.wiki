
# Idea TODO - French Friend, looks for more. Django? Figma, Jest

# Challenges to Face
This project will not come without its challenges. This page will contain possible constraints that may be encountered during development. If there are potential solutions to these problems, they will be listed below.

### How do we access pages?
We can use JavaScript to access pages (via HTTP protocol commands) with functions like fetch(). 

**UPDATE:** we cannot do this due to **CORS**, which is also known as **Cross-Origin Resource Sharing**. In short, we cannot simply parse through a website's html with a simple HTTP request. This alone would cause a lot of security issues if we could! There are several workarounds - such as using a proxy, but they too have their own security-related issues. The best way to overcome this is to use an **API** that allows us access to certain functionality of a website, for example.

For more information on CORS, read [Mozilla's documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) on it. 

### What are some APIs that we could use?
This is a bit of a challenge. I am ideally looking for APIs that are free. Some are not easy to gain access to (cannot easily get an API key) even though they are free. I am still in the search for more *French* dictionary APIs (English dictionary APIs are a lot easier to find). I am currently looking at:
- glosbe: cannot get API key for some reason
- Google Cloud Translation API: not free - only a free trial available
- Collins (Benedict) API: no response from Collins yet if I can have an API key
- Yandex API
- Pons
- FreeDict

### How do we get definitions from a page?
We could perhaps parse through the current page's HTML (via JavaScript HTML DOM, JQuery, etc.) and find the information we need.

**UPDATE:** see above questions.

### What happens when a definition can't be found AND there's a status 200 OK?
We could look for a certain element within the HTML code that tells our extension that no definition exists.

**UPDATE:** see above questions. Depends on how API deals with something undefined.

### How can we use design patterns like MVC in this project?
- view controllers for page appearance or modals or dialogs
- models for users, page, etc.
- views for html for a page, etc.

### What algorithms and data structures may we use?

### How can we test our code?
We can use several libraries for JavaScript to test our code.
Some ideas for tests:
- sinon (spies, stubs, mocks, mock servers)
- mocha (testing framework with suites - **test runner** that has multiple interfaces like tdd, bdd, and expects) + sinon + chai
- jasmine (very light weight and mininalistic with simpler spies and assertions; similar suites syntax to mocha)
- chai (bdd/tdd **assertion** library with choice of should, expect, or assert)
- intern (javascript testing framework that also uses tdd/bdd styles like mocha. Might be better than jest? can do in-browser - for multiple browsers in fact - testing. also does code coverage and integration with stuff like jenkins. also has functional tests)
- enzyme? (testing utility for components + designed for react - simulate DOM and react DOM; good for shallow renders)
- jest? (compatible with enzyme + designed for react; possibly compatible with chai, mocha, sinon, enzyme combination)

Might consider using integration tests one day as well!

Very good links:
- [mocha vs jasmine](https://www.codementor.io/codementorteam/javascript-testing-framework-comparison-jasmine-vs-mocha-8s9k27za3)
- [jest vs enzyme](https://stackoverflow.com/questions/42616576/what-is-the-difference-between-jest-and-enzyme)
- [medium article about the different frameworks](https://medium.com/@leannezhang/clarifying-different-testing-tools-chai-mocha-enzyme-jest-d7a561f01857)
- [jest documentation](https://jestjs.io/docs/en/using-matchers)
- [intern vs some other testing tools like jest](https://theintern.io/)
- [jest vs mocha](https://blog.usejournal.com/jest-vs-mocha-whats-the-difference-235df75ffdf3)
- [more information about intern](https://www.sitepen.com/blog/getting-started-with-intern-4/)
- [unit vs integration vs functional vs acceptance tests explained by SO](https://stackoverflow.com/questions/4904096/whats-the-difference-between-unit-functional-acceptance-and-integration-test)
- [the best explanation of unit vs integration vs functional tests](https://www.softwaretestinghelp.com/the-difference-between-unit-integration-and-functional-testing/)
- [medium article about what library/framework to use for which kind of test](https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2018-f68950900bc3)

I've given it some thought, and I'm thinking that maybe I should keep things more lightweight. No need for intern - a simple combination of mocha, chai, and sinon is a pretty good start. I will need to do more research on stuff like enzyme and Jest. Jest may possibly be a decent option too. 

### Possibly useful links for the future?
- [defining object prototypes - es5 vs es6](https://scotch.io/tutorials/demystifying-es6-classes-and-prototypal-inheritance)

### Could we possibly use another UI framework other than React?
Perhaps. One advantage of using React is that I can gain more experience with it. But I am also open to using other frameworks like Vue or libraries such as jQuery (a bit old school, but gets the job done) and vue.js. Maybe we could also use Typescript or flow as well. Maybe Django?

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