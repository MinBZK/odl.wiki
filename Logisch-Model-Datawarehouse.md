[[_TOC_]]

Het projekt odl maakt gebruik van een aantal conventies om op basis van allerlei informatie de dokumentatie op te bouwen en de SQL te genereren die de ODL opbouwt die weer door [DiDo](https://github.com/MinBZK/DiDo) wordt gebruikt om tabellen in op te slaan. Het projekt gebruikt schema's die zijn opgeslagen in .csv bestanden om de tabellen te beschrijven en dokumentatie in .csv en markdown formaat om dokumentatie over de tabellen en de database te genereren. 

# Data

ODL maakt een struktuur aan in de database waarin elke tabel met gegevens in de loop van de tijd wordt opgebouwd door leveringen. Die leveringen hebben een bepaalde kwaliteit. Al deze informatie wordt opgeslagen in informatie over die ene tabel. Per tabel wordt in ODL 4 soorten informatie bijgehouden:
1. Gegevenstabel - deze bevat de gegevens zelf
2. Metadata - gegevens die de tabel zelf beschrijven
3. Leveringstabel - tabel die alle leveringen en de informatie erover beschrijft
4. Datakwaliteit - tabel waarin per levering de datakwaliteit wordt vermeld


## Database struktuur: de schema bestanden
Schema bestanden bestaan altijd uit een .csv bestand om de tabel te beschrijven en een .csv bestand voor informatie over de tabel. Soms is er een databestand met konkrete data die tabelwaarden definieert.

De schemas beschrijven de attributen die nodig zijn om een tabel te beschrijven. Dez zijn te vinden in de directory root/schemas/odl onder de map odl van het projekt odl.

#### Voor Gegevenstabel worden in ODL de volgende tabellen aangeleverd
- bronbestand_attribuut_meta.csv - een .csv files die hieronder wordt beschreven. Deze bevat per attribuut in de tabel een rij met definties. Bijvoorbeeld is het gegeven een persoonsgegeven of niet, wat is het datatype, enz. Deze beschrijvende informatie wordt weggeschreven naar een tabel met de naam (tabelnaam)_description, in dit voorbeeld *bronbestand_attribuut_meta_description*. 
- bronbestand_attribuut_meta.meta.csv - elk bestand bevat een metatabel met dezelfde naam, maar dan met de extensie .meta.csv. Deze tabel bevat metainformatie over bronbestand_attribuut_meta.csv; wordt weggeschreven naar de tabel *bronbestand_attribuut_meta_meta*.
- bronbestand_attribuut_extra.csv - elke gegevenstabel wordt aangevuld met extra atrtributen/kolommen. Deze extra kolommen voor de gegevenstabel worden in deze tabel beschreven.
- bronbestand_attribuut_extra.meta.csv - meta informatie voor de hierboven genoemde tabel
- bronbestand_bestand_meta.csv - bevat metainformatie over de tabel zelf zoals bijvoorbeeld de periodiciteit van de leveringen of welk symbool de cimale punt voorstelt. 
-bronbestand_bestand_meta.meta.csv - metagegevens over bovenstaande tabel

#### Informatie over leveringen
- bronbestand_levering_feit.csv - gegevens over elke levering wordt in deze tabel geregistreerd
- bronbestand_levering_feit.meta.csv - metagegevens

#### Datakwaliteit
- bronbestand_datakwaliteit_feit.csv - indien fouten ontdekt worden in een levering dan wordt geregistreerd welke fout dat was in welke levering en in welke rij en kolom. 
- bronbestand_datakwaliteit_feit.meta.csv - metagegevens
- bronbestand_datakwaliteit_codes.data.csv - bevat de foutkodes die DiDo nodig heeft voor het melden van de foutmeldingen

## .md bestanden
De .csv bestanden worden ook gebruikt om tabellen te genereren voor dokumentatie. Deze dokumentatie geeft analisten antwoord op vragen als uit welke tabel moet ik mijn gegevens ophalen, wat is het datatype en wat betekenen die kolommen? Deze tabellen zijnh hieronder te bewonderen. De dokumentatie wordt gegenereerd in het markdown formaat. Een eenvoudige manier om snel nette tekst te genereren. Per tabel kunnen twee .md files (markdown) files worden gegenereerd:
- bronbestand_attribuut_meta.prefix.md - de tekst die je nu leest. Als deze file wordt aangetroffen dan wordt deze als eerste, voor de tabel zelf in de dokumentatietekst gevoegd. Dat is een alternatief op het attribuut `Bronbestand_beschrijving` uit het metabestand `bronbestand_attribuut_meta.meta.csv`. Die tekst wordt altijd direkt boven de tabel gevoegd. De prefix optie geeft de mogelijkheid om een veel uitgebreidere inleiding te geven op de tabel.
bronbestand_attribuut_meta.suffix.md - tekst die aan het eind van de tabel wordt geplakt. Nuttig voor voorbeelden en dergelijke.

## Plaats van de bestanden
Daarnaast dokumenteert DiDo de gegevens:
- 

D3G kent twee directories: de `root_dir` waar al je relevante bestanden staan: src, data, maar ook schemas en docs. De `root_dir` is onderdeel van je gitlab project. Omdat de .csv bestanden van de schemas relevante informatie bevatten wordt sterk aangeraden deze mee te laten tracken met de rest van je informatie, ondanks dat het .csv bestanden zijn.

De benodigde bestanden worden uit `rootdir` ingelezen, bewerkt en vervolgens weggeschreven naar `workdir`. Beide directories specificeer je in de `config.yaml` file. De .csv bestanbden specificeer je in `schemas/odl` van de `rootdir`. Idem voor de dokumentatie.

Hieronder de `config.yaml` die gebruikt wordt voor het verwerken van de ODL schemas.

```
POSTGRES_HOST: 10.10.12.6
POSTGRES_DB: techniek
POSTGRES_SCHEMA: datamanagement
POSTGRES_PORT: 5432

ROOT_DIR: /data/arnoldreinders/projects/techniek/datamanagement
WORK_DIR: /data/arnoldreinders/projects/techniek/datamanagement/workdir

# mandatory sub directories in WORK_DIR
SUBDIRS:
  - data
  - docs
  - done
  - logs
  - schemas
  - sql
  - todo

# Data suppliers: translated into sub directories for each SUBDIRS in WORK_DIR
SUPPLIERS:
  - odl

DOC: logic-model.md
SQL: logic-model.sql

# tables and schema definition files, each table has a corresponding definition file
TABLES:
  bronbestand_attribuut_meta: {from: bronbestand_attribuut_meta.csv}
  bronbestand_bestand_meta: {from: bronbestand_bestand_meta.csv}
  bronbestand_datakwaliteit_feit: {from: bronbestand_datakwaliteit_feit.csv}
  bronbestand_datakwaliteit_codes: {from: bronbestand_datakwaliteit_codes.csv}
  bronbestand_levering_feit: {from: bronbestand_levering_feit.csv}

# columns to show in documentation, empty list means show all columns
COLUMNS: []
```

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODL |
| Bronbestand beschrijving | Alle metainformatie dient op dezelfde manier als een csv-tabel te worden aangeleverd. De kolommen worden in deze 'root'-tabel beschreven. |
| Bronbestand naamconventie | ODL |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | Ad-hoc |
| Bronbestand aantal attributen | 17 |
| Bronbestand gemiddeld aantal records | 17 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand datum start | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2023-06-03 |


## Databeschrijving

Alle metainformatie dient op dezelfde manier als een csv-tabel te worden aangeleverd. De kolommen worden in deze 'root'-tabel beschreven.

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Datum start  | Datum eind  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| kolomnaam | ODL001 | 001 | ODL |  | text | text |  | NOT NULL |  |  | 1 | 1 | 1 | 2023-06-01 | 9999-12-31 | Naam van de kolom zoals die bekend is bij de dataleverancier | 
| code_attribuut_sleutel | ODL002 | 002 | ODL |  | text | serial | PK | NOT NULL |  |  | 2 | 1 | 1 | 2023-06-01 | 9999-12-31 | Unieke code. Conventie: De sleutel is de code van het attribuut en een volgnummer | 
| code_attribuut | ODL003 | 003 | ODL |  | text | text |  | NOT NULL |  |  | 3 | 1 | 1 | 2023-06-01 | 9999-12-31 | Unieke code van een attribuut. Conventie: code bronbestand aangevuld met een volgnummer | 
| code_bronbestand | ODL004 | 004 | ODL |  | text | text |  | NOT NULL |  |  | 4 | 1 | 1 | 2023-06-01 | 9999-12-31 | Unieke code voor identificatie van soorten bronbestanden | 
| leverancier_kolomnaam | ODL005 | 005 | ODL |  | text | text |  |  |  |  | 5 | 1 | 1 | 2023-06-01 | 9999-12-31 | Naam van de kolom zoals die door de leverancier wordt geleverd | 
| leverancier_kolomtype | ODL006 | 006 | ODL |  | text | text |  |  |  |  | 6 | 1 | 1 | 2023-06-01 | 9999-12-31 | Datatype van de kolom zoals opgegeven door de leverancier, vaak volgens het DBMS van de leverancier. | 
| datatype | ODL007 | 007 | ODL |  | text | text |  | NOT NULL | ['text', 'integer', 'bigint', 'real', 'double', ‘numeric’, 'date', 'boolean'] |  | 7 | 1 | 1 | 2023-06-01 | 9999-12-31 | Postgres datatype dat door DWH wordt geaccepteerd (zie domein). | 
| keytype | ODL008 | 008 | ODL |  | text | text |  |  | ['', 'PK', 'FK'] |  | 8 | 1 | 1 | 2023-06-01 | 9999-12-31 | PK = Primary Key<br >FK = Foreign Key<br >anders geen key | 
| constraints | ODL009 | 009 | ODL |  | text | text |  |  | ['', 'NOT NULL'] |  | 9 | 1 | 1 | 2023-06-01 | 9999-12-31 | Database constraints: NOT NULL = waarde is verplicht, verder geen andere constrints | 
| domein | ODL010 | 010 | ODL |  | text | text |  |  |  |  | 10 | 1 | 1 | 2023-06-01 | 9999-12-31 | lijst met afzonderlijke waarden in datatype<br >text: ['a', 'b', 'c']<br >int: [1, 2, 3, 5, 8]<br >float: [3.14, 2.57]<br ><br >Voor getallen: min:max volgens de python manier<br >int: min:max<br >float: min:max<br ><br >Datum volgens ISO-8601<br >date: YYYY-MM-DD<br ><br >re: <regular expression> | 
| verstek | ODL011 | 011 | ODL |  | text | text |  |  |  |  | 11 | 1 | 1 | 2023-06-01 | 9999-12-31 | default waarde  indien niet ingevuld | 
| positie | ODL012 | 012 | ODL |  | text | integer |  | NOT NULL |  |  | 12 | 1 | 1 | 2023-06-01 | 9999-12-31 | Aanduiding van de positie van het attribuut in het bronbestand | 
| avg_classificatie | ODL013 | 013 | ODL |  | text | integer |  | NOT NULL |  |  | 13 | 1 | 1 | 2023-06-01 | 9999-12-31 | Aanduiding van het datatype van het attribuut<br >1=Geen persoonsgegeven<br >2=Persoonsgegeven<br >3=Bijzonder persoonsgegeven | 
| veiligheid_classificatie | ODL014 | 014 | ODL |  | text | integer |  | NOT NULL |  |  | 14 | 1 | 1 | 2023-06-01 | 9999-12-31 | Aanduiding van de vertrouwelijksclassificatie in het kader van de AVG van het attribuut<br >1=Niet vertrouwelijk<br >2=Departementaal vertrouwelijk<br >3=Staatsgehein<br >4=Staatsgeheim, zeer geheim<br >5=Staatsgeheimn, Top Secret | 
| datum_start | ODL015 | 015 | ODL |  | text | date |  | NOT NULL |  |  | 15 | 1 | 1 | 2023-06-01 | 9999-12-31 | Begindatum waarop het attribuut wordt geleverd met bovenstaande kenmerken | 
| datum_eind | ODL016 | 016 | ODL |  | text | date |  | NOT NULL |  |  | 16 | 1 | 1 | 2023-06-01 | 9999-12-31 | De laatste datum waarop het attribuut wordt geleverd met bovenstaande kenmerken | 
| beschrijving | ODL017 | 017 | ODL |  | text | text |  | NOT NULL |  |  | 17 | 1 | 1 | 2023-06-01 | 9999-12-31 | Uitgebreide beschrijving van de kolom. | 


Een .suffix.nd bestand als voorbeeld.

# **Tabel: bronbestand_bestand_meta**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLMETA |
| Bronbestand beschrijving | Tabel met metagegevens over de tabel metagegevens |
| Bronbestand naamconventie | ODLMETA |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | Ad-hoc |
| Bronbestand aantal attributen | 17 |
| Bronbestand gemiddeld aantal records | 15 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand datum start | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2023-06-03 |


## Databeschrijving

Tabel met metagegevens over de tabel metagegevens

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Datum start  | Datum eind  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| code_bronbestand_sleutel | ODLMETA001 | 001 | ODLMETA |  | alfanumeriek | text | PK | NOT NULL |  |  | 1 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke sleutel van de entiteit. Dit is volgens conventie de code van het bronbestand en een volgnummer | 
| code_bronbestand | ODLMETA002 | 002 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 2 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| bronbestand_beschrijving | ODLMETA003 | 003 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 3 | 1 | 1 | 2023-05-10 | 9999-12-31 | Beschrijving van het bronbestand | 
| bronbestand_naamconventie | ODLMETA004 | 004 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 4 | 1 | 1 | 2023-05-10 | 9999-12-31 | De standaard opbouw van de naam van het bronbestand | 
| bronbestand_leverancier | ODLMETA005 | 005 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 5 | 1 | 1 | 2023-05-10 | 9999-12-31 | Omschrijving van de authentieke leverancier/registratie van de brondata | 
| bronbestand_formaat | ODLMETA006 | 006 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 6 | 1 | 1 | 2023-05-10 | 9999-12-31 | Beschrijving van het formaat van het bronbestand (bv csv met ';' als seperator) | 
| bronbestand_decimaal | ODLMETA007 | 007 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 7 | 1 | 1 | 2023-05-10 | 9999-12-31 | Decimale teken dat wordt gebruikt bij de aangeleverde tabellen (, of . of iets anders) | 
| bronbestand_frequentielevering | ODLMETA008 | 008 | ODLMETA |  | alfanumeriek | text |  | NOT NULL |  |  | 8 | 1 | 1 | 2023-05-10 | 9999-12-31 | De frequentie waarmee de beonbestanden worden geleverd(Jaar, Tertaal, Kwartaal, Maand, Week, Dag) | 
| bronbestand_aantal_attributen | ODLMETA009 | 009 | ODLMETA |  | integer | integer |  | NOT NULL |  |  | 9 | 1 | 1 | 2023-05-10 | 9999-12-31 | Het aantal attributen in het bronbestand | 
| bronbestand_gemiddeld_aantal_records | ODLMETA010 | 010 | ODLMETA |  | integer | integer |  | NOT NULL |  |  | 10 | 1 | 1 | 2023-05-10 | 9999-12-31 | Het gemiddeld aantal te verwachten records in de levering | 
| bronbestand_voorlooprecord | ODLMETA011 | 011 | ODLMETA |  | waar/niet waar | boolean |  | NOT NULL |  |  | 11 | 1 | 1 | 2023-05-10 | 9999-12-31 | Aanduiding of het bronbestand een voorlooprecord heeft | 
| bronbestand_sluitrecord | ODLMETA012 | 012 | ODLMETA |  | waar/niet waar | boolean |  | NOT NULL |  |  | 12 | 1 | 1 | 2023-05-10 | 9999-12-31 | Aanduiding of het bronbestand een sluitrecord heeft | 
| bronbestand_datum_start | ODLMETA013 | 013 | ODLMETA |  | datum | date |  | NOT NULL |  |  | 13 | 1 | 1 | 2023-05-10 | 9999-12-31 | Begindatum waarop de bronbestand wordt geleverd met bovenstaande kenmerken | 
| bronbestand_datum_einde | ODLMETA014 | 014 | ODLMETA |  | datum | date |  | NOT NULL |  |  | 14 | 1 | 1 | 2023-05-10 | 9999-12-31 | De laatste datum waarop de bronbestand wordt geleverd met bovenstaande kenmerken | 
| sysdatum | ODLMETA015 | 015 | ODLMETA |  | datum | date |  | NOT NULL |  |  | 15 | 1 | 1 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 


# **Tabel: bronbestand_datakwaliteit_feit**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLDK |
| Bronbestand beschrijving | Datakwaliteitscore per bronbestand, voor een specifieke levering per record en attribuut  |
| Bronbestand naamconventie | ODLDK |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | Ad-hoc |
| Bronbestand aantal attributen | 17 |
| Bronbestand gemiddeld aantal records | 5 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand datum start | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2023-06-03 |


## Databeschrijving

Datakwaliteitscore per bronbestand, voor een specifieke levering per record en attribuut

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Datum start  | Datum eind  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| bronbestand_recordnummer | ODLDK001 | 001 | ODLDK |  | teller | serial | FK | NOT NULL |  |  | 1 | 1 | 1 | 2023-05-10 | 9999-12-31 | Een sequentiële teller van de records die worden ingelezen in deze entiteit | 
| code_bronbestand | ODLDK002 | 002 | ODLDK |  | alfanumeriek | text | FK | NOT NULL |  |  | 2 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| code_attribuut | ODLDK003 | 003 | ODLDK |  | alfanumeriek | text | FK | NOT NULL |  |  | 3 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code van attribuut x in het bronbestand. X is gelijk aan het aantal attributen in het bronbestand (zie 'Bronbestand aantal attributen' in 'Meta bronbestand') | 
| code_datakwaliteit | ODLDK004 | 004 | ODLDK |  | alfanumeriek | text | FK | NOT NULL |  |  | 4 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code ter indicatie van de datakwaliteit van individuele waarde van een attribuut | 
| sysdatum | ODLDK005 | 005 | ODLDK |  | datum | date |  | NOT NULL |  |  | 5 | 1 | 1 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 


# **Tabel: bronbestand_datakwaliteit_codes**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLDKC |
| Bronbestand beschrijving | Tabel met codes omtrent de datakwaliteit |
| Bronbestand naamconventie | ODLDKC |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | Ad-hoc |
| Bronbestand aantal attributen | 17 |
| Bronbestand gemiddeld aantal records | 5 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand datum start | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2023-06-03 |


## Databeschrijving

Tabel met codes omtrent de datakwaliteit

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Datum start  | Datum eind  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| code_datakwaliteit | ODLDKC001 | 001 | ODLDKC |  | integer | integer | PK | NOT NULL | 01:07 |  | 1 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code ter indicatie van de datakwaliteit van individuele waarde van een attribuut<br >Betekenis van de codes:<br >1=Valide waarde<br >2=Geen waarde, wel verplicht<br >3=Geen waarde, niet verplicht<br >4=Waarde buiten bereik<br >5=Waarde niet waarschijnlijk<br >6=Waarde geen juist datatype<br >7=Waarde geen juist formaat | 
| datakwaliteit_omschrijving | ODLDKC002 | 002 | ODLDKC |  | alfanumeriek | text |  | NOT NULL |  |  | 2 | 1 | 1 | 2023-05-10 | 9999-12-31 | Omschrijving van de datakwaliteit | 
| datakwaliteit_datum_start | ODLDKC003 | 003 | ODLDKC |  | datum | date |  | NOT NULL |  |  | 3 | 1 | 1 | 2023-05-10 | 9999-12-31 | Begindatum waarop de indicatie van de datakwaliteit, de code in combinatie met de omschrijving, actief is | 
| datakwaliteit_datum_einde | ODLDKC004 | 004 | ODLDKC |  | datum | date |  | NOT NULL |  |  | 4 | 1 | 1 | 2023-05-10 | 9999-12-31 | De laatste datum waarop de indicatie van de datakwaliteit, de code in combinatie met de omschrijving, actief was | 
| sysdatum | ODLDKC005 | 005 | ODLDKC |  | datum | date |  | NOT NULL |  |  | 5 | 1 | 1 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 



## Data

 | code_datakwaliteit  | datakwaliteit_omschrijving  | Datakwaliteit datum start  | Datakwaliteit datum einde  | Sysdatum  | 
 | -------  | -------  | -------  | -------  | ------- | 
 | 0 | Valide waarde | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 1 | Domein - Waarde niet in lijst | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 2 | Constraint - Geen waarde, wel verplicht | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 3 | Domein - Waarde ligt niet tussen minimum en maximum | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 4 | Waarde buiten bereik | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 5 | Waarde niet waarschijnlijk | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 6 | Datatype - Waarde geen juist datatype | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 7 | Waarde geen juist formaat | 2023-04-10 | 9999-12-31 | 2023-05-05 | 
 | 8 | Domein - Waarde voldoet niet aan reguliere expressie | 2023-04-10 | 9999-12-31 | 2023-05-05 | 


# **Tabel: bronbestand_levering_feit**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLLV |
| Bronbestand beschrijving | Gegevens over iedere levering van het bronbestand |
| Bronbestand naamconventie | ODLLV |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | Ad-hoc |
| Bronbestand aantal attributen | 17 |
| Bronbestand gemiddeld aantal records | 8 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand datum start | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2023-06-03 |


## Databeschrijving

Gegevens over iedere levering van het bronbestand

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Datum start  | Datum eind  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| code_bronbestand | ODLLV001 | 001 | ODLLV |  | alfanumeriek | text | FK | NOT NULL |  |  | 1 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| levering_rapportageperiode | ODLLV002 | 002 | ODLLV |  | numeriek | text | PK | NOT NULL |  |  | 2 | 1 | 1 | 2023-05-10 | 9999-12-31 | Unieke beschrijving van de boekings/rapportageperiode (WWYYYY(342023)/MMYYYY(112023)/QQYYYYY(022023)/YYYYYY(232023)) | 
| levering_leveringsdatum | ODLLV003 | 003 | ODLLV |  | datum | date | PK | NOT NULL |  |  | 3 | 1 | 1 | 2023-05-10 | 9999-12-31 | De datum waarop de levering is ontvangen in de staging area | 
| levering_goed_voor_verwerking | ODLLV004 | 004 | ODLLV |  | waar/niet waar | boolean |  | NOT NULL |  |  | 4 | 1 | 1 | 2023-05-10 | 9999-12-31 | Indicatie of de levering geschikt is voor verwerking richting Operationele Data-laag | 
| levering_reden_niet_verwerken | ODLLV005 | 005 | ODLLV |  | alfanumeriek | text |  |  |  |  | 5 | 1 | 1 | 2023-05-10 | 9999-12-31 | Omschrijving waarom de levering niet geschikt is voor verwerking richting Operationele Data-laag | 
| levering_verwerkingsdatum | ODLLV006 | 006 | ODLLV |  | datum | date |  |  |  |  | 6 | 1 | 1 | 2023-05-10 | 9999-12-31 | Datum waarop de levering is verwerkt in de Operationele Data-laag | 
| levering_aantal_records | ODLLV007 | 007 | ODLLV |  | integer | integer |  | NOT NULL |  |  | 7 | 1 | 1 | 2023-05-10 | 9999-12-31 | Het aantal records dat is geleverd in het bronbestand en is verwerkt in de Operationela Data-laag | 
| sysdatum | ODLLV008 | 008 | ODLLV |  | datum | date |  | NOT NULL |  |  | 8 | 1 | 1 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 


