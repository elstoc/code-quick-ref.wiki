This is a sprawling random list of things to learn about building web apps with Javascript and React. A lot of the packages referenced here were found by running [`create-react-app`](https://create-react-app.dev) (CRA) and then [ejecting it](https://create-react-app.dev/docs/available-scripts#npm-run-eject), reviewing the resulting `package.json` file, and discarding the things that seemed unnecessary.

Also consulted various guides for "creating react apps without Create React App", such as [this one](https://blog.bitsrc.io/create-react-app-without-create-react-app-b0a5806a92).

## Javascript

## NodeJS

And `npm`, `npx`, `nvm`.

## React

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

For testing hooks, you can use the [React Hooks Testing Library](https://react-hooks-testing-library.com) -- package `@testing-library/react-hooks`.

The following will also be necessary for full DOM/user-interaction testing: [`@testing-library/jest-dom`](https://testing-library.com/docs/ecosystem-jest-dom), [`@testing-library/user-event`](https://testing-library.com/docs/user-event/intro) (see [here](https://www.npmjs.com/org/testing-library) for a full list of the testing-library packages).

Cypress is another testing library mentioned, specifically targeting end-to-end testing. Is it worth looking at this?

### Test Driven Development

and Functional Programming...