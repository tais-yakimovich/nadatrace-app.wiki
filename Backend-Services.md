## Authentication

* Shopify OAuth for user login and ID
* Firebase Authentication for session handling and Firestore access control

***

## Cloud Functions

[cloud functions code examples with descriptions]

***

## Database Security

* Firestore rules restrict access by userId
* Only authenticated users can read/write their own data

***

## Metrics/Analytics

* Firebase Analytics tracks usage behavior: daily active users, time from last Login, NPS survey results
* Google Analytics tracs: 

***

## Remote Configuration for A/B testing

### Purpose of Remote Config in Nadatrace:
Remote Config allows dynamic control of app behavior and appearance without requiring users to download an app update.
In Nadatrace, we use Remote Config to perform A/B testing on the Discover Page Layout, aiming to identify which version offers better user engagement and satisfaction.

### Remote Config allows:
* Instantly update the app's UI/UX based on user needs or business strategies.
* Perform controlled A/B tests to scientifically determine which designs or features perform better.
* Target different groups of users with different experiences dynamically.
* Improve critical app metrics (e.g., session duration, sign-in success rate) based on data rather than assumptions.

### Remote Config Set Up in Flutter Flow:

![remore config](https://github.com/user-attachments/assets/69f08ca7-069d-462d-ab69-5286604885a8)

* Enable Remote Config: Activated.
>  Parameter Set:
> * Name: discoverPageLayout
> * Type: Boolean
> * Default Value: false
> * Condition: 1 condition controlling which layout is shown.

### Behavior:
* If discoverPageLayout = true: show alternative Discover Page Layout after sign-in.
* If discoverPageLayout = false: show original Discover Page Layout after login.

## A/B Testing Stucture:
Group | Condition | Layout Shown
-- | -- | --
A | False (default) | Original Discover Page Layout
B | True (alternate) | New Discover Page Layout





