# Redux Reducers & Epics

## Ducks
If you're not familiar with redux "ducks" [do some googling](http://lmgtfy.com/?q=redux+ducks).

**TLDR**; _Most_ of the time when I reference a reducer, I also need to reference the action types, action creators, and other redux-things at the same time. So it make little sense to include them in multiple files when you can just use a single file and import them all at once.

For ui-eholdings, the ducks should be located in `/src/redux`.

## Connecting to the app

All of our reducers and epics are added at once when our app's root component is mounted. They are added using the stripes provided `context.addReducer()` and `context.addEpic()`. This is to ensure that all of our initial states and epics are loaded before they are necessarily required (and so able to be accessed anywhere in the app).

1. For a single slice of the app state, put all related action types, action creators, reducers, and epics into a single "duck" file located in `/src/redux`.
   
   **Important:** since this app is a part of a larger ecosystem of apps, we should namespace our actions so other apps can not unintentionally trigger our reducers & epics. The accepted method of namespacing action types is simply prefixing them with `"@@<namespace>/"`. So `"SOME_ACTION"` would become `"@@ui-eholdings/SOME_ACTION"`.

2. From this duck file export your actions, a single reducer (using `combineReducers` if necessary), and a single epic (using `combineEpics` if necessary).
  
   
   
   ```js
   // /src/redux/example.js

   // action types
   const SOME_ACTION = '@@ui-eholdings/SOME_ACTION';
   const SOME_EPIC_ACTION = '@@ui-eholdings/SOME_EPIC_ACTION';

   // action creators
   export const someAction = (payload) => ({ type: SOME_ACTION, payload })

   // reducer
   export const someReducer = handleActions({
     [SOME_EPIC_ACTION]: (state, action) => ({ ...state, ...action.payload })
   });

   // epic
   export const someEpic = (action$) => action$.ofType(SOME_ACTION)
     .map((action) => ({ type: SOME_EPIC_ACTION, payload: action.payload })
   ```

3. In `/src/redux/index.js` import your single reducer and epic and add it along with the other reducers and epics in the app.
   
   ```js
   // /src/redux/index.js

   /* other imports */
   import { someReducer, someEpic } from './example';

   export const reducer = combineReducers({
     /* other reducers */
     someStateSlice: someReducer
   });

   export const epics = combineEpics(
     /* other epics */
     someEpic
   );
   ```

4. `connect` your component to the state using the slice of the eholdings state you defined your reducer as (this is also where you can import action creators to add to `props`).
   
   ```js
   // /src/routes/some-route.js
   import { someAction } from '../../redux/example';

   /* ... */

   export default connect(
     ({ eholdings: { someStateSlice }}) => ({ ...someStateSlice }),
     { someAction }
   );
   ```

## Request Reducers/Epics

There are a few helpers located in `/src/redux/request.js`, these will help create reducer-epic combos that work with API requests. If the reducer/epic you are creating is related to an API request, use these helpers instead of creating your own.

### Request Action Creator

- `createRequestCreator(name, { method })` - Creates an action creator that when dispatched will trigger the named request reducer and request epic (see below).
  - `name` - Required to match the request reducer and epic (required).
  - `method` - Request method: `GET`, `POST`, `PUT`, `DELETE`, etc (default: `"GET"`).

The resulting action creator takes a single `data` argument that the epic uses to not only send with the request, but to optionally generate the request endpoint as well (see epics below). The data is additionally passed to the `serialize` epic option before being sent with the request body or being added as query params.

### Request Reducer

- `createRequestReducer(reducerOptions)` - Creates a reducer who's resulting state resembles that of a promise:
```js
// when a request is made, the state is reset to it's initial value
{
  isPending: false,  // when the request is made, this becomes `true`
  isResolved: false, // when the request is resolved, this becomes `true`
  isRejected: false, // when the request is rejected, this becomes `true`
  content: {},       // when the request is resolved, this becomes the payload
  error: null        // when the request is rejected, this becomes the resulting error
}
```

#### Reducer Options

- `name` - The name of this reducer (required).

   The name of the reducer needs to match the name used in `createRequestCreator` and `createRequestEpic` to associate the action creator and epic related to this specific request reducer.

- `initialContent` - Initial `content` property (default: `null`).

   This property is used not only as the initial value for `content` , but also when resetting the promise-like state when a new request is made. It should be provided to prevent accidental type errors when working with the resulting state before and during a request. For example, `request.content.map(...)` would error given a value that does not implement `.map()` before the first and during any request for this resource.

- `initialState` - Additional initial state properties (default: `{}`).

   If you need additional initial state properties, define them here. 

   _Note: `initialContent` should still be used for setting the `content` property, as it is used when resetting the promise-like state while making a new request for this resource._

