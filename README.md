## Name : Karan Verma

## Roll Number : 23EACAD058

## Experiment Title : Activity & Navigation (Login Module)

## Aim :

To understand widget navigation and create a login module using Flutter

---

## Procedure

* Install Flutter SDK

  * Download and install the Flutter SDK from the official website and set up environment variables.

* Install Android Studio

  * Install Android Studio and configure it with the Flutter and Dart plugins.

* Create a New Flutter Project

  * Open Android Studio
  * Click on **New Flutter Project**
  * Select **Flutter Application**
  * Enter project name and location
  * Click **Finish**

* Write the Source Code

  * Open the `main.dart` file and replace the existing code with the given login application code.
  * Implement input fields using `TextFormField`.
  * Use `TextEditingController` to handle user input.
  * Add login validation logic for username and password.
  * Implement navigation to the Home Page upon successful login.

* Connect Device/Emulator

  * Start an Android emulator or
  * Connect a physical Android device with USB debugging enabled

* Run the Application

  * Click the **Run** button or use the command:

    ```bash
    flutter run
    ```

* Observe the Output

  * Verify that the app displays:

    * A gradient login screen
    * Username and password input fields
    * Error message on invalid credentials
    * Navigation to Home Page on valid login
    * "Login Successful" message with logout option

---

## Output

A login screen with a gradient background is displayed. When correct credentials (Username: **admin**, Password: **1234**) are entered, the application navigates to a home screen showing **"Login Successful"** along with a logout button.

* <img width="1918" height="1032" alt="output_Experiment_2" src="https://github.com/user-attachments/assets/4ab4e9a7-2191-428b-af5b-97e8fb40e9dc" />
* <img width="1918" height="1025" alt="output_Experiment_2(2)" src="https://github.com/user-attachments/assets/b0cacb55-3f16-41b8-a156-0629a590ddd7" />


---

## Conclusion

The experiment was successfully completed by creating a Flutter login application. It demonstrated key concepts such as StatefulWidget, user input handling, validation, and navigation between screens. The application worked as expected by validating user credentials and displaying appropriate results.
