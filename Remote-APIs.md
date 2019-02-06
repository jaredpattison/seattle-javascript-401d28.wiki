## Asynch API
- Dispatch three actions that will be processed by the reducers synchonously
  - Request began - `isFetching` state toggle - UI will show spinner
  - Request completed successfully - merge new data into state - reset `isFetching` - UI will hide the spinner and display fetched data
  - Failed - reset `isFetching` - reducers may store error data for UI to display
- Requests for data by the user should be separate from API requests since API requests my be desired independently of user actions - refresh stale data or prefetch 
- Dispatch `RECEIVE_POSTS` when network request comes through
###  Handling Actions
  - Extract `posts(state, action)` that manages the state of a specific post list, following reducer composition
###  Async Acction Creators
- Thunk Middleware lets an action creator return a function instead of an action object - the action creator becomes a thunk
- import fetch from 'cross-fetch'
- import 'babel-polyfill'