[[_TOC_]]

# **Tabel: odl_rapportageperiodes**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLRP |
| Bronbestand beschrijving | Alle toegestane levering_rapportageperiodes met voorbeelden |
| Bronbestand naamconventie | ODLRP |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 8 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-11-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Alle toegestane levering_rapportageperiodes met voorbeelden

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| jaarlijks | ODLRP001 | 001 | ODLRP | (dido generated) | J |  |  | text |  |  |  |  | 1 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Jaarlijkse levering, voorbeeld: 2019-J | 
| halfjaarlijks | ODLRP002 | 002 | ODLRP | (dido generated) | H |  |  | text |  |  | 1:2 |  | 2 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Halfjaarlijkse levering, voorbeeld: 2012-H2 | 
| kwartaallijks | ODLRP003 | 003 | ODLRP | (dido generated) | Q |  |  | text |  |  | 1:4 |  | 3 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Kwartaallijkse levering, voorbeeld: 2025-Q3 | 
| maandelijks | ODLRP004 | 004 | ODLRP | (dido generated) | M |  |  | text |  |  | 1:12 |  | 4 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Maandelijkse levering, voorbeeld: 1995-M7 | 
| wekelijks | ODLRP005 | 005 | ODLRP | (dido generated) | W |  |  | text |  |  | 1:52 |  | 5 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Wekelijkse levering, voorbeeld: 2008-W26 | 
| dagelijks | ODLRP006 | 006 | ODLRP | (dido generated) | D |  |  | text |  |  | 1:366 |  | 6 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Dagelijkse levering, voorbeeld: 2020-D189 | 
| anders | ODLRP007 | 007 | ODLRP | (dido generated) | A |  |  | text |  |  |  |  | 7 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Anders, A gevolgd door een zelf gekozen nummer, voorbeeld: 2018-A4876, geen puntkomma's | 
| initieel | ODLRP008 | 008 | ODLRP | (dido generated) | I |  |  | text |  |  |  |  | 8 | 1 | 1 |  |  |  |  | 2023-11-01 | 9999-12-31 | Initieel, de eerste levering, mag maar een keer voorkomen, I niet gevolgd door zelf gekozen nummer | 


# **Tabel: bronbestand_attribuut_meta**

DiDo, de Document Data Definition Generator maakt gebruik van een aantal conventies om op basis van allerlei informatie de dokumentatie op te bouwen en de SQL te genereren die de database opbouwt. Uitgangspunt is de tabelnaam, die in dit *geval bronbestand_attribuut_meta* is. Deze tabelnaam is uitgangspunt voor een aantal files die binnen `DiDo` gebruikt worden.

## .csv bestanden
- bronbestand_attribuut_meta.csv - een .csb files die hieronder wordt gedokumenteerd. Deze bevat per attribuut in de tabel een rij in .csv formaat met definties. Bijvoorbeeld is het gegeven een persoonsgegeven of niet, wat is het datatype, enz. Deze beschrijvende informatie wordt weggeschreven naar een tabel met de naam (tabelnaam)_description, in dit voorbeeld *bronbestand_attribuut_meta_description*.
- bronbestand_attribuut_meta.meta.csv - bevat metainformatie over deze tabel; wordt weggeschreven naar de tabel *bronbestand_attribuut_meta_meta*.
- bronbestand_attribuDaarnaast dokumenteert DiDo de gegevens:
-
ut_meta.data.csv - bevat de data voor de vulling van deze tabel; komt terecht in de tabel *bronbestand_attribuut_meta_data*.

## .md bestanden
De .csv bestanden worden ook gebruikt om tabellen te genereren voor dokumentatie. Deze dokumentatie geeft analisten antwoord op vragen als uit welke tabel moet ik mijn gegevens ophalen, wat is het datatype en wat betekenen die kolommen? Deze tabellen zijnh hieronder te bewonderen. De dokumentatie wordt gegenereerd in het markdown formaat. Een eenvoudige manier om snel nette tekst te genereren. Per tabel kunnen twee .md files (markdown) files worden gegenereerd:
- bronbestand_attribuut_meta.prefix.md - de tekst die je nu leest. Als deze file wordt aangetroffen dan wordt deze als eerste, voor de tabel zelf in de dokumentatietekst gevoegd. Dat is een alternatief op het attribuut `Bronbestand_beschrijving` uit het metabestand `bronbestand_attribuut_meta.meta.csv`. Die tekst wordt altijd direkt boven de tabel gevoegd. De prefix optie geeft de mogelijkheid om een veel uitgebreidere inleiding te geven op de tabel.
bronbestand_attribuut_meta.suffix.md - tekst die aan het eind van de tabel wordt geplakt. Nuttig voor voorbeelden en dergelijke.

