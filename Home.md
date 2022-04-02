# Welcome to the Wiki for the Calvin Soda-Pop Project

For many years, people have been tinkering with the "coke" machine in the CS Inner Sanctum (lounge). This vending machine is owned and managed by Abstraction and they are your contact for this project. The latest iteration was built by Darren Rice and Ben DeVries as a senior project in 2021-2022.

## The Stack

The Calvin Soda-Pop project is composed of a Raspberry Pi placed inside the vending machine, a server-less backend using Firebase Firestore, File Storage, and Authentication, and an Angular frontend hosted in the same Firebase project. The Raspberry Pi connects to the vending machine using it's DEX monitoring port with RS-232 logic. This part of the application is located in the [calvin-soda-2021/soda-machine-client repo](https://github.com/calvin-soda-2021/soda-machine-client). Documentation for that system can be found in that repo. The Rasberry Pi interfaces with Firebase using Google's REST API. Documentation for that system can be found in this wiki. Firebase integrates with the frontend using the [angularfire library](https://firebaseopensource.com/projects/angular/angularfire2/). Further information on how this project is set up with Firebase and Angular can be found in this wiki as well.

## Contact

I (Ben) am happy to take questions and aid in further developments on this project. Feel free to reach out through any email on my [GitHub profile](https://github.com/benjdevries) or contact the CS Department for my personal contact information. Happy coding!