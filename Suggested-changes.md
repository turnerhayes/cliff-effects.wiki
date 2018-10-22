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

##