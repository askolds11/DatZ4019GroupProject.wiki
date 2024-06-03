# Layers

The project structures the code in features, each of which has a data layer, a domain layer and a presentation layer.<br>
Each layer can only access the next layer, that is - Data layer <- Domain layer <- Presentation layer.

## Data layer

The data layer contains everything related to saving and loading data. In this case - selecting, inserting, updating and deleting in database.

## Domain layer

The domain layer contains all logic related to the data - e.g. converting data from the data layer to a different format, processing the data, or even simply passing data from the presentation layer to the data layer.

## Presentation layer (GUI - graphical user interface)

The presentation layer contains all the views, view models and related stuff - e.g. state, events. This layer employs the unidirectional data flow (UDF) design pattern, where state flows down and events flow up.

# Database
The database scripts are saved in src/main/sqldelight/com/grupacetri/oopprojekts directory as functions of SQLDelight queries that have parameters for later input. These are used to generate the required Kotlin classes and functions.

# Dependency Injection
To link the layers and provide dependencies the project uses [kotlin-inject](https://github.com/evant/kotlin-inject) as the dependency injection framework. The IDE might show errors, as to create components it needs to generate a create method. To fix this, build the project once – all necessary dependencies are generated automatically.

This process is not necessary when installing the app on an Android device – the installation process manages all necessary assets.