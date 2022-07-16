# Authentication in Gymkhana Application
**Author**: [Saket Patel](https://github.com/samy-33)  
**Reviewers**: [Priyansh Garg](https://github.com/garg3133)  
**Status**: Draft | In Review | **Approved**
***
**Why do we need authentication?**  
We want to restrict access to Gymkhana application to the people of the institute. We will identify them via their official email id.

There are two ways we could go about it:
1. Basic/Token authentication (email and password mechanism)
2. Social authentication (using Google oauth2)

Let's talk about pros and cons of both the methods.
## Basic Authentication
This authentication mechanism allows users to authenticate themselves by using their official mail ID and a password of their choosing. Application will deny authentication if email id is not official.

Users will be shown a form for login and another for signup. Once they sign up, an OTP is sent to their official mail ID, which they need to enter before they are allowed the access to the website. While logging in OTP is not required initially. But later on MultiFactor Authentication can be provided as a feature to make platform more secure for the users.

### Pros
* No extra library to be used `rest_framework.authtoken` can be used for token authentication, after basic authentication.
* Login will be available on the institute's intranet when Internet access goes down.

### Cons
* Introduces complexity in the code as we are taking care of authentication, although we can delegate it to django/rest_framework, some additional mechanisms like sending/verifying OTP while signing user up will need to be taken care of.
* Storing passwords locally on the database.

## Social Authentication
As our mail server is hosted on Google Workspace, we can leverage Google OAuth2 social authentication to sign/log users in. Users will be given an option to SignUp/LogIn using Official Mail ID on the landing page. When users click on that button they'll be redirected to `accounts.google.com` for authentication. Once user signs/logs in on the google, they'll be redirected back to the website with an access-token. This access-token is sent to our API which validates it and exchanges it for a local OAuth token for our API. Clients will then use this new OAuth token to authenticate themselves to the API.

### Pros
* Minimum complexity in the implementation as these mechanisms can be handled by libraries like: [drf-social-oauth](django-rest-framework-social-oauth2),
* Some initial configuration might need to be done on Google Cloud Platform to create `client-id` and `client-secret` for our API.
* One click authentication for the users.

### Cons
* Users won't be able to login/signup when the Internet access in the institute is down.

I am leaning towards having social authentication initially and if need arises we can always provide basic authentication additionally.

## Design for Social Authentication (Deprecated)
~~User interaction with the interface and corresponding processes in backend goes like the following:~~  
~~1. User clicks on `Login using Google` -> Gets redirected to `accounts.google.com` for authentication.~~  
~~2. User authenticates and allows access to information like emailID and public profile -> Gets redirected back to a `redirect_uri` configures with Google.~~  
~~3. UI sends the `access_token` received from Google to the API -> API validates the token internally with Google and generates internal `access_token`~~  
~~3. User receives the internal `access_token` and stores it in the `sessionStorage` to reuse it.~~  
~~4. User is logged in -> Moving forward user needs to send this internal `access_token` with each request to the API.~~  

~~Above is just the high level view of how it is going to be like. We might face some issues while implementation which are hard to estimate at this point.~~  

## Design for Social Authentication (Updated)
We use Google OAuth2 flow to log user in. User journey and API actions that make it work are as follows:
1. User clicks on `SIGN IN` button on the UI.
2. UI redirects the user to Google login page.
3. User uses their `iiitdmj` account to authorize the UI to access its `openid`, `profile` and `email` resources. User will be shown an error if they try to log in using email id that doesn't belong to `iiitdmj` organization.
4. After user successfully signs in to their google account, they are redirected to Gymkhana UI with an `authorization_code`.
5. UI sends the `authorization_code` to the API on `/auth/token`.
6. API validates the `authorization_code` with Google, and exchanges it for an `id_token`.
7. The `id_token` is a JSON Web Token (JWT). This JWT is verified using Google's certificates.
8. The `id_token` is decoded and user information like `email`, `first_name`, `last_name`, `profile_picture` is extracted from it.
9. If user with extracted `email` does not exist, then a new account is created for the user and the other user info extracted from the `id_token` is stored in it.
10. If the user exists
  - If a valid token exists, then it is returned to the user.
  - If a valid token doesn't exist, new token is sent to the user after deleting the expired token if one exists.
11. UI receives the `access_token` along with basic user information that was extracted from the `id_token`.
12. UI uses this token to access protected API routes by sending it into an `Authorization` header.

## Authentication middleware
A middleware would be created to authenticate requests having token in `Authorization` request header. The header value will have `Bearer` as the token prefix.

This middleware will authenticate the requests and add the `user` whom the `token` belongs to to the request. Views can access the authenticated user using `request.user`.

## User Log Off
After user is done using the application, they probably want to log off. We will have an endpoint `auth/token:revoke`. This will delete the token from the db.