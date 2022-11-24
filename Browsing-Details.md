# Browsing the Database

# Details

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

The Locality has the following tabs:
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
* Dating Method

In order to provide the proper checks for internal consistency, the data-entry program must know what the basic method(s) were that the researcher used to assign the dates to the locality. There are three choices:
* Basis for Age

The specific basis for an age assignment.
* Fraction of Age

When a (non-absolute) time unit is specified in either of the Basis for Age fields (which see), it may be useful to specify only a fraction of the time represented by the time unit as the age range of the locality. In this way, for example, one can specify "Late Maestrichtian," "Middle Triassic," and so forth. However, this field can also be used more flexibly, to divide any time unit into up to 9999 segments and refer to any one individually.
* Minimum Age

The minimum (= youngest) age that the locality is thought to possess, in millions of years before the present (Ma). Absolute ages are usually expressed as a value +/- an error term; use (value - error term) for Minimum Age. The computer supplies numerical ages automatically for non-absolute ages (see Locality Ages in the Overview; Basis for Age, Fraction of Age, Maximum Age). It is legal for the Minimum Age to be equal to the Maximum Age, but this implies that the age of the locality is known exactly.
* Maximum Age

The maximum (= oldest) age that the locality is thought to possess, in millions of years before the present (Ma). Absolute ages are usually expressed as a value +/- an error term; use (value + error-term) for Maximum Age. The computer supplies numerical ages automatically for non-absolute ages (see Locality Ages in the Overview; Basis for Age, Fraction of Age, Minimum Age). It is legal for the Maximum Age to be equal to the Minimum Age, but this implies that the age of the locality is known exactly.
* Chronostratigraphic Age 

A chronostratigraphic unit, chron, biozone, biostratigraphic unit, etc., to which the locality can be assigned. This term may be identical to a time-unit Bfa field entry, but this field is independent of any of the age fields. Thus, one may record here a time-unit assignment (such as a Land Mammal Age) for a locality that is actually dated using radiometric dates, a floral or faunal affiliation, or an important chronostratigraphic or biostratigraphic correlate that is reflected in neither the age information or the stratigraphic information.
* Age Comment

A field for a comment on the age assignment of the locality, including information relevant to the Dating Method, Bfa, Frac, and Chronostratigraphic Age fields.

### Lithostratigraphy
* Group

The name of the stratigraphic group in which the locality is found. Group, as used here, is the highest of the hierarchical stratigraphic terms: group, formation, member, bed. It should be used flexibly to include appropriate designations for the locality. For example "Newark Supergroup" belongs here, though technically of a higher hierarchical level, because it is more informative than the less well-known corresponding group names.
* Formation

The name of the stratigraphic formation in which the locality is found. "Formation" is the second in the series of hierarchical stratigraphic terms employed here: Group, Formation, Member, Bed. Do not include the word "Formation" as part of the name.
* Member

The name of the member of a formation in which the locality is found. "Member" is the third in the series of hierarchical stratigraphic terms employed here: Group, Formation, Member, Bed. Do not include the word "Member" as part of the name.
* Bed

In the description of the stratigraphic data for the locality, the stratigraphy name of the bed in which the fossils are found. This is the lowest category in the sequence Group, Formation, Member, Bed. As in the case of the others, the term can be interpreted broadly, in order to accommodate designations for lowest-order local stratigraphic units, whether they are formally designated "beds" or not.

### Sample Unit
* Datum Plane

Some localities can be placed in measured sections, their position being expressed as a certain number of meters from a particular datum plane. This field is to contain a short description of that datum plane, in order to interpret the values in the Top of Sample and Bottom of Sample fields.
* Top of Sample Unit (m)

The distance, in meters, from the Datum Plane (which see) to the Top of the fossil sample unit. It may be positive (up) or negative (down) from the datum plane. It is assumed that the fossil deposit will exhibit some thickness; thus this field in concert with the Bottom of Sample Unit field can indicate the thickness of the unit. The Top of Sample Unit may equal the Bottom of Sample Unit if the thickness is negligible in relation to the section, or is unknown or otherwise not recorded.
* Bottom of Sample Unit (m)

The distance, in meters, from the Datum Plane (which see) to the bottom of the fossil sample unit. It may be positive (up) or negative (down) from the datum plane. It is assumed that the fossil deposit will exhibit some thickness; thus this field in concert with the Top of Sample Unit field can indicate the thickness of the unit. The Bottom of Sample Unit may equal the Top of Sample Unit if the thickness is negligible in relation to the whole section, or is unknown or otherwise not recorded.

### Basin information
* Basin

* Subbasin

[Top](#browsing-the-database)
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
