# Summary

In reviewing the codebase, I wanted to bring up a few things that I have found useful working with React. This shouldn't be interpreted as "this is how I've done things, therefore this is how things should be done"; there are certainly many different valid ways to do things and I am happy to adjust to different coding styles/conventions. These are merely things which may not have been considered, or have been considered and dismissed.


# File structure

## Directories for each component/container
i.e. instead of

```
components
  |_ MyComponent.js
```

something like this:

```
components
  |_MyComponent
    |_index.js
    |_MyComponent.js
```
### Why?
There are often files that go along with component files--such as internationalization definitions, test files (possibly--more on this later). This structure lets those files stay with the component that they concern. The `index.js` file is generally just the following:

```
export { default } from './MyComponent';
export * from './MyComponent'; // if MyComponent has named exports
```

This lets the component be imported as though it were just a file (i.e. `import MyComponent from './components/MyComponent` instead of `import MyComponent from './components/MyComponent/MyComponent`). Higher-level directories could have index files that export a bunch of its children, if necessary.

### Downsides
More boilerplate. `index.js` can seem like cruft.

## Use default exports

There are several modules that list their only export as `export { MyComponent };`. In general, I think modules should export their primary export as default, i.e. `export default MyComponent;`. Note that if a file needs to export additional symbols, it can name those exports in addition to the default export.

### Why

Terser, more flexible import syntax; `import MyComponent from './MyComponent';` instead of `import { MyComponent } from './MyComponent';`. This also makes it easier to name the import whatever is necessary, e.g. to avoid naming conflicts in the importing file.


## Placing test files in the same directory as the file they are testing

This goes well with the point about different directories above. This is certainly a debatable decision, but I've liked it when I've used it.

e.g.

```
MyComponent
  |_MyComponent.js
  |_MyComponent.test.js
```

### Why

Pairs tests closely with their unit under test, makes it particularly easy to find the test file for a module. Also, if a module is deleted from the codebase, you can just delete the directory and don't need to separately find and delete its test (granted, that's a very minor effort).

### Downsides

Mixes product code with test code. Requires a slightly different eslint configuration for test files (to put jest globals into scope, etc.). It's definitely possibly to have eslint apply different configs for file patterns, and not just different directories, but I'm not sure how configurable create-react-app makes eslint without ejecting.

## Use `const` and `let`, never `var`

There is now no reason to ever use `var`; `const` should always be used except in those cases where assignments will have to be made after initialization, in which case `let` should be used. I'm not sure exactly what the browser support for `const`/`let` is, but Babel should transpile them to `var` as necessary anyway.

### Why

`var` is weird and has some potentially dangerous behaviors if you're not careful. It's not block-scoped, and var declarations are always "hoisted" by the JS engine to the top of the closest function they are in. `let` and `const` are block scoped, as one would generally assume variable declarations to be. Also, using `const` gives you a sanity check; if you declare everything `const` by default, and then assign to it, the transpiler will yell at you, and you can determine whether you meant to reassign or if you messed up.


## Immutable.js

Immutable.js is a library for creating and manipulating immutable collections; once an Immutable collection is created, that object never changes. If you want to change the object, you will instead get a new object instance

### Why

Immutability is a useful property, particularly in React/Redux. React has an optimized version of `React.Component`, called `React.PureComponent` that skips re-renders if its props are the same as before by reference--so if you have a prop that is a plain array, and you push an item onto it, the array object has not changed and the component will not rerender (this has bitten me in the past). Redux has immutability as a precondition; any time a reducer changes state, it is expected to return a new object and not change the previous object. This is crucial to a lot of the magic that Redux enables. Of course, you *can* implement immutability yourself, by deep cloning arrays and objects, but it is very easy to forget to do that somewhere, or unintentionally alter an object when you're trying to iterate over it, etc. Immutable.js makes it impossible to make that mistake.

It also provides a number of useful collection types that are not available in plain JS, such as Sets, Maps, OrderedMaps and OrderedSets (and the things that go along with them, like Set intersection), and some lazy-evaluation utilities.


## Avoid snapshot tests

In my last job, we started out using snapshot tests extensively. Pretty soon, we found it more of a headache than a help; every change, some snapshots would change (sometimes large changes, sometimes simply as a result of upgrading a third-party library) and the codechecker (as well as the developer) often wouldn't really know if the change was actually okay, and would just ignore it or briefly skim it for obvious problems. It also didn't tell someone reading the test what exactly was being tested, and consequently, whether a change had broken it.

We found that it was much more useful to test specific things with Enzyme; for example, if your component renders a table, instead of rendering the component and checking the snapshot, render the component as an enzyme wrapper, then check that, e.g. it contains the expected number of rows, columns, correct headers, etc. It's definitely more work than snapshot tests, but also much more useful.


## Redux

I've seen that there has been some discussion of this in Slack, and people expressed skepticism. One of the objections is that it's a lot of boilerplate. That's true, but the benefits it offers are, in my opinion, worth it.

- It makes for a very structured state management system; if you want to know why a specific part of the state changed in a certain way, you know exactly where to look, because there's (typically) only one place it can be changed.
- It makes for a very predictable state; since state can only be changed in reducers, there's no worry that some module off somewhere unknown might add/remove/change a property without you knowing it
- Since there's an exact log of every action that was taken, you could (in principle) maintain a log of actions taken, send it back to the server with, e.g. a bug report and replicate exactly what the user did.

### Downsides

As mentioned, more boilerplate; any time you want to change state, you have to create an action, dispatch it, and have a reducer handle it. This requires you to have access to the store object to dispatch to it. There is a package, `react-redux`, that provides this for React components, via a Higher-Order Component (HOC) that wraps the React component and uses a callback to map from state to props, and another callback to map callback props that dispatch to the store. When compared with the existing mechanism of simply setting an object property, it seems like a headache (although personally, I think it's worth it--that's up for debate though).

Another issue is that it's not easy to handle side effects--that is, do things other than just update state with actions. For example, firing an HTTP request to get or change some data. There are solutions to this, but none of them are great, in my opinion.
- One common solution is using thunks--that is, instead of having actions only be plain objects, you can dispatch a function, and some middleware (code that runs in the Redux dispatch process) runs that and eventually dispatches a plain object). This works, but it means that not every action can be dispatched as just a simple object, which makes reproduction a bit less accurate.
- There's also [Redux Saga](https://redux-saga.js.org/), but if boilerplate is a sticking point, that only makes it worse, and it requires you to learn to deal with generator functions on top of it. I've also found they're not that easy to unit test.