## Combining React with Socket.io
- The server will stream data down to the client as it becomes available
- Websockets are long running duplex channels between the client and server
- The server will handle a connection of a client, so that you can publish (emit) events to that client
## Using the events in a React component
- api.js on the client side will export a function that you can call to subscribe to timer events
- Use this function in your React component to render the timer value every time the server emits it
- Call the `subscribetoTimer` function that you get from the api file
- Every time that you get an event, just set a value called timestamp on state using the value that came through from the server
