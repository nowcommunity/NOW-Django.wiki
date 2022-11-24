# Browsing the Database - Details

## Navigation Bar

The navigation bar appears in the left window next to the Locality, Species and References list pages.

<table>
    <tbody>
        <tr>
            <td rowspan=4><img title="Navigation Bar" alt="Navigation Bar" src="https://user-images.githubusercontent.com/19990676/203082989-e92ee319-f38c-4cc5-b7f2-692971b1e24a.png"></td>
            <td rowspan=1><img title="Locality" alt="Locality" src="https://user-images.githubusercontent.com/19990676/203082989-e92ee319-f38c-4cc5-b7f2-692971b1e24a.png"></td>
            <td>goes to the Locality Page.</td>
        </tr>
        <tr>
            <td rowspan=1><img title="Species" alt="Species" src="https://user-images.githubusercontent.com/19990676/203083143-703afccf-f003-4bb3-a639-98f1775fadf0.png"></td>
            <td>goes to the Species Page.</td>
        </tr>
        <tr>
            <td rowspan=1><img title="Reference" alt="Reference" src="https://user-images.githubusercontent.com/19990676/203083272-e5b58024-59c3-436f-a5ac-b6c3e6aa7931.png"></td>
            <td>goes to the Reference Page.</td>
        </tr>
        <tr>
            <td rowspan=1><img title="Time Units" alt="Time Units" src="https://user-images.githubusercontent.com/19990676/203083364-368b1816-f039-4da5-8b9b-9bdcf7a40aaa.png"></td>
            <td>goes to the Time Units Page.</td>
        </tr>
    </tbody>
</table>
Greyed-out buttons are not available when browsing without edit permissions.

## Arrows
The arrow buttons appear above the details window on all details pages.

