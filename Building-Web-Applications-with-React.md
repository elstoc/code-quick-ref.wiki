This is a list of things you might need/want to learn about building front-end web applications using Javascript and React. If you use [`create-react-app`](https://create-react-app.dev) (CRA) or one of the larger React frameworks, a lot of the details mentioned here are abstracted away for you. However, a good awareness of the deeper details is useful, especially because eventually you will work on projects that have been hand-configured and/or use different toolsets. For an idea of the amount of abstraction involved in CRA, you can try [ejecting it](https://create-react-app.dev/docs/available-scripts#npm-run-eject) and then look at the (very long) `package.json` file that results.

There are a number of guides for "creating react apps without Create React App", such as [this one](https://blog.bitsrc.io/create-react-app-without-create-react-app-b0a5806a92), and some of these guides have been useful in creating this resource list.

Please note that while there are online courses covering all of these subjects, many of them become out-of-date very quickly -- often the home websites of the tools/libraries themselves provide the best and most up-to-date learning resources. What most people need is some sort of ordered list of things to learn, so that is what I have attempted to present here. Since BJSS provides free O'Reilly access on request a lot of the resources I reference here are from O'Reilly Learning.

## HTML/CSS/SASS

You will need a good working knowledge of HTML and CSS (you are doing web development after all). [W3Schools](https://www.w3schools.com) is a useful resource, and also covers many of the other topics mentioned here. Many websites also use the [SASS](https://sass-lang.com) CSS pre-processor (also covered in the [W3Schools website](https://www.w3schools.com/sass/default.php)).

## JavaScript

React is written in JavaScript, and you will need to know your way around it. [JavaScript: The Definitive Guide](https://learning.oreilly.com/library/view/javascript-the-definitive/9781491952016/) is an excellent and comprehensive book covering all things Javascript. I am currently working through it to help me put together the JS cheat-sheets in this repo. As well as exhaustive coverage of the JavaScript language and standard library, it also provides good summaries of some of the other subjects covered here, such as JavaScript in web browsers, NodeJS, and various tools and extensions (Linting, Unit Testing, Package Management, Code Bundling and Transpilation, JSX).

If you haven't used JavaScript in a while, there are a few more modern features that you will almost certainly need to be aware of while learning React:

- Arrow function syntax
- Array and Object decomposition
- The spread and rest operators
- `async`/`await` as an alternative to the `Promise` syntax, for interacting with APIs

## TypeScript

TypeScript is a strict syntactical superset of JavaScript and adds optional static typing to the language. [React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning, gives a good, albeit brief, overview of TypeScript. The presenter of this course has also produced another ([Understanding TypeScript](https://learning.oreilly.com/videos/understanding-typescript/9781789951905/)) that covers TypeScript in detail -- I haven't watched it but it seems highly rated. TypeScript is entirely optional when developing React applications, and you are therefore advised to stick to the basic overview for now and learn more as and when you need to.

## NodeJS

[`nodeJS`](https://nodejs.org/en/) is a back-end JavaScript runtime environment. While it was originally built for server-side scripts (so that developers could code the entire web stack without ever leaving JavaScript), its package manager ([`npm`](https://nodejs.org/en/knowledge/getting-started/npm/what-is-npm/)) is also commonly used to manage client-side web applications, in conjunction with build tools like webpack (see below). You will need to be familiar with how to use `npm` as well as [`npx`](https://nodejs.dev/learn/the-npx-nodejs-package-runner) (to execute package commands from node modules within the current project path) and [`nvm`](https://github.com/nvm-sh/nvm) (to quickly install and use different versions of node via the command line).

Most courses/books on React cover node and npm in sufficient detail for React development but if you'd like to learn more, the official [Learn NodeJS](https://nodejs.dev/learn) site provides a useful starting point.

## React

Now we come to the main event.

[React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning is a massive course and covers many of the key features of modern React development (including a basic JavaScript refresher section) with brief tasters of lots of other related topics, for example: React Frameworks, Redux, Next.JS, Http Requests, CSS animations, React Testing, TypeScript. The presenter of this course has written a book, an early preview of which is also [available on O'Reilly Learning](https://learning.oreilly.com/library/view/react-js-key/9781803234502/).

The Beta version of the official [Learn React](https://beta.reactjs.org/learn) site gives a great summary, as does [this cheat sheet](https://www.freecodecamp.org/news/the-react-cheatsheet/) -- some of which I might precis in this repo. [React Cookbook](https://learning.oreilly.com/library/view/react-cookbook/9781492085836/) looks interesting too.

_Note: In older versions of React, components were composed using a class-based syntax and lifecycle methods (to manage component updates). React 16.8 essentially abandoned this approach in favour of function-based components. While you should be aware of class-based components (some projects still use them), you are advised to learn the more modern function-based techniques. You should review the content of older courses before you start, to ensure that they cover the modern syntax._

## Routing

By default React apps are Single Page Applications (SPAs). This means that as you navigate around your application, the URL does not change. Routers allow you to turn your app into a Multi Page Application (MPA) -- or at least make it _look like one_ -- by using the URL to indicate/control what part of the application's UI is shown to the user. A router also allows the user to bookmark pages and navigate around your site using their browser's history. Most React applications use [React Router](https://reactrouter.com) for this purpose. Its functionality is well covered in [React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning. There is some interesting stuff coming up in [the next version of React Router](https://remix.run/blog/remixing-react-router).

## Compilation / Transpilation

Most React applications use JavaScript features that aren't necessarily supported by all browsers (particularly if you need to support Internet Explorer). In addition, React relies on JSX, which must be translated into pure JavaScript before being used by your browser. Transpilers perform this translation step, and the most commonly-used is [`babel`](https://babeljs.io).

As time goes on, more and more browsers support modern JavaScript syntax and fewer older browsers need to be supported. As such, `babel` doesn't need to do as much of the heavy lifting any more and many modern build tools (see below) now include JSX transpilation out-of-the-box.

## Build Tools / Bundlers

CRA uses [`webpack`](https://webpack.js.org/concepts/plugins/), which is very popular, but requires configuration and plugins for use with React. Other bundlers attempt to reduce this configuration overhead -- for example, [`parcel`](https://parceljs.org) bills itself as fast and "configuration-free" (and also incorporates a transpiler). Alternatively, tools like [`grunt`](https://gruntjs.com) and [`gulp`](https://gulpjs.com) also allow you to automate build workflow.

There appear to be a lot of new players in this area (such as [esbuild](https://esbuild.github.io), [snowpack](https://www.snowpack.dev), [vite](https://vitejs.dev), [wmr](https://wmr.dev/docs/)), all with slightly different approaches -- see [this post](https://css-tricks.com/comparing-the-new-generation-of-build-tools/) for a nice comparison.

## Running a Development Environment

This is quite tightly coupled with your choice of Build Tool, as most of the build tools listed above also include dev servers and their own methods of performing hot reloading/refreshing (to allow the development version of the site to update whenever the code changes, while retaining state).

CRA uses [`webpack-dev-server`](https://github.com/webpack/webpack-dev-server) to run its development server and appears to use [`react-refresh-webpack-plugin`](https://github.com/pmmmwh/react-refresh-webpack-plugin) to perform "hot reloading".

`parcel` has [its own development server](https://parceljs.org/features/development/) with similar features.

## Code Splitting and Lazy Loading

When your React application gets big, you can end up with a lot of bundled code for the end user to download, and this can affect page load times. Code splitting and lazy loading are two techniques that are commonly used to optimize performance. Code splitting is the process of splitting up a large file or module into smaller chunks that can be loaded on-demand. Lazy loading is the process of loading what is needed for the application only when it is needed. These two techniques can be used in isolation, but if you use code splitting to get small file sizes in conjunction with lazy loading to only download those files when needed, you can achieve significant speed improvements. See [the official documentation](https://reactjs.org/docs/code-splitting.html) for a more detailed explanation.

## Linters and Auto-Formatters

Linting is the automated checking of your source code for programmatic and stylistic errors. This is done by using a lint tool (otherwise known as linter). JavaScript code is commonly linted using [`ESLint`](https://eslint.org), which also provides plugins for most IDEs (such as VSCode). [JSHint](https://jshint.com) is an alternative.

You can use code auto-formatting tools such as [`prettier`](https://prettier.io) in your IDE. These tools remove the need for the style-checking provided by linters (because they automatically rewrite your code to a common style). Linters are still required to check for code-quality errors.

## Testing

The primary testing tool for JavaScript code is [`jest`](https://jestjs.io) and a number of extra packages are available to allow you to examine the DOM and render React applications. You should be aware of the following packages:

- Some older projects might use [Enzyme](https://enzymejs.github.io/enzyme/), which was created by Airbnb and is primarily used for unit testing the low-level details of your code. It allows you to shallow-render React components and examine their state/props, as well as to select low-level DOM elements (like `<div>`s) by their properties (ID, class, type) and test their content.
- [`Testing Library`](https://testing-library.com) approaches things differently, by recognising that you will often change the low-level implementation details of your code without actually impacting the end-user experience. Testing Library therefore operates on the principle that "The more your tests resemble the way your software is used, the more confidence they can give you". Gone is the ability to examine the internal details of your React code, and even to select elements by ID and class. Instead, you are expected to select things by "role" (as used for Accessibility and screen readers -- see later) and "text" so that your tests are a reflection of the actual user experience. Additional packages are provided for custom DOM matching ([`@testing-library/jest-dom`](https://testing-library.com/docs/ecosystem-jest-dom)), simulating user events ([`@testing-library/user-event`](https://testing-library.com/docs/user-event/intro)), rendering React components ([React Testing Library `@testing-library/react`](https://testing-library.com/docs/react-testing-library/intro/)) and testing React Hooks ([React Hooks Testing Library `@testing-library/react-hooks`](https://react-hooks-testing-library.com)).
- [`cypress`](https://www.cypress.io) is a comprehensive testing library particularly geared towards end-to-end testing. As such it may be used both by developers and test engineers.

For most modern projects you should focus primarily on learning Jest and Testing Library, then look at cypress, and only consider Enzyme if you're working on a project that already uses it. Anything you can learn about [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development) (Red, Green, Refactor) and [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming) will also prove useful, since learning to produce code in independently-testable units is a skill in itself.

The [Test-Driven Development for JavaScript](https://learning.oreilly.com/videos/test-driven-development-for/9780137864591/) course is available on O'Reilly Learning and provides a good introduction to most of these topics. For React, it covers Enzyme in more detail than Testing Library but a lot of the general content on Jest will still be useful.

The [Simplify Testing with React Testing Library](https://learning.oreilly.com/library/view/simplify-testing-with/9781800564459/) book might also be worth a look.

## Interacting with APIs

[`axios`](https://axios-http.com/docs/intro) is a promise-based http client that is often used to communicate with REST services

[`react-query`](https://tanstack.com/query/v4/?from=reactQueryV3&original=https://react-query-v3.tanstack.com/) is "the missing data-fetching library for React". It appears to stick more closely to React's declarative style and makes fetching, caching, synchronizing and updating server state much simpler. It probably replaces some of the use-cases for global state management because it provides a global "query context", to which you provide uniquely named queries, where a mutation query in one component can invalidate a fetch query used by another.

For graphql APIs, [`graphql-request`](https://github.com/prisma-labs/graphql-request) can be easily integrated with react-query using a custom hook.

### Mocking APIs

Testing your UI independently of your API calls is a common requirement, for example, where you want to run automated tests without relying on the status of your API server, or even where the API has not yet been built. There are two main approaches to this -- you can either choose to _intercept_ your API calls (i.e. the UI makes a genuine API request which is subsequently redirected to another URL or function that returns test data), or replace the client-side request functionality with something that doesn't even attempt an API call (but instead simulates it by directly returning test data to the UI).

One approach (which can be used both for manual and automatic testing) is to produced mocked versions of all of your API calls that you can place into a React context. You can then wrap your tests in the mock API context; When you are ready to use the actual API, all you need to do is wrap the app in your "real" API context and you're done. Alternatively you can mock individual function calls (axios.get, for example) on a per-test basis.

## Global State Management

Most React projects make use of global state in some form or another. [React context](https://reactjs.org/docs/context.html) can be used for this, but has some limitations and is not really recommended for large projects. State management packages like [`redux`](https://redux.js.org) or [`recoil`](https://recoiljs.org) are commonly used for managing complex global states. Summaries of React Context and Redux are provided in [React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning.

## Building Component Libraries

If you build your own pure, reusable library of components, you can manage them with Component Library tools such as [`storybook`](https://storybook.js.org) and [`ladle`](https://ladle.dev).

## Frameworks

### Next.JS

[Next.JS](https://nextjs.org) is a React framework that blurs the lines between the server and the client and allows pages to be partially or fully rendered on the server. Like CRA, it bundles together many of the utilities discussed on this page (transpilation, bundling, dev server, code splitting) and therefore constitues a more "complete" development environment.

[React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning provides a good introduction to Next.JS. The [Official NextJS Learning site](https://nextjs.org/learn/foundations/about-nextjs) is also very useful and provides a good overview of the processes discussed on this page.

[Real-World Next.JS (book)](https://learning.oreilly.com/library/view/real-world-next-js/9781801073493/) looks recent and might be interesting.

### Remix

[Remix](https://remix.run) is a full-stack framework. The developers for this project are also heavily involved in React Router and there is a lot of crossover between these projects.

## Developing Server APIs

I'm currently working through [GraphQL in Action](https://learning.oreilly.com/library/view/graphql-in-action/9781617295683/) from O'Reilly Learning and working on my own database/API using [MongoDB](https://www.mongodb.com/languages/mongodb-with-nodejs) and [Apollo Server Express](https://www.apollographql.com/docs/apollo-server/integrations/middleware/#apollo-server-express).

## Accessibility

Screen reader technology, ARIA roles, and integration with Testing Library. The [MDN docs](https://developer.mozilla.org/en-US/docs/Web/Accessibility) look like a good place to start.