## Plaats van de bestanden
DiDo kent twee directories: de `root_dir` waar al je relevante bestanden staan: src, data, maar ook schemas en docs. De `root_dir` is onderdeel van je gitlab project. Omdat de .csv bestanden van de schemas relevante informatie bevatten wordt sterk aangeraden deze mee te laten tracken met de rest van je informatie, ondanks dat het .csv bestanden zijn.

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
| Code bronbestand | ODLATR |
| Bronbestand beschrijving | Iedere rij in deze tabel bevat een beschrijving van de kolom die in de tabel wordt aangemaakt. De kolommen worden in deze 'root'-tabel beschreven. |
| Bronbestand naamconventie | ODLATR |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 23 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Iedere rij in deze tabel bevat een beschrijving van de kolom die in de tabel wordt aangemaakt. De kolommen worden in deze 'root'-tabel beschreven.

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| kolomnaam | ODLATR001 | 001 | ODLATR |  | text |  |  | text |  | NOT NULL |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Naam van de kolom zoals die bekend is bij de dataleverancier | 
| code_attribuut_sleutel | ODLATR002 | 002 | ODLATR |  | text |  |  | serial | PK | NOT NULL |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Unieke code. Conventie: De sleutel is de code van het attribuut en een volgnummer | 
| code_attribuut | ODLATR003 | 003 | ODLATR |  | text |  |  | text |  | NOT NULL |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Unieke code van een attribuut. Conventie: code bronbestand aangevuld met een volgnummer | 
| code_bronbestand | ODLATR004 | 004 | ODLATR |  | text |  |  | text |  | NOT NULL |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Unieke code voor identificatie van soorten bronbestanden | 
| leverancier_kolomnaam | ODLATR005 | 005 | ODLATR |  | text |  |  | text |  |  |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Naam van de kolom zoals die door de leverancier wordt geleverd | 
| leverancier_kolomtype | ODLATR006 | 006 | ODLATR |  | text |  |  | text |  |  |  |  | 6 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Datatype van de kolom zoals opgegeven door de leverancier, vaak volgens het DBMS van de leverancier. | 
| leverancier_info_1 | ODLATR007 | 007 | ODLATR |  | text |  |  | text |  |  |  |  | 7 | 1 | 1 |  |  |  | 9999-12-31 | 9999-12-31 | 9999-12-31 | Extra informatie over leverancier | 
| leverancier_info_2 | ODLATR008 | 008 | ODLATR |  | text |  |  | text |  |  |  |  | 8 | 1 | 1 |  |  |  | 9999-12-31 | 9999-12-31 | 9999-12-31 | Extra informatie over leverancier | 
| datatype | ODLATR009 | 009 | ODLATR |  | text |  |  | text |  | NOT NULL | ['text', 'integer', 'bigint', 'real', 'double', 'numeric', 'date', 'boolean'] |  | 9 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Postgres datatype dat door DWH wordt geaccepteerd (zie domein). | 
| keytype | ODLATR010 | 010 | ODLATR |  | text |  |  | text |  |  | ['', 'PK', 'FK'] |  | 10 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | PK = Primary Key<br >FK = Foreign Key<br >anders geen key | 
| constraints | ODLATR011 | 011 | ODLATR |  | text |  |  | text |  |  | ['', 'NOT NULL'] |  | 11 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Database constraints: NOT NULL = waarde is verplicht, verder geen andere constrints | 
| domein | ODLATR012 | 012 | ODLATR |  | text |  |  | text |  |  |  |  | 12 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | lijst met afzonderlijke waarden in datatype<br >text: ['a', 'b', 'c']<br >int: [1, 2, 3, 5, 8]<br >float: [3.14, 2.57]<br ><br >Voor getallen: min:max volgens de python manier<br >int: min:max<br >float: min:max<br ><br >Datum volgens ISO-8601<br >date: YYYY-MM-DD<br ><br >re: <regular expression> | 
| verstek | ODLATR013 | 013 | ODLATR |  | text |  |  | text |  |  |  |  | 13 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | default waarde  indien niet ingevuld | 
| positie | ODLATR014 | 014 | ODLATR |  | text |  |  | integer |  | NOT NULL |  |  | 14 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Aanduiding van de positie van het attribuut in het bronbestand | 
| avg_classificatie | ODLATR015 | 015 | ODLATR |  | text |  |  | integer |  | NOT NULL |  |  | 15 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Aanduiding van het datatype van het attribuut<br >1=Geen persoonsgegeven<br >2=Persoonsgegeven<br >3=Bijzonder persoonsgegeven | 
| veiligheid_classificatie | ODLATR016 | 016 | ODLATR |  | text |  |  | integer |  | NOT NULL |  |  | 16 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Aanduiding van de vertrouwelijksclassificatie in het kader van de AVG van het attribuut<br >1=Niet vertrouwelijk<br >2=Departementaal vertrouwelijk<br >3=Staatsgehein<br >4=Staatsgeheim, zeer geheim<br >5=Staatsgeheimn, Top Secret | 
| gebruiker_info_1 | ODLATR017 | 017 | ODLATR |  | text |  |  | text |  |  |  |  | 17 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Veld dat de gebruiker kan gebruiken om extra informatie over deze kolom in op te slaan. | 
| gebruiker_info_2 | ODLATR018 | 018 | ODLATR |  | text |  |  | text |  |  |  |  | 18 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Veld dat de gebruiker kan gebruiken om extra informatie over deze kolom in op te slaan. | 
| gebruiker_info_3 | ODLATR019 | 019 | ODLATR |  | text |  |  | text |  |  |  |  | 19 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Veld dat de gebruiker kan gebruiken om extra informatie over deze kolom in op te slaan. | 
| kolom_expiratie_datum | ODLATR020 | 020 | ODLATR |  | text |  |  | date |  |  |  |  | 20 | 1 | 1 |  |  |  | 9999-12-31 | 2023-10-20 | 9999-12-31 | Datum waarop de kolom niet meer gebruikt mag worden. D3g kontroleert hier niet op, dit is aan de gebruiker of gebruikersapplikatie. | 
| attribuut_datum_begin | ODLATR021 | 021 | ODLATR |  | text |  |  | date |  | NOT NULL |  |  | 21 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Begindatum waarop het attribuut wordt geleverd met bovenstaande kenmerken | 
| attribuut_datum_einde | ODLATR022 | 022 | ODLATR |  | text |  |  | date |  | NOT NULL |  |  | 22 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | De laatste datum waarop het attribuut wordt geleverd met bovenstaande kenmerken | 
| beschrijving | ODLATR023 | 023 | ODLATR |  | text |  |  | text |  | NOT NULL |  |  | 23 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Uitgebreide beschrijving van de kolom. | 


