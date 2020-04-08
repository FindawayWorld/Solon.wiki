Many applications require authentication, for future projects we have chosen AWS Cognito to provide this ability. Gateway has a branch to provide scaffolding to implement Cognito authentication.

## Setup

To setup Cognito authentication you need to use the [aws-amplify](https://github.com/aws-amplify/amplify-js) library. This provides manythings, one being an `Auth` tool-set to interact with Cognito. Before you can start doing any interactions with Cognito you need to setup `Amplify`.

### src/index.js

Gateway setups Amplify using two environment variables

-   `REACT_APP_USER_POOL_ID` - this is the User Pool ID from Cognito
-   `REACT_APP_USER_POOL_WEB_CLIENT_ID` - the User Pool web client ID

```js
Amplify.configure({
    Auth: {
        authenticationFlowType: 'USER_SRP_AUTH',
        userPoolId: process.env.REACT_APP_USER_POOL_ID,
        userPoolWebClientId: process.env.REACT_APP_USER_POOL_WEB_CLIENT_ID,
        region: 'us-east-1',
        mandatorySignin: false,
    },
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

-   Authentication was **successful**, take action based on the value of `user.challengeName`.
    -   `SMS_MFA` or `SOFTWARE_TOKEN_MFA` - This can be used to trigger the flow for collecting a MFA token from the user.
    -   `NEW_PASSWORD_REQUIRED` - Add the `user` info to the `AuthContext` and redirect to `/new-password-required`, so the user can setup a new password.
    -   `MFA_SETUP` - This can be used to trigger the flow for setting up MFA.
    -   **default** - The `user` info is added to the `AuthContext` and redirect to `/`.
-   Authentication was **unsuccessful**, take action based on `error.code`.
    -   `UserNotConfirmedException` - The user did not confirm their account when signing up. Use this exception to send a new code and display the confirmation code entry experience.
    -   `PasswordResetRequiredException` - The password was reset by an admin in Cognito. Display a message to the user, "Your password has been reset by an administrator. You should have received an email with a password reset code.".
    -   `NotAuthorizedException` - The password provided was incorrect, highlight the "password" input and display the message from `error.message`.
    -   `UserNotFoundException` - The username/email provided does not exist in the Cognito user pool. Highlight the "email" field and display the message from `error.message`.
    -   **default** - Display `error.message`.

### Register.jsx

This page provides fields to register a user base on the user pool attributes required to sign-up. After registration there are multiple possible next-steps taken.

-   Registration was **successful**
    -   User will be redirected to the login screen.
-   Registration was **unsuccessful**
    -   Display message from `error.message`.

### NewPasswordRequired.jsx

This page allows the user to setup a new password after authentication.

-   Set password was **successful**
    -   Display `<ChangePasswordConfirm>` with link to sign-in page.
-   Set password was **unsuccessful**
    -   Display message from `error.message`

### ForgotPasswordVerification.jsx

This page allows the user to setup a new password after requesting a "Forgot Password" code. The user will be required to enter their "code", email address, and new password.

-   Set password was **successful**
    -   Display `<ChangePasswordConfirm>` with link to sign-in page.
-   Set password was **unsuccessful**, take action based on `error.code`
    -   `CodeMismatchException` or `ExpiredCodeException` - Highlight the "code" input and display the message from `error.message`.
    -   `InvalidPasswordException` - Highlight the "password" input and display the message from `error.message`.
    -   **default** - Display the message from `error.message`.

### ForgotPassword.jsx

This page allows the user to request a "forgot password" code.

-   Request **successful**
    -   Display a message that the email was sent, and provide a link to `/forgot-password-verification`.
-   Request **unsuccessful**
    -   Display message from `error.message`.
