Many applications require authentication, for future projects we have chosen AWS Cognito to provide this ability. Gateway has a branch to provide scaffolding to implement Cognito authentication.

## Setup

To setup Cognito authentication you need to use the [aws-amplify](https://github.com/aws-amplify/amplify-js) library. This provides manythings, one being an `Auth` tool-set to interact with Cognito. Before you can start doing any interactions with Cognito you need to setup `Amplify`.

### src/index.js

Gateway setups Amplify using two environment variables

- `REACT_APP_USER_POOL_ID` - this is the User Pool ID from Cognito
- `REACT_APP_USER_POOL_WEB_CLIENT_ID` - the User Pool web client ID

```js
Amplify.configure({
    Auth: {
        authenticationFlowType: 'USER_SRP_AUTH',
        userPoolId: process.env.REACT_APP_USER_POOL_ID,
        userPoolWebClientId: process.env.REACT_APP_USER_POOL_WEB_CLIENT_ID,
        region: 'us-east-1',
        mandatorySignin: false
    }
});
```

#### AuthProvider

To utilize the stored session information from Cognito, the application implements a [React Context Provider](https://reactjs.org/docs/context.html). The details of the context provider are covered in the AuthContext documentation. Gateway adds the context provider to the application by wrapping `App`, and passing a new `AppWrapper` component to `ReactDOM.render`, this also implements a [React-Router](https://reacttraining.com/react-router/) `Router` component.

```js
const AppWrapper = () => (
    <Router>
        <AuthProvider>
            <App />
        </AuthProvider>
    </Router>
);

ReactDOM.render(<AppWrapper />, document.getElementById('root'));
```

## Pages

There are a number of pages in `src/pages/auth/` that help support and provide interfaces for the Cognito authentication flow.

### SignIn.jsx

This page provides `email` and `password` inputs, for authenticating against Cognito. After authentication there are multiple possible next-steps taken.

- Authentication was successful, this will take action based on the value of `user.challengeName`.
	- `SMS_MFA` or `SOFTWARE_TOKEN_MFA` - This can be used to trigger the flow for collecting a MFA token from the user.
	- 