Hieronder volgen de tabellen met "hulp" informatie. Deze worden gebruikt om zaken op te slaan als datakwaliteit, leveringen, meta-informatie en dergelijke.

# **Tabel: bronbestand_attribuut_extra**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLXTRA |
| Bronbestand beschrijving | Extra attributen die moeten worden toegevoegd aan een data tabel wanneer deze wordt aangemaakt. |
| Bronbestand naamconventie | ODLXTRA |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 6 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Extra attributen die moeten worden toegevoegd aan een data tabel wanneer deze wordt aangemaakt.

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| bronbestand_recordnummer | ODLXTRA001 | 1 | ODLXTRA | (dido generated) |  |  |  | bigserial |  |  |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Uniek recordnummer in de tabel | 
| code_bronbestand | ODLXTRA002 | 2 | ODLXTRA | (dido generated) |  |  |  | text |  | DEFAULT '{code_bronbestand}' |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Unieke code voor identificatie van bronbestanden | 
| levering_rapportageperiode | ODLXTRA003 | 3 | ODLXTRA | (dido generated) |  |  |  | text |  | DEFAULT '' |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | De frekwentie waarmee de bronbestanden worden geleverd (bijvoorbeeld jaarlijks of wekelijks) | 
| record_datum_begin | ODLXTRA004 | 4 | ODLXTRA | (dido generated) |  |  |  | date |  | DEFAULT '1970-01-01' |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Eerste geldigheidsdatum en tijd van dit record | 
| record_datum_einde | ODLXTRA005 | 5 | ODLXTRA | (dido generated) |  |  |  | date |  | DEFAULT '9999-12-31' |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | Laatste geldigheidsdatum en tijd van dit record | 
| sysdatum | ODLXTRA006 | 6 | ODLXTRA | (dido generated) |  |  |  | timestamp |  | DEFAULT CURRENT_TIMESTAMP(0) |  |  | 6 | 1 | 1 |  |  |  | 9999-12-31 | 2023-06-01 | 9999-12-31 | De datum waarop dit record is aangemaakt | 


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
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 29 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Tabel met metagegevens over de tabel metagegevens

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| code_bronbestand_sleutel | ODLMETA001 | 001 | ODLMETA |  | alfanumeriek |  |  | text | PK | NOT NULL |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke sleutel van de entiteit. Dit is volgens conventie de code van het bronbestand en een volgnummer | 
| code_bronbestand | ODLMETA002 | 002 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| created_by | ODLMETA003 | 003 | ODLMETA |  | alfanumeriek |  |  | text |  |  |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Gberuikersnaam van de gebruiker die de tabel aanmaakte | 
| bronbestand_beschrijving | ODLMETA004 | 004 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Beschrijving van het bronbestand | 
| bronbestand_naamconventie | ODLMETA005 | 005 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De standaard opbouw van de naam van het bronbestand | 
| bronbestand_leverancier | ODLMETA006 | 006 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 6 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Omschrijving van de authentieke leverancier/registratie van de brondata | 
| bronbestand_formaat | ODLMETA007 | 007 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 7 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Beschrijving van het formaat van het bronbestand (bv csv met puntkomma als seperator) | 
| bronbestand_decimaal | ODLMETA008 | 008 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 8 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Decimale teken dat wordt gebruikt bij de aangeleverde tabellen (komma of punt of iets anders) | 
| bronbestand_frequentielevering | ODLMETA009 | 009 | ODLMETA |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 9 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De frequentie waarmee de beonbestanden worden geleverd (Jaar Halfjaar Quartaal Maand Week Dag of Anders) | 
| bronbestand_aantal_attributen | ODLMETA010 | 010 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 10 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Het aantal attributen in het bronbestand | 
| bronbestand_gemiddeld_aantal_records | ODLMETA011 | 011 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 11 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Het gemiddeld aantal te verwachten records in de levering | 
| bronbestand_voorlooprecord | ODLMETA012 | 012 | ODLMETA |  | waar/niet waar |  |  | boolean |  | NOT NULL |  |  | 12 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Aanduiding of het bronbestand een voorlooprecord heeft | 
| bronbestand_sluitrecord | ODLMETA013 | 013 | ODLMETA |  | waar/niet waar |  |  | boolean |  | NOT NULL |  |  | 13 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Aanduiding of het bronbestand een sluitrecord heeft | 
| bronbestand_expiratie_datum | ODLMETA014 | 014 | ODLMETA |  | datum |  |  | date |  | NOT NULL |  |  | 14 | 1 | 1 |  |  |  | 9999-12-31 | 2023-10-20 | 9999-12-31 | Datum waarop de tabel niet meer gebruikt mag worden. Het is aan de gebruiker om hierop te controleren. | 
| bronbestand_datum_begin | ODLMETA015 | 015 | ODLMETA |  | datum |  |  | date |  | NOT NULL |  |  | 15 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Begindatum waarop de bronbestand wordt geleverd met bovenstaande kenmerken | 
| bronbestand_datum_einde | ODLMETA016 | 016 | ODLMETA |  | datum |  |  | date |  | NOT NULL |  |  | 16 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De laatste datum waarop de bronbestand wordt geleverd met bovenstaande kenmerken | 
| odl_version_major | ODLMETA017 | 017 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 17 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Major version of ODL definition, manually changed. Criterion is change number, meaning or type of columns | 
| odl_version_major_date | ODLMETA018 | 018 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 18 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Major ODL version change | 
| odl_version_minor | ODLMETA019 | 019 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 19 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Minor version of ODL definition, automatically incremented when running odl-creator, reset at major version change | 
| odl_version_minor_date | ODLMETA020 | 020 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 20 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Minor ODL version change | 
| odl_version_patch | ODLMETA021 | 021 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 21 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Build version of ODL definition, automatically incremented when running odl-creator | 
| odl_version_patch_date | ODLMETA022 | 022 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 22 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Patch ODL version change | 
| dido_version_major | ODLMETA023 | 023 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 23 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Major version of DiDo, manually changed at major change of DiDo | 
| dido_version_major_date | ODLMETA024 | 024 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 24 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Major DiDo version change | 
| dido_version_minor | ODLMETA025 | 025 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 25 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Minor version of DiDo, automatically incremented when running odl-creator, reset to zero at major version change | 
| dido_version_minor_date | ODLMETA026 | 026 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 26 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Minor DiDo version change | 
| dido_version_patch | ODLMETA027 | 027 | ODLMETA |  | integer |  |  | integer |  | NOT NULL |  |  | 27 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Build version of DiDo, automatically incremented when running odl-creator | 
| dido_version_patch_date | ODLMETA028 | 028 | ODLMETA |  | integer |  |  | timestamp |  | NOT NULL |  |  | 28 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | date of Patch DiDo version change | 
| sysdatum | ODLMETA029 | 029 | ODLMETA |  | datum |  |  | timestamp |  |  |  |  | 29 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 



