# Dreamhouse

A small Salesforce project built while learning the Salesforce Platform through Trailhead. It covers the three layers of a typical Salesforce build: data model, back-end logic and user interface.

## What it does

The app lets a real estate team keep track of houses and see them on a map on the Home page.

## What's inside

- **Data model (declarative):** a custom object `House__c` with fields for address, city, state, zip, bedrooms, bathrooms, price and picture. It was created from a spreadsheet and loaded with 5 sample records.
- **Lightning app:** a custom app called Dreamhouse with Home, Houses, Reports and Dashboards tabs.
- **Apex:** `HouseService.getRecords()` queries `House__c` with SOQL (`WITH USER_MODE`) and is exposed to the UI with `@AuraEnabled(cacheable=true)`. It handles exceptions with `AuraHandledException`.
- **Lightning Web Component:** `housingMap` calls the Apex method with `@wire`, transforms the records into map markers and shows them with the base components `lightning-card` and `lightning-map`. It is available to admins on the Lightning Home page.

## Project structure

force-app/main/default/
- classes/ — `HouseService` Apex class
- lwc/housingMap/ — Lightning Web Component
- objects/House__c/ — custom object, fields, list view, compact layout
- tabs/ — custom tab for House

scripts/apex/dreamhouseapp.apex — anonymous Apex used to test the class

## Tools

Salesforce CLI, Visual Studio Code with the Salesforce Extension Pack, Node.js (for linting and testing tools), Git and GitHub.

## How to run it

1. Install the Salesforce CLI and VS Code with the Salesforce extensions.
2. Clone this repository and run `npm install`.
3. Authorize a Developer Edition org or Trailhead Playground: `sf org login web --alias myDevOrg`
4. Deploy the source: `sf project deploy start`
5. Add the `housingMap` component to the Home page with Lightning App Builder.

## What I learned

- Salesforce stores data as objects, fields and records, and configuration can be retrieved and versioned as metadata.
- Apex connects directly to the data model with SOQL, and invalid references fail at compile time.
- Lightning Web Components use decorators such as `@wire` to get data from Apex with little code.

## Author

Rafael Portella: https://github.com/RafaelFPortella