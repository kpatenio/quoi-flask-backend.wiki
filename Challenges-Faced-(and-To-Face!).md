## Cross-Origin Resource Sharing (CORS)
Back when QUOI was intended to be a Chrome extension, the plan was to make QUOI parse through an English-French dictionary site and read it's HTML. The concept of [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), to me at the time, was completely unheard of. It was then when I made that discovery that I decided to rely on an API.

In the context of using Flask and React, CORS warnings were still encountered. Fortunately, `flask-CORS` allows the Flask backend and React frontend to communicate with each other.

## APIs
I hoped to use Google Cloud Platform's translation API, but there was a required fee during the initial stages of QUOI. Alternatives needed to be considered, and I found the [Collins Dictionary API](https://www.collinsdictionary.com/api/) to be the best option. As of August 16, 2019, it appears that GCP [no longer has a required fee](https://cloud.google.com/translate/pricing) for its translation services, assuming that there is low usage. At the moment, QUOI will only use the Collins API - GCP translate or other APIs may be considered in future releases.

### How do we access French terms and definitions?
Due to [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), we cannot parse through an online French dictionary site's HTML using an HTTP request. The best workaround is to use an **API** to find word definitions.

#### Some APIs that are currently in use:
- [Collins (Benedict) API](https://www.collinsdictionary.com/api/)

#### Some APIs to consider:
- [Glosbe](https://glosbe.com/a-api) -- could not get API key. However, it might be possible to use without it.
- [Google Cloud Translation](https://cloud.google.com/translate/) -- not free. Only a free trial available
- [Yandex API](https://tech.yandex.com/translate/) -- unsure. Translation and dictionary APIs available.
- [Pons](https://en.pons.com/p/online-dictionary/developers/api)
- [FreeDict](https://github.com/freedict/fd-dictionaries/wiki/FreeDict-API)

### How can we use design patterns in this project?
Currently still WIP. Some patterns to consider:
- [MVC](https://www.tutorialspoint.com/design_pattern/mvc_pattern)
- [Proxy](https://refactoring.guru/design-patterns/proxy)
- [Other patterns](https://refactoring.guru/design-patterns/catalog)

### Programming languages, libraries, frameworks, databases, CI/CD?
These are what's planned so far:
- Programming language: Typescript
- UI: Bootstrap (or other compatible libraries), sass
- CI/CD: Travis CI
- Testing: Jest

Other considerations:
- Sinon + Mocha/Jasmine + Chai + Enzyme/React Test Renderer -- if not using jest
- Cypress.io for integration testing
- React (try [this](https://engineering.musefind.com/how-to-build-a-chrome-extension-with-react-js-e2bae31747fc))
- Vue

Very good links (testing):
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

### Possibly useful links for the future?
- [defining object prototypes - es5 vs es6](https://scotch.io/tutorials/demystifying-es6-classes-and-prototypal-inheritance)

### What additional features could we add to this extension?
Typically, features would be discussed between developers and the clients. However, since this a self-developed project, I currently act as both client and developer. I may decide to add, remove, or alter features over time. 

Some ideas in mind:
- instructions page
- thesaurus (as an option)
- pronunciation (as an option)
- favourites

### What about other languages? And English-French?
Currently, I only have a French-English version in mind. However, if I have the time, I may consider supporting additional languages.