## Data

 | code_bronbestand_sleutel  | code_bronbestand  | created_by  | bronbestand_beschrijving  | bronbestand_naamconventie  | bronbestand_leverancier  | bronbestand_formaat  | bronbestand_decimaal  | bronbestand_frequentielevering  | bronbestand_aantal_attributen  | bronbestand_gemiddeld_aantal_records  | bronbestand_voorlooprecord  | bronbestand_sluitrecord  | bronbestand_expiratie_datum  | bronbestand_datum begin  | bronbestand_datum_einde  | odl_version_major  | odl_version_major_date  | odl_version_minor  | odl_version_minor_date  | odl_version_patch  | odl_version_patch_date  | dido_version_major  | dido_version_major_date  | dido_version_minor  | dido_version_minor_date  | dido_version_patch  | dido_version_patch_date  | Sysdatum  | 
 | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | -------  | ------- | 
 |   | ODLMETA | arnoldreinders | Tabel met initiele metagegevens over de tabel metagegevens | ODLMETA | Team DWH | csv | . | A | 9 | 14 | 0 | 0 | 9999-12-31 | 2023-06-01 | 9999-12-31 | 0 | 2024-01-01 09:00:00 | 1 | 2024-01-01 09:00:00 | 0 | 2024-01-01 09:00:00 | 0 | 2024-01-01 09:00:00 | 7 | 2024-01-01 09:00:00 | 0 | 2024-01-01 09:00:00 | 2024-04-11 14:31:03 | 


