Welcome to the Gauge-Python-TestAutomationFramework wiki!

# framework
   *     contains core components 
   *     interface-->iWeb-->Interface contains the reusable methods which could be implemented in Web actions-->playwright actions/selenium actions
   *     client_factory-->browser_factory-->Contains method for initialization of selenium and playwright browsers
   *     locators-->locator-->Contains locators like xpath, id which will be used in page objects
   *     test_data_support-->api_flask-->Create an api using flask, swagger support is included
     
# business function
   *    allows to create functional component
   *    hooks-->defines the pre-requisite / test execution/ post -requisite for each test case
   *    page objects-->defines the locators for each page eg: all login page objects will be stored in login_page_objects.py
   *    page-->defines all the business logic of particular page eg: login page
   