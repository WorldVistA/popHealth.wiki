
* Setup Cypress 2.6.1 - https://github.com/projectcypress/cypress/wiki/Cypress-2.6.1-Install-Instructions
* Access Cypress web application. Create an account and login.
* In Cypress create a vendor and a product
* Select the product 
* Create EH test type. 
   1. Download test data
   2. Import test data into popHealth
       * Make sure to setup provider by importing proper opml.xml file
       * Make sure parameters in config/popHealth.yml such as cda_header, identifier, author, etc. are initialized.
   3. Run specific EH measures
   4. Export QRDA-3 result
   5. Upload result to Cypress
   6. Check all passing measure without error
* Create EP test type, repeat step 1-6
