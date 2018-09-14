**Name:** Nikitha Pateel

**Team:** 3-2

**Objective**: The main aim of this tutorial is to develop an android application using API in Android studio platform. This application has a login page. Once the login is successful it redirects to the Translator page where the input text is translated into the selected language.

**Input Parameters:** Any text

**Output:** Translated text into the language selected from dropdown.

### Overview:

![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/loginxml.PNG)

This is the Loginxml page where code for username(text filed),passwords(text field) and sign in button is written.The Layout of the Login page is designed here.

![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Login.PNG)

This is the Login Page where credentials are validated.Code for validations is written in java.

![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/translatexml.PNG)

This is the tranlatexml page.This is the layout after login. A text filed to enter the text to be translated. Spinner is used to create a drop down to select the required code.

![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Stringxml.PNG)

Here is the stringxml page where the values for drop down field are taken into an array and binded to spinner.

![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Translate.PNG)

This is the translate.java page where the value from the spinner are converted into string. Used Tokenizer to get the language code.This language code and text entered into text filed will be sent to and API and the converted translated code will be the output. On click on sign out the page will be redirected to the login page.

### Login Page:
![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/credentials.jpg)

### Translate page:
![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Translate.jpg)

### Out put 1:
![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Output2.jpg)

### Out put 2:
![](https://github.com/NikithaPateel/CS5551_ICP_TEAM_3-2/blob/master/TranslateApp/Output1.jpg)

Question 1 -Differences between Linear, Framed, Relative & Constrained layouts

**Frame Layout:** This is designed to block out an area on the screen to display a single item.

**Linear Layout:** A layout that arranges its children in a single column or a single row.

**Relative Layout:** This layout is a view group that displays child views in relative positions.

**Table Layout:** A layout that arranges its children into rows and columns.

Question 2- Implicit and Explicit Intent

**Implicit Intents** are used when you have an idea of what you want to do, but you do not know which component should be launched. Or if you want to give the user an option to choose between a list of components to use. If these Intents are send to the Android system it searches for all components which are registered for the specific action and the data type. If only one component is found, Android starts the component directly.

**Explicit Intents** are used to call a specific component. When you know which component you want to launch and you do not want to give the user free control over which component to use.

Question 3- Do the android apps have main()

In case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.