# **Tabel: bronbestand_datakwaliteit_feit**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLDKF |
| Bronbestand beschrijving | Datakwaliteitscore per bronbestand, voor een specifieke levering per record en attribuut |
| Bronbestand naamconventie | ODLDKF |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 8 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Datakwaliteitscore per bronbestand, voor een specifieke levering per record en attribuut

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| bronbestand_recordnummer | ODLDKF001 | 001 | ODLDKF |  | teller |  |  | bigint | FK | NOT NULL |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Een sequentiële teller van de records die worden ingelezen in deze entiteit | 
| code_bronbestand | ODLDKF002 | 002 | ODLDKF |  | alfanumeriek |  |  | text | FK | NOT NULL |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| row_number | ODLDKF003 | 003 | ODLDKF |  | numeriek |  |  | integer |  | NOT NULL |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Rijnummer in oorspronkelijke data waar de fout werd gevonden | 
| column_name | ODLDKF004 | 004 | ODLDKF |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Naam van de kolom waar de fout werd gevonden | 
| code_attribuut | ODLDKF005 | 005 | ODLDKF |  | alfanumeriek |  |  | text | FK | NOT NULL |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code van attribuut x in het bronbestand. X is gelijk aan het aantal attributen in het bronbestand (zie 'Bronbestand aantal attributen' in 'Meta bronbestand') | 
| code_datakwaliteit | ODLDKF006 | 006 | ODLDKF |  | numeriek |  |  | integer | FK | NOT NULL |  |  | 6 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code ter indicatie van de datakwaliteit van individuele waarde van een attribuut | 
| levering_rapportageperiode | ODLDKF007 | 007 | ODLDKF |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 7 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke beschrijving van de boekings/rapportageperiode (WWYYYY(342023)/MMYYYY(112023)/QQYYYYY(022023)/YYYYYY(232023)) | 
| sysdatum | ODLDKF008 | 008 | ODLDKF |  | datum |  |  | timestamp |  | NOT NULL |  |  | 8 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 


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
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 5 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Tabel met codes omtrent de datakwaliteit

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| code_datakwaliteit | ODLDKC001 | 001 | ODLDKC |  | integer |  |  | integer | PK | NOT NULL |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code ter indicatie van de datakwaliteit van individuele waarde van een attribuut<br >Betekenis van de codes:<br >-3=Bewust de datacontrole uitgezet<br >-2=Import tabel voert geen datacontrole uit<br >-1=Totaal aantal getelde fouten<br >0=Geen fout ontdekt (wordt niet weggeschreven naar report files)<br >1=Valide waarde<br >2=Geen waarde, wel verplicht<br >3=Geen waarde, niet verplicht<br >4=Waarde buiten bereik<br >5=Waarde niet waarschijnlijk<br >6=Waarde geen juist datatype<br >7=Waarde geen juist formaat | 
| datakwaliteit_omschrijving | ODLDKC002 | 002 | ODLDKC |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Omschrijving van de datakwaliteit | 
| datakwaliteit_datum_begin | ODLDKC003 | 003 | ODLDKC |  | datum |  |  | date |  | NOT NULL |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Begindatum waarop de indicatie van de datakwaliteit, de code in combinatie met de omschrijving, actief is | 
| datakwaliteit_datum_einde | ODLDKC004 | 004 | ODLDKC |  | datum |  |  | date |  | NOT NULL |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De laatste datum waarop de indicatie van de datakwaliteit, de code in combinatie met de omschrijving, actief was | 
| sysdatum | ODLDKC005 | 005 | ODLDKC |  | datum |  |  | timestamp |  | NOT NULL |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 



