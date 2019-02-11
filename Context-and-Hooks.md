##  Context
- Provides a way to pass data through the component tree without having to pass props down manually at every level
### When
- Share global data for a tree of components
  - Current authenticated user 
  - Style theme
- Component composition may be simpler in some situations
### React.createContext
- `const MyContext = React.createContext(defaultValue);`
### Context.Provider
- `<MyContext.Provider value={/* some value */}>`
### Class.contextType
- `let value = this.context;`
- You consume the nearest current value of that Context type using this.context
### Context.Consumer
- `<MyContext.Consumer>
  {value => /* render something based on the context value */}
</MyContext.Consumer>`
- Lets you subscribe to a context within a function component
### Updating Context from a Nested Component
-  Update the context from a component that is nested somewhere deeply in the component tree
- `export const ThemeContext = React.createContext({
  theme: themes.dark,
  toggleTheme: () => {},
});`
- `    <ThemeContext.Consumer>
      {({theme, toggleTheme}) => (
        <button
          onClick={toggleTheme}
          style={{backgroundColor: theme.background}}>
          Toggle Theme
        </button>
      )}
    </ThemeContext.Consumer>`
## State Hook
- Hooks are functions that let you “hook into” React state and lifecycle features from function components
-  Hooks don’t work inside classes — they let you use React without classes
- React provides a few built-in Hooks like useState
- You can also create your own Hooks to reuse stateful behavior between different components
- Only call Hooks at the top level - Don’t call Hooks inside loops, conditions, or nested functions
- Only call Hooks from React function components - Don’t call Hooks from regular JavaScript functions
