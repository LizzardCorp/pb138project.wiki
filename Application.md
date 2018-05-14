# Accounting based on XML
This software is a small utility for dealing with accounting. User can record incomes and expenses. Utility provides ways to compute additional information like balance after month, year, adding new suppliers or buyers etc. Stored information can be exported into document in format PDF.

## Development Roles
* **Pavel Vyskočil** - data layer
* **Dominik František Bučík** - web UI
* **Andrej Dravecký** - data layer, generating PDF
* **Peter Balčirák** - service layer

## Components
* Backend supported by eXistdb
  * Developed by Pavel Vyskočil
  * Data stored in collections using eXistdb
  * Database is shipped in application, user doesn't have to install it as standalone component
  * All data validated, stored as XML documents for easy manipulation
* Logging with Log4J 
* Embedded JETTY servlet
* Web application based on Spring MVC
  * Developed by Dominik František Bučík
  * User friendly UI easy to use
  * Intuitive design
