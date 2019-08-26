This project contains multiple folders and files. The important ones are:

## 1. \_tests\_ folder
This folder contains the file for this project's Unit tests. 

## 2. android folder
This folder was created by default, it contains the android build for this project.

## 3. ios folder
This folder was created by default, it contains the iOS build for this project. This project is using pod; the information for the pods used can be found inside the Podfile

## 4. source folder
Contains all the item used for this project. This folder contains 5 different sub-folder

**i. animation** - contains the lottie animation file used in the project. 

**ii. component** - contains the scripts for components that can be used in multiple screens. The purpose is to reduce code redundancy within the project as well as higher code readability.

**iii. helper** - contains all the helper classes. This are classes that serves as a utility by the screens and components.

**iv. image** - Contains all the images used in the app

**v. screen** - contains all the screens within the app. Each class is a screen, containing the code for UI layout and logic for the screen.

**vi. style** - Contains the styles for screen and component layout (width, height, font style, colour, etc.)

## 5. gitignore
The file that contains information on what should be uploaded and watch by git

## 6. App.js
The starting point of the app. Contains the app's StackNavigator which contains all the screens.

## 7. package.json
Contains the list of packages/ modules that the project uses. You can also see the version of each of this module inside this file.