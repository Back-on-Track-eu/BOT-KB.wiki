There are various ways of getting night train and other transport information.

- National Access Points
- operator (and other) APIs
- MERITS

Details of each are set out below.

## Data formats
### GTFS
The primary format for gathering information is GTFS. You can find out more about the format here: https://developers.google.com/transit/gtfs

There are also resources on how to work with GTFS here: https://github.com/CUTR-at-USF/awesome-transit#gtfs-realtime-libraries--demo-apps

Core information such as operators, routes and stops is available as a zipped set of comma delimited .txt files to be downloaded periodically. This is referred to as static data.

Realtime updates, or dynamic data is available via a call to an API.

### NeTeX
An alternative format which is used in some cases is NeTeX. Detals can be found here: https://netex-cen.eu/

A model for accessing all transport information has been set up by the EU and consists of each member state being responsible for their own National Access Point.

The EU has provided details of each of the National Access Points in a table here: https://transport.ec.europa.eu/system/files/2023-09/its-national-access-points-2023-09-19.pdf

Details for each country are set out below.

## National Access Points
### Austria
You download the timetables for train and other services (in GTFX format) here:
[https://www.mobilitydata.gv.at/en/daten/soll-fahrplandaten-gtfs](https://data.oebb.at/de/datensaetze~soll-fahrplan-gtfs~)
a key question is how to pick out the night time services

...other countries to be completed

## Operator APIs

### Deutsche Bahn
Can get stations, routes etc
https://v5.db.transport.rest/getting-started.html

### SNCF
Details on what can be found at SNCF is here: https://ressources.data.sncf.com/

Here are some examples:

Object declared lost in real time
https://data.sncf.com/explore/dataset/objets-trouves-gares/table/?sort=date

And objects found
https://ressources.data.sncf.com/explore/dataset/objets-trouves-restitution/table/?sort=date

Prices in the bar
https://ressources.data.sncf.com/explore/dataset/menus-des-bars-tgv/table/?sort=date_debut

Cleanliness of stations
https://ressources.data.sncf.com/explore/dataset/proprete-en-gare/table/?sort=mois

Accessibility 
https://ressources.data.sncf.com/explore/dataset/equipements-accessibilite-en-gares/table/

Customer satisfaction
https://ressources.data.sncf.com/explore/dataset/barometre-client/information/

Pianos and table-football
https://ressources.data.sncf.com/explore/dataset/gares-pianos/information/?sort=piano

Accessibility
https://www.accessibilite.sncf.com/informations-et-services/accessibilite-gare-par-gare/

### The Trainline
https://github.com/trainline-eu

## MERITS
Railway information can also be obtained from MERITS, for which you need a licence.
https://uic.org/passenger/passenger-services-group/merits