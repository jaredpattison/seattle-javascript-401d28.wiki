## `setState()`
- The ONLY way to update state
- Pass object containing partOfStateToUpdate: newValue
## Reconciliation
- setState() is the trigger for React to create a new tree containing the changed components with the updated state
- Only the parts of the DOM that were updated are changed
* * We have a search component that displays a search term
* * That search term is currently empty
* * The user submits a search term
* * That term is captured and stored by setState as a value
* * Reconciliation takes place and React notices the change in value
* * React instructs the search component to update the value and the search term is merged in
## Passing a function to `setState()`
- If the data being copied from the source to the target all have same keys the last object wins
- Avoid this by passing a function => to `setState()`
- `handleIncrement = () => {`  
  `this.setState((prevState) => ({ count: prevState.count + 1 }))`  
  `this.setState((prevState) => ({ count: prevState.count + 1 }))`  
  `this.setState((prevState) => ({ count: prevState.count + 1 }))}`
## Previous State 
- this.state does not get updated until the component has been re-rendered
- setState() is asynch, and not to be trusted 
- Use an updater to access the current state for immediate use
- `changeCount = () => {
  this.setState((prevState) => {
    return { count: prevState.count - 1}
  })
}`





