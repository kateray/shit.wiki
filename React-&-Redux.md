_What is React?_
* JavaScript library made by Facebook
* Handles view layer & DOM manipulation
* Idea is to build user interfaces out of components
* Components each have internal state, & can pass ‘props’ to each other

_What is Redux?_
* Basically a pattern for managing state
* Strict unidirectional data flow
* Goal is to make state mutations more predictable
* You can use redux without react and vice-versa, but they make each other much nicer

## Components
### Presentational components
* dumb views that reflect state
### Container components
* Hooked up to the global state via `mapStateToProps`
* Usually hooked up to the actions via `mapDispatchToProps`

## Actions
* Send data from your application to your store
* Properties:
  * _type (required)_ - says what kind of action is being performed
  * _data (not required)_ - whatever data the reducer needs to figure out the new state

## Reducers
* Store all app state - single source of truth for app
* Read-only
* Pure functions (no side-effects, just return one value)
