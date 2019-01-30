## Redux
- Redux is a predictable state container for JavaScript apps
- It helps you write applications that behave consistently
## 1. Single source of truth: One application State Object managed by One Store
- The state is stored in an object tree within a single Redux store
- Like setState - action ->
## 2. The only way to change the state is to emit an action, a descriptive object
- State is read-only
- The only way to change the state is to emit an action
## 3. To specify how the state tree is transformed by actions you write pure reducers
- Actions must be dispatched to the reducers to get new state
## Reducers 
- A pure function that takes the previous state and an action, and returns the next state
## Pure fuctions
- A function that produces no side effects; given the same input, returns the same output
- Usually consists of initial state and switch statements to handle each action
