# POC Documentation


## Overview:

Purpose of this documentation is to give a clear details of how the React Application will work for our Cross Trade Application and the flow of development and best practices.

## Contents:

1. React version.
2. Configurations.
3. Redux best practices
4. Redux with Redux Observable middleware
5. Type Script (Optional)
6. Web Pack usage
7. Demo Details.


### 1. React Version:
Currently the latest React 16 is configured in our package.json and we can use the latest features of React like React Hooks.

### 2. Configurations:
In the current configurations we have type script, linting and babel (used for transpiling to ES 5). Other than this our current configurations include ECMA 6.0 configurations so we can use all the features of ECMA 6.0 in our POC.Other than this we have a Bootstrap UI which is configured for UI development, But we can add more UI stuff as needed.In Configurations, We also have enzymes and jest configuration but our UI Unit tests.

### 3. Redux best practices:
Currently Redux and React Redux are with latest versions configured in our package.json and following below is the best practices to follow Redux in our application

**Define Actions in Constants:**
All the actions should be defined in a constant file – right now all the actions are in one constants file but that can be in separate as well if you want.

**Define separate action methods:**
all the actions related to the UI should be defined in separate tsx or js file and try to use bind action creator (from redux) so we can easily dispatch our actions using the props of the UI.

**Define separate reducers:**
We should have a separate reducers related to separate UI and maintain the initial state at the reducer level. Initial State can be maintained manually of you can make initial rest call, get it from properties or get it from the wrapping html page etc etc. – It depends on the requirements


### 4. Redux with Redux Observable middleware:
Currently Redux Observable middleware is configured to use ReactiveX JS streams. I have used some epics with some of the core features of ReactiveX JS – There is an auth-epic.tsx which is using rxjs operators which are following below.

**Redux Observable:**
I am using redux observable as middleware which is configured in our store and that file is located under src/store/configureStore.tsx and following below is the configuration.
Epic.These are the special functions which take the stream of actions and return the action or stream of actions out.
Stream is the sequence of events overtime

### configursStore.tsx

         export default function configureStore(): any {
         const observableMiddleware = createEpicMiddleware();
         const store = createStore(rootReducer, composeWithDevTools(applyMiddleware(thunk,observableMiddleware)));
         observableMiddleware.run(rootEpic);
         return store; 
        }

you can see I am using createEpicMiddleware and passing a rootEpic – 
That rootEpic combines all of our application epics and provide it to our store.

Following below is the example of an epic in our rootEpic.tsx file.

### rootEpic.tsx:

	import { combineEpics } from 'redux-observable';
	import { authEpic } from './auth/auth-epic';

	const rootEpic = combineEpics(authEpic);
	export {rootEpic}

Here is an example of how I am combining the epic here – We can have more epics of our application and combine 	them all together 

### authEpic.tsx

	
	import * as constants from '../../util/constants'
	import * as authActions from '../../actions/auth/auth-actions'
	import { of, merge } from 'rxjs'
	import { mergeMap, delay } from 'rxjs/operators'
	import { ofType } from 'redux-observable'


	const authEpic = (action$): any =>  action$.pipe(
	  ofType(constants.AUTH_PERMISSION_REQUEST),
	  mergeMap(( action:any ): any => {
	    let response = {
	      showUser: false,
	      showAdmin: false,
	      showOptional: false,
	      isError: false,
	    };


    	switch(action.request.role.value){
      	case 'User':
        	response.showUser = true;
        	break;
      	case 'Admin':
        	response.showAdmin = true;
        	break;
      	case 'Guest':
        	response.showOptional = true;
        	break;
      	default:
      	response.isError = true;
    	}

 	   let actions = [];
	    if(response.isError){
	      let errorMessage = {
	        message: 'Cannot validate the user'
	      }

	      actions.push(of(authActions.authRequestFailed(errorMessage)));
	      actions.push(of(authActions.hideAuthRequestIndicator()).pipe(delay(1000)));
	      return merge(...actions);
	    }else{
	        actions.push(of(authActions.showAuthRequestIndicator("Success...")));
	        actions.push(of(authActions.hideAuthRequestIndicator()).pipe(delay(3000)));
	        actions.push(of(authActions.authRequestSuccess(response)).pipe(delay(2000)));

	        return merge(...actions);
	    }
	  })
	);
        export { authEpic }

In the above POC you can see that I am using number of operators which are available and related to ReactiveX JS as well. Following below are the details of these operators.

### ofType
This operator is essentially related to Redux-Observable and that one is used for filtering the actions dispatch from UI – If this action is listened in Reducer then it will first go to Reducer and then get listened here

### pipe
As you can see I have used pipe – Pipe is a new Operator in RXJS 6.0 which basically combine multiple operators together and produces a result on the basis of their operations – In other works, Instead of chaining operators like we were doing before using Observable – We can now use pipe and use separate operators.

### Of
This operator is a short form of Observable.of() - That operator converts any object or value into an observable or you can say emittable value through that Observable.