- `handleActions` - Handlers to pass to redux-action's `handleActions` (default: `{}`).

   When request-related action handlers are defined in `handleActions`, they act as _middleware_ to the original action handler defined within the `createRequestReducer` helper. This is so the promise-like properties defined above remain consistent with what's to be expected. The request specific action types are `REQUEST_MAKE`, `REQUEST_RESOLVE`, and `REQUEST_REJECT`; they may be imported from `/src/redux/request.js` along with the helpers.

  For example: 

  ```js
  // request reducer options
  handleActions: {
    [REQUEST_MAKE]: (state, action) => ({ ...state, query: action.data })
  }

  // resulting state after the action is dispatched
  {
    isPending: true,
    isResolved: false,
    isRejected: false,
    content: [], // or whatever `initialContent` was
    error: null,
    query: { q: 'search' } // data dispatched with REQUEST_MAKE
  }
  ```

- `handleRequests` - Handlers to associate with other request actions (default: `{}`).

   The keys of this object should be the names of other request action creators or request epics. **Important:** all related actions for the named request will come through here, so be sure to check that `action.type` is one of `REQUEST_MAKE`, `REQUEST_RESOLVE`, or `REQUEST_REJECT` depending on which action you are responding to.

   _Note: the handler itself can be a reducer / action handler created with redux-action's `handleActions` helper_

   For example:

   ```js
   // request reducer options
   handleRequests: {
     // will call this handler when an action from a `resource-toggle-selected` request is dispatched
     'resource-toggle-selected': handleActions({
       [REQUEST_RESOLVE]: (state, action) => ({
         ...state,
         content: {
           ...state.content,
           isSelected: !state.content.isSelected
         }
       })
     })
   }
   ```

### Request Epic

- `createRequestEpic(epicOptions)` - Creates a request epic who performs the actual requests triggered by dispatching a request action. Additionally dispatches RESOLVE and REJECT actions for the named reducer.

#### Epic Options

- `name` - The name of this epic (required).

   The name of the epic needs to match the name used in `createRequestCreator` and `createRequestReducer` to associate the action creator and reducer related to this specific request epic.

- `endpoint` - The okapi endpoint used to make the request (default: `''`).

   When a function is provided, the signature is `endpoint(action.data, actionCreator.options)`. See `createRequestCreator` for details about dispatching the action. The string or resulting string will be combined with `okapi.url` to become the final request URL.

- `defaultParams` - If this request requires query params, provide defaults here (default: `false`).

   When `false`, no query params will be appended to `GET` or `DELETE` requests. When given an object, default params will be combined with `action.data` before being appended to the request URL.

- `deserialize` - Transforms data received from the response before it is dispatched (default: `_.indentity`)

   e.g. `deserialize: (payload) => payload && payload.packagesList || []`

- `serialize` - Transforms data dispatched from the action before the request is sent (default: `_.indentity`)

   e.g. `serialize: ({ isSelected, ...disregard }) => ({ isSelected })`

### Using The Request Helpers Together

```js
// resource actions
const getResource = createRequestCreator('resource');
const newResource = createRequestCreator('resource', { method: 'POST' });

// resource reducer
const saveResourceReducer = createRequestReducer({ 
  name: 'resource', 
  initialContent: {}
});

// resource epic
const saveResourceEpic = createRequestEpic({ 
  name: 'resource',
  endpoint: ({ id }) => `eholdings/resources/${id}`,
  deserialize: (payload) => payload.resource
});

// trigger a GET request
store.dispatch(getResource({ id: '1' });
//=> Action: { type: REQUEST_MAKE, name: 'resource', data: { id: '1' }}
//=> Reducer: { isPending: true, content: {}, ... }
//=> Epic Request: GET; https://okapi.frontside.io/eholdings/resources/1
//=> Epic Response: 200; { resource: { ... } }
//=> Action: { type: REQUEST_RESOLVE, name: 'resource', payload: resource }
//=> Reducer: { isPending: false, isResolved: true, content: action.payload }

// trigger a POST request
store.dispatch(newResource({ id: '1', /* ... */ });
//=> Action: { type: REQUEST_MAKE, name: 'resource', data: { id: '1', ... }}
//=> Reducer: { isPending: true, content: {}, ... }
//=> Epic Request: POST; https://okapi.frontside.io/eholdings/resources/1; { id: 1, ... }
//=> Epic Response: 500; { message: "An error occurred" }
//=> Action: { type: REQUEST_REJECT, name: 'resource', error: { message } }
//=> Reducer: { isPending: false, isRejected: true, error: action.error }
```