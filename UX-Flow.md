## Purpose
Describe how users interact with the app from login to using core features.

***

## Wireframes
[image]

***

## App Screen Flow
![screen-flow1](https://github.com/user-attachments/assets/5471ad40-2cab-4f19-98a2-53d3c9b99b36)
![screen-flow4](https://github.com/user-attachments/assets/c4b51c03-442a-4602-a25d-c773d3937a9c)
![screen-flow2](https://github.com/user-attachments/assets/bc4026b0-cff5-452a-8cdb-914199e6ae10)
![screen-flow3](https://github.com/user-attachments/assets/54041330-cd77-48e9-8f2d-1a7abde52680)

## Flow
**HomePage**
* Entry point for the app.
* Button: Get Started → Login

**Login**
* Tabs for Sign Up and Log In
* Sign-up fields: email, password, confirm password
 Buttons:
* Sign Up → discoverLayout2
* Log In → discoverLayout2

**Discover & Tracking Flow**
*  _discoverLayout2_
* Sustainability content blocks and engagement CTAs.

* Buttons:
* Start Tracking → tracking
* Learn More (Products) → productPage
* Bottom nav → routes to tracking and profile

*  _tracking_
* Carbon footprint analytics
* Comparison data and visualizations
  Bottom navigation bar for:
* Return to Discover
* Navigation to Profile, Orders

**Product Flow**
* productPage 
* Product details page
  Button:
* Return to Discover → discoverLayout2

**Profile Management Flow**

* _ProfilePage_
* Input fields for users': Name, Address, Birthday
* Button: Complete Profile → discoverLayout2

**ProfileSettings**
* Display user info
*  _Menu options:_
* Subscription → MySubscription
* Orders → order
* About Us, Privacy Policy, Help
* Log Out → Login

**Subscription Flow**
* MySubscription
* Current plan display
*  _Sections:_
* Change Plan
* Shipping Information → updateShipping
* Payment Method → update payment
* updateShipping
* Editable shipping fields
* On save: navigates back to MySubscription

**Order History Flow**
* order
* List of recent orders
* Order details: ID, status, amount
* Return via back navigation to ProfileSettings