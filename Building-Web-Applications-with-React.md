This is a list of things you might need/want to learn about building front-end web applications using Javascript and React. If you use [`create-react-app`](https://create-react-app.dev) (CRA) or one of the larger React frameworks, a lot of the details mentioned here are abstracted away for you. However, a good awareness of the underlying tools is useful -- you will eventually work on projects that have been hand-configured and/or use different toolsets. For an idea of the amount of abstraction involved in CRA, you can try [ejecting it](https://create-react-app.dev/docs/available-scripts#npm-run-eject) and then look at the (very long) `package.json` and configuration files/scripts that result.

There are a number of guides for "creating react apps without Create React App", such as [this one](https://blog.bitsrc.io/create-react-app-without-create-react-app-b0a5806a92), and some of these guides have been useful in creating this resource list.

Please note that while there are online courses covering all of these subjects, many of them become out-of-date very quickly -- often the home websites of the tools/libraries themselves provide the best and most up-to-date learning resources. What most people need is some sort of ordered list of things to learn, so that is what I have attempted to present here. Since BJSS provides free O'Reilly access on request a lot of the resources I reference here are from O'Reilly Learning.

I can't promise to have fully read/reviewed or even to understand all of the subjects on this page, and I will keep it updated as/when I find better resources.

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

[React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning is a massive course and covers many of the key features of modern React development (including a basic JavaScript refresher section) with brief tasters of lots of other related topics, for example: React Frameworks, Redux, Next.JS, Http Requests, CSS animations, React Testing, TypeScript. The presenter of this course has also written a book, an early preview of which is [available on O'Reilly Learning](https://learning.oreilly.com/library/view/react-js-key/9781803234502/).

The Beta version of the official [Learn React](https://beta.reactjs.org/learn) site gives a great summary, as does [this cheat sheet](https://www.freecodecamp.org/news/the-react-cheatsheet/) -- some of which I might precis in this repo. [React Cookbook](https://learning.oreilly.com/library/view/react-cookbook/9781492085836/) is also very useful, and provides a "recipe-based" set of example code to solve a number of common React problems. It is a good book to read once you have a solid grounding in the basics.

_Note: In older versions of React, components were composed using a class-based syntax and lifecycle methods (to manage component updates). React 16.8 essentially abandoned this approach in favour of function-based components. While you should be aware of class-based components (some projects still use them), you are advised to learn the more modern function-based techniques. You should review the content of older courses before you start, to ensure that they cover the modern syntax._

## Routing

By default React apps are Single Page Applications (SPAs). This means that as you navigate around your application, the URL does not change. A router allows you to turn your app into a Multi Page Application (MPA) -- or at least make it _look like one_ -- by using the URL to indicate/control what part of the application's UI is shown to the user. A router also allows the user to bookmark pages and navigate around the site using their browser's history (forward/back etc.) and allows the app to programmatically manipulate the history without reloading the page and losing the app's state. Most React applications use [React Router](https://reactrouter.com) for this purpose, the functionality of which is well covered in [React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning. There is some interesting stuff coming up in [the next version of React Router](https://remix.run/blog/remixing-react-router), which will port some functionality from the related [Remix](https://remix.run) project.

## Compilation / Transpilation

Not all browsers support the most recent features of JavaScript (Internet Explorer, particularly) and most React applications make use of more modern features to make the code easier to read/write. React also relies heavily on [JSX](https://reactjs.org/docs/introducing-jsx.html), which is not supported by any browsers and so must be translated into pure JavaScript before being used. Transpilers are used to translate your code into JavaScript that is supported by a defined set of browsers. The most commonly-used transpiler is [`babel`](https://babeljs.io).

As time goes on, support of modern JavaScript syntax becomes more widespread and the older browsers are gradually going out of support. As such, `babel` doesn't need to do as much of the heavy lifting any more and many modern build tools (see below) now include JSX transpilation out-of-the-box.

## Build Tools / Bundlers

Developing React applications can require a large number of node packages that can easily exceed 400Mb in size, but most of these files are not necessary for the final production website. A build tool examines your code files and produce a dependency graph, consisting of all the modules your application requires in order to function, then uses this graph to generate one or more minified JavaScript or CSS files. Such tools will usually perform different steps for development and production builds -- production builds need to prioritise site loading time, whereas development builds prioritise build speed and include extra debug tools.

CRA uses [`webpack`](https://webpack.js.org/concepts/plugins/), which is very popular, but requires configuration and plugins for use with React. Other bundlers attempt to reduce this configuration overhead -- for example, [`parcel`](https://parceljs.org) bills itself as fast and "configuration-free" (and also incorporates a transpiler). Alternatively, tools like [`grunt`](https://gruntjs.com) and [`gulp`](https://gulpjs.com) also allow you to automate more complex build workflows.

There appear to be a lot of new players in this area (such as [esbuild](https://esbuild.github.io), [snowpack](https://www.snowpack.dev), [vite](https://vitejs.dev), [wmr](https://wmr.dev/docs/)), all with slightly different approaches -- see [this post](https://css-tricks.com/comparing-the-new-generation-of-build-tools/) for a nice comparison.

## Running a Development Environment

While you are developing a React application, you'll want to keep a copy of the site continuously running on your machine, and for that copy to be rebuilt each time you alter your code. As such most build tools also include development servers that can perform hot reloading/refreshing (to allow the development site to update whenever the code changes, while retaining state).

CRA uses [`webpack-dev-server`](https://github.com/webpack/webpack-dev-server) to run its development server and [`react-refresh-webpack-plugin`](https://github.com/pmmmwh/react-refresh-webpack-plugin) to perform "hot reloading".

`parcel` has [its own development server](https://parceljs.org/features/development/) with similar features.

## Code Splitting and Lazy Loading

When your React application gets big, you can end up with a lot of bundled code for the end user to download, and this can adversely affect page load times. Code splitting and lazy loading are two techniques that are commonly used to optimize performance. Code splitting is the process of splitting up a large file or module into smaller chunks that can be loaded on-demand. Lazy loading is the process of loading what is needed for the application only when it is needed. These two techniques can be used in isolation, but if you use code splitting to get small file sizes in conjunction with lazy loading to only download those files when needed, you can achieve significant speed improvements. See [the official documentation](https://reactjs.org/docs/code-splitting.html) for a more detailed explanation.

## Linters and Auto-Formatters

When you are working in a large team, it is important to use a consistent coding style, and to spot code quality issues as early as possible in the development process. Linters are used to automatically check your source code for programmatic and stylistic errors -- [`ESLint`](https://eslint.org) is the most common tool for JavaScript, and also has plugins for most IDEs (such as VSCode). [JSHint](https://jshint.com) is an alternative.

You can also use auto-formatting tools such as [`prettier`](https://prettier.io) in your IDE. These tools remove the need for the style-checking provided by linters (because they automatically rewrite your code to a common style). Linters are still required to check for code-quality errors.

## Testing

Really, this topic should have been near to the top of this page, since you should ideally follow a Test-Driven Development approach and write your tests before you write your code -- testing should never be an afterthought -- but when you are learning, you really need to understand the code before you can understand how best to test it.

The primary testing tool for JavaScript code is [`jest`](https://jestjs.io) and a number of extra packages are available to allow you to render React applications and examine the DOM of the rendered page. You should be aware of the following packages:

- Some older projects might use [Enzyme](https://enzymejs.github.io/enzyme/), which was created by Airbnb and is primarily used for unit testing the low-level details of your code. It allows you to shallow-render React components and examine their state/props, as well as to select low-level DOM elements by their properties (ID, class, type) and test their content. This is not necessarily considered good practice any more.
- [`Testing Library`](https://testing-library.com) approaches things differently, by recognising that you will often change the low-level implementation details of your code without actually impacting the end-user experience. Testing Library therefore operates on the principle that "The more your tests resemble the way your software is used, the more confidence they can give you". Gone is the ability to examine the internal details of your React code, and even to select elements by ID and class. Instead, you are expected to select things by "role" (as used for Accessibility and screen readers -- see later) and "text", so that your tests are a better reflection of the actual user experience. Additional packages are provided for custom DOM matching ([`@testing-library/jest-dom`](https://testing-library.com/docs/ecosystem-jest-dom)), simulating user events ([`@testing-library/user-event`](https://testing-library.com/docs/user-event/intro)), rendering React components ([React Testing Library `@testing-library/react`](https://testing-library.com/docs/react-testing-library/intro/)) and testing React Hooks ([React Hooks Testing Library `@testing-library/react-hooks`](https://react-hooks-testing-library.com)).
- [`cypress`](https://www.cypress.io) is a comprehensive testing library particularly geared towards end-to-end testing. As such it is commonly used both by developers and test engineers.

For most modern projects you should focus primarily on learning Jest and Testing Library, then look at cypress, and only consider Enzyme if you're working on a project that already uses it. Anything you can learn about [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development) (Red, Green, Refactor) and [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming) will also prove useful, since learning to produce code in independently-testable units is a valuable skill in itself. The classic text on TDD is Kent Beck's [Test Driven Development: By Example](https://learning.oreilly.com/library/view/test-driven-development/0321146530/).

The [Test-Driven Development for JavaScript](https://learning.oreilly.com/videos/test-driven-development-for/9780137864591/) course is available on O'Reilly Learning and provides a good introduction to most of these topics. For React, it covers Enzyme in more detail than Testing Library but a lot of the general content on Jest is still useful.

The [Simplify Testing with React Testing Library](https://learning.oreilly.com/library/view/simplify-testing-with/9781800564459/) book might also be worth a look.

## Interacting with APIs

At some point, nearly all React applications will need to synchronise their local state with a remote server, and this will be achieved by calling a server-side API. While you can use the JavaScript `fetch` functionality to do this, it's rather basic, and there are some commonly-used tools that abstract away some of the boilerplate code for you.

[`axios`](https://axios-http.com/docs/intro) is a promise-based http client that is often used to communicate with REST services. For graphql APIs, [`graphql-request`](https://github.com/prisma-labs/graphql-request) performs a similar function.

[`react-query`](https://tanstack.com/query/v4/?from=reactQueryV3&original=https://react-query-v3.tanstack.com/) is billed as "the missing data-fetching library for React". It sticks closely to React's declarative style and makes fetching, caching, synchronizing and updating server state much simpler. It probably replaces some of the use-cases for global state management (see below) because it provides a global "query context", to which you provide uniquely named queries, where a mutation query in one component can invalidate a fetch query used by another. It can easily be combined with `axios` and `graphql-request` using custom React hooks.

### Mocking APIs

You will often find yourself needing to test your React UI without interacting directly with a server-side API. For example, you might need to run automated tests without relying on the status of your API server, or have to build your UI site before the server API is even available.
There are two main approaches to this:
 - Your application makes genuine API requests (as it would in production) but these requests are _intercepted_ by another tool, which either redirects the request to a test server or directly returns test data to the calling function.
 - The client-side request functionality is replaced (for testing purposes) with a mock function that doesn't even attempt an API call, but instead simulates it by directly returning test data to the UI.

One approach (which can be used both for manual and automatic testing) is to produced mocked versions of all of your API calls, place them into a React context, and then can wrap your test code in that "testing" context; When you are ready to use the actual API, all you need to do is swap out your "testing" context for your "production" context and you're done. Alternatively you can mock individual function calls (axios.get, for example) on a per-test basis.

## Global State Management

As your React app grows in complexity, you will often find yourself "lifting" state up into higher level components and then passing that state data down as props through a number of lower-level components to where it is required. This can lead to complex chains of data passing (known as "prop drilling") where intermediate components have to handle data that they do not use, just to pass it to lower level components. In order to avoid this, a number of global state management libraries have been developed, allowing you to manage your state in a single "store", to which individual components can subscribe.

[React context](https://reactjs.org/docs/context.html) can _technically_ be used for this, but for performance reasons it is not recommended for complex states that change frequently. It might perhaps be useful for storing login or theme data but not for anything more complicated than that.

State management packages like [`redux`](https://redux.js.org) or [`recoil`](https://recoiljs.org) are commonly used for managing complex global states. Summaries of React Context and Redux are provided in [React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning.

[This post](https://daveceddia.com/react-state-management/) provides a useful summary.

## Frameworks

React is one tool among many that are needed to produce a fully-formed web application, and it is designed to be fairly stand-alone and to allow you to mix-and-match with other tools. React frameworks, on the other hand, combine many tools to give you an "opinionated" but fully-formed development environment. Frameworks tend to give you ease-of-use at the expense of some flexibility.

### Next.JS

[Next.JS](https://nextjs.org) (among other things) allows pages to be partially or fully rendered on the server. Like CRA, it bundles together many of the utilities discussed on this page (transpilation, bundling, dev server, code splitting) and therefore constitues a more "complete" development environment.

[React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning provides a good introduction to Next.JS. The [Official NextJS Learning site](https://nextjs.org/learn/foundations/about-nextjs) is also very useful and provides a good overview of the processes discussed on this page.

[Real-World Next.JS (book)](https://learning.oreilly.com/library/view/real-world-next-js/9781801073493/) looks recent and might be interesting.

### Remix

[Remix](https://remix.run) is a full-stack framework. The developers for this project are also heavily involved in React Router and there is a lot of crossover between these projects.

## Component-Driven User Interfaces

As your User Interfaces become more complex, you will start repeating yourself -- developing a component for one project and then a slightly tweaked version of the same thing for another project. Component-Driven design encourages you to make your components as reusable as possible so that over time you can build up a library of custom components that you can easily incorporate into new projects and extend their complexity as new use cases emerge. [This website](https://www.componentdriven.org) provides a good overview of the concept and provides links to other material.

Component Library tools (such as [`storybook`](https://storybook.js.org) and [`ladle`](https://ladle.dev)) can be used to manage and test your components, share them with other developers/designers, and easily integrate them into your projects.

## Accessibility

You should make your websites as easily-accessible to as many users as you can. Over time, a number of standards have grown up to govern how this should be done, both with regard to general UI design, and ensuring content is suitable for screen-reader software. The [MDN docs](https://developer.mozilla.org/en-US/docs/Web/Accessibility) look like a good place to start.

## Developing Server APIs

At some point you may need to also learn something about creating server APIs. In order to round-out my knowledge of MERN stack (MongoDB, Express, React, Node) development, I'm currently working through [GraphQL in Action](https://learning.oreilly.com/library/view/graphql-in-action/9781617295683/) from O'Reilly Learning, and developing on my own database/API using [MongoDB](https://www.mongodb.com/languages/mongodb-with-nodejs) and [Apollo Server Express](https://www.apollographql.com/docs/apollo-server/integrations/middleware/#apollo-server-express).