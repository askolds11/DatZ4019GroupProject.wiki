This section covers how to build and run the project.

# Code generation

The project uses [kotlin-inject](https://github.com/evant/kotlin-inject) for dependency injection and [sqldelight](https://github.com/cashapp/sqldelight) for the database. Both of these require generated code. As such, the IDE will show errors at first, as the generated code will not be available at first.

To generate the code, you should simply build/make the project. It might show an error, but this should be fine - it generated the code.
You can do this in Android Studio by going to Top Bar -> Build -> Make Project (CTRL + F9 by default). Simply pressing Run app might also work.

# Running the app

After generating the code, you should simply be able to Run the app - whether it's an emulator or your device connected through ADB.

# TLDR
1. Build the project - Top bar -> Build -> Make project.
   * This might result in an error - that's fine
1. Run the app