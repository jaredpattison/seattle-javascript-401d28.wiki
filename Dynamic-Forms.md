## Building forms using React
- React offers a stateful, reactive approach to building forms
### Controlled Component
- The form’s structure is similar to those of the usual HTML forms
- Use a callback function to handle form events and then using the container’s state to store the form data
- The callback function is triggered on events, including change of form control values, or on form submission
- The function then pushes the form values into the local state of the component and the data is then said to be controlled by the component
- the value displayed will be the value of this.state.value
### Uncontrolled Component
- The <input> component is responsible for storing its state
- The ref attribute creates a reference to the DOM node accessible and you can pull this value when you need it
- Form data is handled by a React component
## Structuring a Form
- Each component exists as an independent functional unit and an hierarchy of components can be used to represent a specific feature
- You can create custom components for <input>, <textarea>, <select>, etc. and reuse them to compose a FormContainer component
- FormContainer is a container component that renders all of the form elements and handles all of the business logic
- These components receive data and callbacks exclusively as props
## Composing the Dumb Components
- The <Input /> component displays a one-line input field
- The type prop determines whether the input field rendered is of type, text, or number
- title — The value of the title prop will be displayed as a label of that particular field
- name — This is the name attribute for the input
- value — The value (either text or number) that should be displayed inside the input field. You can use this prop to give default value
- placeholder — An optional string that you can pass so that the input field displays a placeholder text
- handleChange — A control function that gets triggered when the input control element's value changes