## Data

 | code_datakwaliteit  | datakwaliteit_omschrijving  | datakwaliteit_datum_begin  | datakwaliteit_datum_einde  | sysdatum  | 
 | -------  | -------  | -------  | -------  | ------- | 
 | -3 | Data controle is bewust uitgezet - Geen controles plaatsgevonden | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:04 | 
 | -2 | Tabel - Tabel wordt niet gecontroleerd | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | -1 | Ok - Alle ingelezen waardes zijn valide | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 0 | Valide waarde | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 1 | Domein - Waarde niet in lijst | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 2 | Constraint - Geen waarde, wel verplicht | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 3 | Domein - Waarde ligt niet tussen minimum en maximum | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 4 | Bereik - Waarde buiten bereik | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 5 | Onwaarschijnlijk - Waarde niet waarschijnlijk | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 6 | Datatype - Waarde geen geaccepteerd datatype | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 7 | Formaat - Waarde geen juist formaat | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 
 | 8 | Domein - Waarde voldoet niet aan reguliere expressie | 1970-12-31 | 9999-12-31 | 2024-04-11 14:31:02 | 


# **Tabel: bronbestand_levering_feit**

## Meta-informatie

| Meta attribuut | Waarde 
| ---------- | ------ |
| Code bronbestand | ODLLF |
| Bronbestand beschrijving | Gegevens over iedere levering van het bronbestand |
| Bronbestand naamconventie | ODLLF |
| Bronbestand leverancier | Team DWH |
| Bronbestand formaat | csv |
| Bronbestand decimaal | . |
| Bronbestand frequentielevering | A |
| Bronbestand aantal attributen | 23 |
| Bronbestand gemiddeld aantal records | 12 |
| Bronbestand voorlooprecord | 0 |
| Bronbestand sluitrecord | 0 |
| Bronbestand expiratie datum | 9999-12-31 |
| Bronbestand datum begin | 2023-06-01 |
| Bronbestand datum einde | 9999-12-31 |
| Sysdatum | 2024-04-11 14:31:04 |


