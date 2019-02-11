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
- 
