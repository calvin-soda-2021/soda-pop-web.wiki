This guide will explain step by step how to build a Firebase project in the context of Calvin Soda-Pop, should it every be necessary to start from scratch. This guide may also be useful to anyone building a similar project who wants to use this stack.

# Creating the Project

The first step to starting any Firebase project is... well... to create a project in Firebase. First, go to the [Firebase console](https://console.firebase.google.com) and sign in with a Google account. We used our Calvin Google accounts for this project to facilitate adding users to the project, but any Google account will work. Once you are signed in, click `Add project` (or `Create a project` if this is your first project).

![image](https://user-images.githubusercontent.com/55499121/161825364-dcda91eb-ec6f-4466-9cf2-7731b93f592c.png)

Then, follow the steps to name and create your project. You can choose whether or not to include Google Analytics depending on if this is a feature you want to include in your project. Once your project is complete, click to button to go to your project and you will end up on the main Firebase landing page.

# Navigating Firebase

Firebase projects are made up of multiple apps that can access one or more of your Firebase components. Apps are software packages you build that use Firebase as their backend. For Calvin Soda-Pop, the Angular web app is registered as a Firebase app but the client on the Rasberry Pi is not. The Raspberry Pi accesses Firebase through Google's REST API which we will discuss later. On the left side of this screen you can see the many services Firebase lets you add to a project, for example: Firestore, Realtime Database, Functions, Crashlytics, A/B Testing, Remote Configuration, etc. Firebase is a full service application management platform that we really only scratch the surface of with Calvin Soda-Pop. Feel free to click around to the different services, they each have a video explaining what they can be used for.

![image](https://user-images.githubusercontent.com/55499121/161827756-c7ad350e-50f8-4ab4-8d69-a180892e8bac.png)

## What we use

Calvin Soda-Pop uses 3 key features of Firebase. Our database is stored in Firestore, our admin accounts are managed with Authentication, and our frontend is hosted with Hosting. Future work for this project could include adding Analytics to track who is visiting the site or adding Cloud Functions to do some computation on the backend instead of the frontend.

# Creating the App

To create an app for the web frontend, click the `</>` icon to start an app for web.

![image](https://user-images.githubusercontent.com/55499121/161828460-9a8bc2b4-a42b-4e12-8f32-7f70cac78707.png)

Name the app something descriptive and check the box to set up Firebase Hosting if you are planning on using Firebase to host your frontend (might as well, right?) Don't worry, you can always add Hosting later if you're not sure. If you are starting your own frontend, follow the steps to install the Firebase SDK. If you are using the one from this repo, we'll cover those steps when we go over setting up the Angular project.

# Setting up the Service Account

Alright, here is where things get interesting and things start to feel a little hacky. The client running on the Raspberry Pi talks to Firebase using Google's REST API. If you are unfamiliar with REST API's, its basically just a way to access information on a server at various URL endpoints using HTTP methods. More on that later. To access the database with the REST API, we need to create a service account that has access to the project and can access data on our behalf. We don't want just anyone being able to mess with our data!

To create the service account, follow [these instructions](https://developers.google.com/identity/protocols/oauth2/service-account) from Google's documentation. When creating the service account, be sure to add the `Cloud Datastore User` role so that the account will have read/write access to your Firestore database.

![image](https://user-images.githubusercontent.com/55499121/161832627-f2879ba0-09b5-4e2d-9003-5116a9067207.png)

# Work in progress... To be continued...

