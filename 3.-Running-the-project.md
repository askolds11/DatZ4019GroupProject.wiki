This section covers how to build and run the project.

# Code generation

The project uses [kotlin-inject](https://github.com/evant/kotlin-inject) for dependency injection and [SQLDelight](https://github.com/cashapp/sqldelight) for the database. Both of these require generated code. As such, the IDE will show errors at first, as the generated code will not be available at first.

To generate the code, build the project. It might show an error, but this should be fine - the necessary code will have been generated.
You can do this in Android Studio by going to Top Bar -> Build -> Make Project (CTRL + F9 by default).

# Running the app

After generating the code and optionally installing the application on a device or emulator running Android, the app will be runnable without further action necessary.

# TL;DR
1. Build the project - Top bar -> Build -> Make project.
   * This might result in an error - this can be ignored.
2. Run the app - either by pressing Run in the IDE, or by launching the app on an Android device/emulator.