# Node.js core API 
- Based on asynchronous event-driven architecture
- When an emitter emits an event, all listeners to that event are called synchronously (the order they were attached)  
- setImmediate() or process.nextTick() for asynch
- eventEmitter.once() will only evoke an listener once
- Interactions with our browser are events
- To use with node require events module, create a new instance of events
- All listeners must share this event to communicate with eachother
- You can <function>.removeListener  or removeAllListeners