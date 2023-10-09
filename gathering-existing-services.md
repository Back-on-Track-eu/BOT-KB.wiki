There are various ways of getting night train and other transport information.

- National Access Points
- operator (and other) APIs
- MERITS

Details of each are set out below.

## Data formats
### GTFS
A commonly used format for gathering information is GTFS. You can find out more about the format here: https://developers.google.com/transit/gtfs and here: https://gtfs.org/

There are also resources on how to work with GTFS here: https://github.com/CUTR-at-USF/awesome-transit#gtfs-realtime-libraries--demo-apps

Core information such as operators, routes and stops is available as a zipped set of comma delimited .txt files to be downloaded periodically. This is referred to as static data.

Realtime updates, or dynamic data is available via a call to an API. https://developers.google.com/transit/gtfs-realtime
A series of libraries have been created to interact with realtime data here: https://gtfs.org/resources/gtfs-realtime/

Extensions to the format include specifying which trains are night trains: 
https://developers.google.com/transit/gtfs/reference/extended-route-types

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

### Belgium
Details about the GTFX service is available here: https://www.transportdata.be/en/dataset/sncb-gfts-scheduled-timetable-and-real-time-data

TO access the service, you will need to complete a standard license agreement form and email it to sncb.be. Details are here: https://www.belgiantrain.be/en/support/forms/public-data

### Bulgaria
The NAP currently does not contain railway data, but details of future work should be here: 
https://www.mtc.government.bg/en/category/294/national-access-points-transport-related-data

### Croatia

Details of the various datasets are here:
https://www.promet-info.hr/en/datasets

The endpoints were protected by basic authentication - not sure how to get access

### Cyprus
NAP: http://www.traffic4cyprus.org.cy/dataset

No trains...

### Czech Republic
NAP: http://registr.dopravniinfo.cz/en/

Site was down when last tried.

### Denmark
NAP: https://du-portal-ui.dataudveksler.app.vd.dk/

Timetable data here, but couldn't see how to actually download it: https://du-portal-ui.dataudveksler.app.vd.dk/data/62/overview

### Estonia
NAP: https://web.peatus.ee/

Nice map but can't see how to download data

### Finland
NAP: http://www.finap.fi/

Route information (presumably a test site): https://vrgroup-test.apigee.io/

need an account to get the dataset - I struggled with logging in

### France
NAP: https://transport.data.gouv.fr/

Intercites: https://eu.ftp.opendatasoft.com/sncf/gtfs/export-intercites-gtfs-last.zip

GTFS-RT, service Trip Updates : https://proxy.transport.data.gouv.fr/resource/sncf-ic-gtfs-rt-trip-updates

TER: https://eu.ftp.opendatasoft.com/sncf/gtfs/export-ter-gtfs-last.zip

TGV: https://eu.ftp.opendatasoft.com/sncf/gtfs/export_gtfs_voyages.zip

Thalys: https://www.data.gouv.fr/fr/datasets/r/cf7adb62-bbfe-4f1f-93f7-dbbad9fd60e4

### Germany 
NAP: https://service.mdm-portal.de/mdm-portal-application/

Download available to registered users: https://www.opendata-oepnv.de/ht/de/organisation/delfi/startseite

### Greece 
NAP: http://www.nap.gov.gr/

could not find dataset

### Hungary 
NAP: https://napportal.kozut.hu/#/

need to register and provide EU VAT number

### Ireland 
NAP: https://data.gov.ie

https://www.transportforireland.ie/transitData/Data/GTFS_Irish_Rail.zip

Real time: https://data.gov.ie/dataset/realtime-passenger-information-gtfsr/resource/cf4d42d8-9cde-45db-bac6-e2cfc9a9cc36?inner_span=True

### Italy 
NAP: http://www.cciss.it/

Can't find dataset

### Latvia

NAP: https://lvceli.lv/en/road-network/statistical-data/transport-sector-open-data/

Rail static data: https://www.pv.lv/xml/atdtransit/

### Lithuania 

NAP: www.visimarsrutai.lt/gtfs

download all static data: https://www.visimarsrutai.lt/gtfs/gtfs_all.zip


### Luxembourg 
NAP: https://data.public.lu/en/

Static data download: https://data.public.lu/fr/datasets/horaires-et-arrets-des-transport-publics-gtfs/

### Malta 
NAP: https://geoservices.transport.gov.mt/egis


### Netherlands
https://ntm.ndw.nu 

http://gtfs.openov.nl/gtfs-rt/gtfs-openov-nl.zip


### Norway 
NAP: https://transportportal.atlas.vegvesen.no/no/

Static data: https://storage.googleapis.com/marduk-production/outbound/gtfs/rb_norway-aggregated-gtfs.zip

Real time data: https://developer.entur.org/pages-real-time-intro


### Poland
NAP: https://dane.gov.pl/en/dataset

Cannot find static dataset

### Portugal 
NAP: https://nap-portugal.imt-ip.pt/nap/

Cannot find static dataset

### Romania 
NAP: https://pna.cestrin.ro/ 

https://data.gov.ro/organization/sc-informatica-feroviara-sa

### Slovakia 
NAP: https://odoprave.info

### Slovenia 
can't find NAP

### Spain 
NAP: https://nap.mitma.es/ 

filtering for trains https://nap.mitma.es/Files/List?filterTT=2&showFilterTT=true

RENFE - Media, Larga Distancia y AVE: https://nap.mitma.es/Account/Login?returnUrl=/Files/Detail/897

Cercanías Renfe: https://nap.mitma.es/Account/Login?returnUrl=/Files/Detail/929

### Sweden 
NAP: www.trafficdata.se 

Details on how to get static data: https://www.trafiklab.se/api/trafiklab-apis/gtfs-sverige-2/static-data/


### Switzerland 
www.opentransportdata.swiss

### United Kingdom 
https://data.gov.uk/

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