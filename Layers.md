# Layers
## Business Layer
Contains all business logic for the application:
* ### IUserRepository
  * Interface implemented by the UserRepository.
* ### UserRepository
  * Connects to the data service that is currently set and calls CRUD methods.
* ### MyWellnessAppBusiness
  * Calls methods from the UserRepository to perform CRUD operation and sets seed data.
  * Comment out the code that fills seed data in the constructor after the first startup.
  * Uses the FileIOMessage class to display custom error messages.
## Data Access Layer
Contains classes that set the current data service and make calls to the database. 
* [Original Dataset](https://docs.google.com/document/d/1K-BSOOsf3kBUKQNhUKohe_2YmhrLJAuOWKsVQF10xQg/edit#heading=h.8e8320o4e9os)
* ### DataServiceSql
  * Contains methods that make calls to the SQL database when performing CRUD operations.
* ### SqlDataSetting
  * This is where the connection string for the database is set.
* ### SqlUtilities
  * Contains methods to fill the SQL database with the seed data that is in the SeedData class.
* ### DataConfig
  * Sets the current data service (in this case SQL).
* ### DataType
  * An enum containing the data types used by DataConfig.
* ### IDataService
  * Interface for to be implemented by data services.
* ### SeedData
  * Contains seed data to be loaded in at the start of the application. 
* ### PresentationLayer
  * Views and viewmodels for UI/UX
## Utilities
* ObservableObject class for data binding
* RelayCommand class for using ICommand