![Details page arrows](https://user-images.githubusercontent.com/19990676/203090563-a967ff2c-cc1c-41e4-92ea-cdffe014e59e.png)

Within the different details pages, you can access your search history with the left-hand arrows. Next to these arrows,![Show history list](https://user-images.githubusercontent.com/19990676/203091087-8efd6d29-d076-4f53-90e8-5fb76c832b48.png) Show history button lets you see, and choose all your previous search results.

Right-hand arrows let you navigate between the successive records of the found set (I< = first, < = previous, > = next, >I = last).

## Locality
Details of the selected locality are displayed in the right window. The total number of records displayed (found set) are those found by the search performed in the list.

![image](https://user-images.githubusercontent.com/19990676/203093651-0d3eeb2f-b3c1-4f7b-a804-2e4cfea79075.png)

The top of the record displays the Locality ID, the locality name and the country. Below are the latitude and longitude in degrees, minutes and seconds, and the locality's age.

The Locality has eleven tabs:
[Age](#locality-age), 
[Locality](#locality-locality), 
[Species](#locality-species), 
[Lithology](#locality-lithology), 
[Taphonomy](#locality-taphonomy), 
[Climate](#locality-climate), 
[Ecometrics](#locality-ecometrics), 
[Archaeology](#locality-archaeology), 
[Museums](#locality-museums), 
[Projects](#locality-projects), and 
[Updates](#locality-updates).

## Obligatory information

Locality [name](#name), [country](#country), [coordinates](#coordinates), and [age](#age) are minimum requirements when entering a new locality into NOW.

## Locality Age
The **Age** tab contains information on [Age](#age), [Lithostratigraphy](#lithostratigraphy), [Sample Unit](#sample-unit), and [Basin information](#basin-information).

### Age
The age of the locality with the highest degree of accuracy possible. Time units (MN, Nalma, etc) can also be used and can be searched for within the system. Please avoid inappropriate use of time units, e.g. NALMA or MN units for Chinese localities, and instead use actual age or regional mammal stages. If you are uncertain of the best approach for your locality, please contact the appropriate stratigraphic coordinator or the main coordinator. 
* Maximum Age must be a positive real value.
* Minimum Age must be a positive real value.
* Basis for Age: Absolute for the minimum row must be set.
* Basis for Age: Absolute for the maximum row must be set.
* Basis for Age: Time Unit for the minimum row must be selected.
* Basis for Age: Time Unit for the maximum row must be selected.

## Locality Locality
The **Locality** tab contains information on [Name](#name), [Latitude & Longitude](#latitude-&-longitude), [Locality](#locality), [Synonyms](#synonyms), and [Status](#status).
### Name
The name of a locality and known synonyms. The design of the database allows a locality to be searched for under any of its known names. The primary locality name must be unique, but a synonym may be used for multiple localities.
### Country
Country must be selected from the provided dropdown
### Coordinates
Latitude and longitude can be given either in degrees, minutes and seconds (dms) or in degrees with decimals (dec). The user interface fills automatically corresponding dms or dec fields and its therefore not necessary to know the coordinates in both of the coordinate systems.
* Latitude dms must be entered with positive numbers in format DD MM SS N or DD MM SS S where DD is 0 - 90, MM 0 - 59, SS 0 - 59 and N and S are compass directions for North or South.
* Longitude dms must be entered with positive numbers in format DDD MM SS E or DDD MM SS W where DDD is 0 - 180, MM 0 - 59 and SS 0 - 59 and E and W are compass directions for East or West.
* Latitude dec must be a positive or negative real number ranging from 0 to 90, northern latitudes are positive and southern latitudes are negative.
* Longitude dec must be a positive or negative real number ranging from 0 to 180, eastern longitudes are positive and western longitudes are negative.

Mark coordinates as it is written in your reference. If no coordinates are mentioned, please use the coordinates of a known landmark (i.e. a city or village) nearby. To find the coordinates of this landmark, please use the 'Get Coordinates' functionality. The coordinates are important because the database has a map-based user interface, and localities without (or with grossly incorrect) coordinates are lost to the analyses.

## Locality Species
The **Species** tab shows all species associated with the locality. Click on the column headers to sort. Click on the ">" button next to a taxon to view a full record (all taxonomic information, locality occurrences, etc.) of each species present.

## Locality Lithology
The **Locality Lithology** tab contains information on [Lithology](#lithology), [Sedimentary Environment](#sedimentary-environment), [Sed Structures & Taphonomic Detail](#sed-structures-&-taphonomic-detail), [Depositional Context](#depositional-context).

### Sedimentary Environment
* General

Emphasise this level.
* Specific

Include if well documented. Probably too fine a classification for most analyses.

## Locality Taphonomy
The **Locality Taphonomy** tab contains information on [Fossil Assemblage](#fossil-assemblage), [Taphonomy](#taphonomy), [Collecting Methods](#collecting-methods).

## Locality Climate
The **Locality Climate** tab contains information on [Environment](#environment), [Environment & Vegetation Detail](#environment-&-vegetation-detail), [Season](#season), [Vegetation](#vegetation), [Plant Sites](#plant-sites), [Pollen Record](#pollen-record).

### Environment
* Climate Type

The general inferred climatic regime of the locality. Include especially when not based on the mammal fauna.
### Vegetation
* Biome

Use in combination with Climate Type to create entities such as "temperate coniferous forest" or "tropical savanna" (in our usage, the latter has woodland to grassland).

### Season
* Seasonality

Include if based on good evidence (non-mammalian). A very difficult but potentially very important field.

## Locality Ecometrics
The **Locality Ecometrics** tab contains information on Ecometrics.

## Locality Archaeology
The **Locality Archaeology** tab contains information on Archaeology.

## Locality Museums
The **Museums** tab shows all museums with specimens associated with the locality. Click on the ">" button next to a record to view the full record

## Locality Projects
The **Projects** tab shows all projects associated with the locality. Click on the ">" button next to a record to view the full record

## Locality Updates
The **Updates** tab shows all updates to data for this record, sorted by date.
