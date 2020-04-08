Many applications require authentication, for future projects we have chosen AWS Cognito to provide this ability. Gateway has a branch to provide scaffolding to implement Cognito authentication.

## Setup

To setup Cognito authentication you need to use the `aws-amplify` library. This provides manythings, one being an `Auth` tool-set to interact with Cognito. Before you can start doing any interactions with Cognito you need to setup `Amplify`.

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