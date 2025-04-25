## Purpose

To provide a clear picture of how the app is structured and how different components interact.

**Architecture Diagram**

![architectureDia-sketch](https://github.com/user-attachments/assets/97ea9a16-79b5-48cc-ba0a-174ecd6cb1fa)

***

## Frontend Architecture

* Built using FlutterFlow with Dart/Flutter as the underlying language.
* Pages: HomePage, Discover, Cart, MySubscription, Settings, Orders, Product Page, Tracking, PaymentInfo, Update Shipping 
* State management through FlutterFlow state logic
* Navigation: Tabbed interface + stack-based routing for deep links

***

## Backend Architecture

* Firebase Firestore for real-time data storage
* Shopify Authentication with OAuth
* Firebase Cloud Functions for background processing (e.g., carbon calculation)
* Shopify API used for login, new user sign up, purchases, product metadata, and orders