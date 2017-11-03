**_Use const & let instead of var_** - ES6 introduced `const` keyword which creates read-only reference to variable (if referring to an object, the object properties can still be reassigned). If you need a value to be changed, use `let`. That [signals that the variable may be reassigned and that it will be only used in the block it's defined in](https://medium.com/@pandeysoni/when-should-use-const-and-let-instead-of-var-in-javascript-ec2c3d7e5ca6), unlike var. These keywords help us get closer to immutability.

**_Immutable.js_** - A [JS library](https://facebook.github.io/immutable-js/) that introduces persistent immutable data structures like `List`, `Stack`, `Map`. Makes it easier for components to subscribe to data changes without overhead.

**_Arrow functions_** - ES6 syntax that is a shorter function expression and does not bind a new `this` to context, making it useful in React for functions in components

**_Typescript_** - brings static typing to JS. Adds some overhead, but can help with some developer errors (passing wrong type of param into a function)

## React & Redux

**_React PureComponent_** - does a [shallow compare](https://60devs.com/pure-component-in-react.html) on state/props changes, and only then triggers a re-render (rather than all the time)

**_Local state is fine_** - not always necessary for everything to pass through complete redux flow. A component can [even have a reducer](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367) in it
