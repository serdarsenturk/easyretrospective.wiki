# Authentication tool decision

## Status
In Progress

## Context
Members need a membership system to use the features of the application. This requires authentication. The authentication process needs to be done quickly and securely, and it is also very important for the progress of the project to be more efficient in terms of implementation, to work in harmony with other libraries and not to cause performance loss. The most used Google Firebase Auth libraries for developers and Auth0 are the two best options to use in the web application I'm developing. These services will be evaluated in terms of suitability for the project and performance, and the most appropriate one will be selected.
## Options

**Firebase Authenticator**

Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to your app. It supports authentication using passwords, phone numbers, popular federated identity providers like Google, Facebook and Twitter, and more.

**Pros**:

1. Easy to integrate and manage
2. Integration with 0auth provides
3. Completely free
4. Native app and web integrations
5. Firebase Auth has very powerful integrations with the Develop products like Cloud Firestore, Realtime Database, and Cloud Storage. These products are all secured with declarative security rules, which require Firebase Authentication to add granular per-user security.
6. Firebase Auth has already done a lot of the hard work for you in building out secure user storage, email/phone verification flows, etc.

**Cons**:
1. The big con is losing control.  However you can regain most of the control by using the Firebase Admin SDKs to do either custom authentication or to add custom claims to your Firebase Auth users.

```
1. Next-firebase-auth - Library
If your app only uses static pages or doesn't need the Firebase user for SSR, use the Firebase JS SDK directly to load the user on the client side.

Pros:
* It's simpler and removes this package as a dependency.
* Cons:
* You will not have access to the Firebase user when you use getServerSideProps

If your app needs the Firebase user for SSR (but does not need the ID token server-side), you could consider one of these approaches:

1.On the client, set a JavaScript cookie with the Firebase user information once the Firebase JS SDK loads.
Pros:
* You won't need login/logout API endpoints. You can structure the authed user data however you'd like.
Cons:
* The cookie will be unsigned and accessible to other JavaScript, making this approach less secure. You won't always have access to the Firebase ID token server-side, so you won't be able to access other Firebase services. (Note that you can set the ID token in the cookie, but it will expire after an hour and be invalid for future server-side-rendered pages.)

2.Use Firebase's session cookies.
Pros: 
* It removes this package as a dependency.
Cons: 
* You won't have access to the Firebase ID token server-side, so you won't be able to access other Firebase services. You'll need to implement logic for verifying the session and managing session state.

2. Firebase-ui-Library
Pros:
* FirebaseUI is an open-source JavaScript library for Web that provides simple, customizable UI bindings on top of Firebase SDKs to eliminate boilerplate code and promote best practices.
* FirebaseUI Auth provides a drop-in auth solution that handles the UI flows for signing in users with email addresses and passwords, phone numbers, Identity Provider Sign In including Google, Facebook, GitHub, Twitter, Apple, Microsoft, Yahoo, OpenID Connect (OIDC) providers and SAML providers. It is built on top of
* The FirebaseUI component implements best practices for authentication on mobile devices and websites, helping to sign-in and sign-up conversion for your app. It also handles cases like account recovery and account linking that can be security sensitive and error-prone to handle.
* FirebaseUI fully supports all recent browsers. Signing in with federated providers (Google, Facebook, Twitter, GitHub, Apple, Microsoft, Yahoo, OIDC, SAML) is also supported in Cordova/Ionic environments. Additional non-browser environments(React Native...) or Chrome extensions will be added once the underlying Firebase core SDK supports them in a way that is compatible with FirebaseUI.

3. React-firebase-ui - Library
Pros:
* FirebaseUI React Components provides React Wrappers on top of the Firebase UI Web library and notably Firebase UI Auth.
* FirebaseUI Auth provides a drop-in auth solution that handles the UI flows for signing in users with email addresses and passwords, and Identity Provider Sign In using Google, Facebook and others. It is built on top of Firebase Auth.

Cons:
* FirebaseUI React cannot be rendered server-side because the underlying, wrapped library (FirebaseUI) does not work server-side.

```

**Auth0**

Auth0 is a secure and universal service which ensures authentication and authorization functionality. It works on the basis of tokens we’ve talked about and uses different identity providers. It fits a number of platforms including social networks. So, the system is perfect if you need to add social authentication to apps.

**Pros**:
* User management
* SMS support
* Single Sign On
* UI options
* Brute force protection
* Role-based permissions
* Password-less authentication
* Security

**Cons**:
* Depending on your usage and essential features, it can be somewhat expensive. I do feel that this high level of cost is justified for what you get, but it's not the cheapest solution.

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?