This is a sprawling random list of things to learn about building web apps with Javascript and React. A lot of the packages referenced here were found by running [`create-react-app`](https://create-react-app.dev) (CRA) and then [ejecting it](https://create-react-app.dev/docs/available-scripts#npm-run-eject), reviewing the resulting `package.json` file, and discarding the things that seemed unnecessary.

Also consulted various guides for "creating react apps without Create React App", such as [this one](https://blog.bitsrc.io/create-react-app-without-create-react-app-b0a5806a92).

## Javascript

[JavaScript: The Definitive Guide](https://learning.oreilly.com/library/view/javascript-the-definitive/9781491952016/) is an excellent and comprehensive book covering all things Javascript. I am currently working through it to help me put together the JS cheat-sheet in this repo.

## NodeJS

And `npm`, `npx`, `nvm`.

## React

[React - The Complete Guide](https://learning.oreilly.com/videos/react-the/9781801812603/) on O'Reilly Learning is a massive course and covers many of the key features of modern React development with tasters of lots of related topics including testing and React-based frameworks. The github project featuring code from this course is [here](https://github.com/academind/react-complete-guide-code/tree/master) (or [here](https://github.com/PacktPublishing/React---The-Complete-Guide-includes-Hooks-React-Router-and-Redux-Second-Edition) in a slightly different format). The presenter of this course has written a book, an early preview of which is also [available on O'Reilly Learning](https://learning.oreilly.com/library/view/react-js-key/9781803234502/).

The Beta version of the official [Learn React](https://beta.reactjs.org/learn) site gives a great summary, as does [this cheat sheet](https://www.freecodecamp.org/news/the-react-cheatsheet/) -- some of which I might precis here.

## Compilation / Transpilation

Babel

## Bundlers

- [`webpack`](https://webpack.js.org/concepts/plugins/)

## Running a Development Environment

- CRA uses [`webpack-dev-server`](https://github.com/webpack/webpack-dev-server) to run its development server and appears to use [`react-refresh-webpack-plugin`](https://github.com/pmmmwh/react-refresh-webpack-plugin) to perform "hot reloading" -- allowing a live site to be refreshed on code update, while retaining state.

## Linters

ESLint

## Testing

Use [`jest`](https://jestjs.io) alongside the [React Testing Library (`@testing-library/react`)](https://testing-library.com/docs/react-testing-library/intro/). Older projects might use [Enzyme](https://enzymejs.github.io/enzyme/) but RTL is considered the more modern way to do things and it aims to persuade you to test in a more user-oriented way (rather than testing component internals like state/props).

For testing hooks, you can use the [React Hooks Testing Library (`@testing-library/react-hooks`)](https://react-hooks-testing-library.com).

The following will also be necessary for full DOM/user-interaction testing: [`@testing-library/jest-dom`](https://testing-library.com/docs/ecosystem-jest-dom), [`@testing-library/user-event`](https://testing-library.com/docs/user-event/intro) (see [here](https://www.npmjs.com/org/testing-library) for a full list of the testing-library packages).

Cypress is another testing library mentioned, specifically targeting end-to-end testing. Is it worth looking at this?

### Test Driven Development

[Test-Driven Development for JavaScript](https://learning.oreilly.com/videos/test-driven-development-for/9780137864591/) course is available on O'Reilly Learning and is an ok introduction to testing with jest.

Also maybe worth learning about Functional Programming and creating pure functions for easier testing.

## Interacting with APIs

- [`axios`](https://axios-http.com/docs/intro) is a promise-based http client that is often used to communicate with REST services
- [`react-query`](https://tanstack.com/query/v4/?from=reactQueryV3&original=https://react-query-v3.tanstack.com/) is "the missing data-fetching library for React, but in more technical terms, it makes fetching, caching, synchronizing and updating server state in your React applications a breeze".
- For graphql APIs, [`graphql-request`](https://github.com/prisma-labs/graphql-request) can be easily integrated with react-query.

## Global State Management

Most React projects make use of global state in some form or another. [React context](https://reactjs.org/docs/context.html) can be used for this, but has some limitations, so state management packages like [`redux`](https://redux.js.org) or [`recoil`](https://recoiljs.org).