## Purpose
This section outlines the structure of the Firestore collections used in the Nadatrace App. The schemas are represented using JSON Schema format and describe the required structure, types, and validation rules for each document in the database.


***
**Collection _users_**

* Purpose: This collection contains the documents that represent the user information for their account. Each document represents a single user.
* Document ID: This is the uid generated automatically to represent this document.
* Document structure: Each document in the Users collection represents an individual user and contains fields that describe their profile and interactions in the app. A user document is structured as follows:

{
  "created_time": "October 24, 2024 at 2:59:45 PM UTC-4",  
  "display_name": "example name", 
  "email": "example@gmail.com",  
  "photo_url": "image path", 
  "recommendation_rating": 7,  
  "satisfaction_rating": 5, 
  "uid": "example UID" 
}