## Databeschrijving

Gegevens over iedere levering van het bronbestand

 | Kolomnaam  | Code attribuut sleutel  | Code attribuut  | Code bronbestand  | Leverancier kolomnaam  | Leverancier kolomtype  | Leverancier info 1  | Leverancier info 2  | Datatype  | Keytype  | Constraints  | Domein  | Verstek  | Positie  | Avg classificatie  | Veiligheid classificatie  | Gebruiker info 1  | Gebruiker info 2  | Gebruiker info 3  | Kolom expiratie datum  | Attribuut datum begin  | Attribuut datum einde  | Beschrijving  |
 | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  | -----  |
| levering_rapportageperiode_volgnummer | ODLLF001 | 001 | ODLLF |  | numeriek |  |  | integer | PK | NOT NULL |  |  | 1 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Uniek nummer voor dit record in de tabel | 
| levering_rapportageperiode | ODLLF002 | 002 | ODLLF |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 2 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke beschrijving van de boekings/rapportageperiode (WWYYYY(342023)/MMYYYY(112023)/QQYYYYY(022023)/YYYYYY(232023)) | 
| code_bronbestand | ODLLF003 | 003 | ODLLF |  | alfanumeriek |  |  | text |  | NOT NULL |  |  | 3 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Unieke code voor identificatie van bronbestanden (BGFMHLWD: Bezettinggraad data van FMH voor locatie Leeuwarden). | 
| created_by | ODLLF004 | 004 | ODLLF |  | alfanumeriek |  |  | text |  |  |  |  | 4 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Naam van de gebruiker die de levering aanmaakte | 
| levering_leveringsdatum | ODLLF005 | 005 | ODLLF |  | datum |  |  | date |  | NOT NULL |  |  | 5 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De datum waarop de levering is ontvangen in de staging area | 
| levering_goed_voor_verwerking | ODLLF006 | 006 | ODLLF |  | waar/niet waar |  |  | boolean |  | NOT NULL |  |  | 6 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Indicatie of de levering geschikt is voor verwerking richting Operationele Data-laag | 
| levering_reden_niet_verwerken | ODLLF007 | 007 | ODLLF |  | alfanumeriek |  |  | text |  |  |  |  | 7 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Omschrijving waarom de levering niet geschikt is voor verwerking richting Operationele Data-laag | 
| levering_verwerkingsdatum | ODLLF008 | 008 | ODLLF |  | datum |  |  | date |  |  |  |  | 8 | 1 | 1 | 9999-12-31 |  |  |  | 2023-05-10 | 9999-12-31 | Datum waarop de levering is verwerkt in de Operationele Data-laag | 
| levering_aantal_records | ODLLF009 | 009 | ODLLF |  | integer |  |  | integer |  | NOT NULL |  |  | 9 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Het aantal records dat is geleverd in het bronbestand en is verwerkt in de Operationela Data-laag | 
| config_file | ODLLF010 | 010 | ODLLF |  | text |  |  | text |  | NOT NULL |  |  | 10 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | De configfile die is gebruikt bij het inlezen van deze levering | 
| data_filenaam | ODLLF011 | 011 | ODLLF |  | text |  |  | text |  | NOT NULL |  |  | 11 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Naam van de datafile van deze levering | 
| sysdatum | ODLLF012 | 012 | ODLLF |  | datum |  |  | timestamp |  | NOT NULL |  |  | 12 | 1 | 1 |  |  |  | 9999-12-31 | 2023-05-10 | 9999-12-31 | Datum inlezen data | 


