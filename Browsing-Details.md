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

[Top](#browsing-the-database)
## Arrows
The arrow buttons appear above the details window on all details pages.

![Details page arrows](https://user-images.githubusercontent.com/19990676/203090563-a967ff2c-cc1c-41e4-92ea-cdffe014e59e.png)

Within the different details pages, you can access your search history with the left-hand arrows. Next to these arrows,![Show history list](https://user-images.githubusercontent.com/19990676/203091087-8efd6d29-d076-4f53-90e8-5fb76c832b48.png) Show history button lets you see, and choose all your previous search results.

Right-hand arrows let you navigate between the successive records of the found set (I< = first, < = previous, > = next, >I = last).

[Top](#browsing-the-database)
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

[Top](#browsing-the-database)
## Obligatory information

Locality [name](#name), [country](#country), [coordinates](#coordinates), and [age](#age) are minimum requirements when entering a new locality into NOW.

[Top](#browsing-the-database)
## Locality Age
The **Age** tab contains information on [Age](#age), [Lithostratigraphy](#lithostratigraphy), [Sample Unit](#sample-unit), and [Basin information](#basin-information).

[Top](#browsing-the-database)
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

[Top](#browsing-the-database)
### Lithostratigraphy
* Group

The name of the stratigraphic group in which the locality is found. Group, as used here, is the highest of the hierarchical stratigraphic terms: group, formation, member, bed. It should be used flexibly to include appropriate designations for the locality. For example "Newark Supergroup" belongs here, though technically of a higher hierarchical level, because it is more informative than the less well-known corresponding group names.
* Formation

The name of the stratigraphic formation in which the locality is found. "Formation" is the second in the series of hierarchical stratigraphic terms employed here: Group, Formation, Member, Bed. Do not include the word "Formation" as part of the name.
* Member

The name of the member of a formation in which the locality is found. "Member" is the third in the series of hierarchical stratigraphic terms employed here: Group, Formation, Member, Bed. Do not include the word "Member" as part of the name.
* Bed

In the description of the stratigraphic data for the locality, the stratigraphy name of the bed in which the fossils are found. This is the lowest category in the sequence Group, Formation, Member, Bed. As in the case of the others, the term can be interpreted broadly, in order to accommodate designations for lowest-order local stratigraphic units, whether they are formally designated "beds" or not.

[Top](#browsing-the-database)
### Sample Unit
* Datum Plane

Some localities can be placed in measured sections, their position being expressed as a certain number of meters from a particular datum plane. This field is to contain a short description of that datum plane, in order to interpret the values in the Top of Sample and Bottom of Sample fields.
* Top of Sample Unit (m)

The distance, in meters, from the Datum Plane (which see) to the Top of the fossil sample unit. It may be positive (up) or negative (down) from the datum plane. It is assumed that the fossil deposit will exhibit some thickness; thus this field in concert with the Bottom of Sample Unit field can indicate the thickness of the unit. The Top of Sample Unit may equal the Bottom of Sample Unit if the thickness is negligible in relation to the section, or is unknown or otherwise not recorded.
* Bottom of Sample Unit (m)

The distance, in meters, from the Datum Plane (which see) to the bottom of the fossil sample unit. It may be positive (up) or negative (down) from the datum plane. It is assumed that the fossil deposit will exhibit some thickness; thus this field in concert with the Top of Sample Unit field can indicate the thickness of the unit. The Bottom of Sample Unit may equal the Top of Sample Unit if the thickness is negligible in relation to the whole section, or is unknown or otherwise not recorded.

[Top](#browsing-the-database)
### Basin information
* Basin

* Subbasin

[Top](#browsing-the-database)
## Locality Locality
The **Locality** tab contains information on [Name](#name), [Latitude & Longitude](#latitude-&-longitude), [Locality](#locality), [Synonyms](#synonyms), and [Status](#status).
### Name
* Name
The name of a locality and known synonyms. This may be a string of any letters or numbers, not exceeding 30 characters in length. (Abbreviate if necessary.) The database actually keeps track of each locality by its unique ID number (LID) which the computer assigns upon the initial entry of a locality to the database. Thus, there is no requirement for locality names to be unique. Their only function is as useful information. If the locality goes by more than one name in the literature or museum collections, try to choose the most well-known or distinctive designation for it, and include the other name(s) in the Synonyms List for the locality.
### Latitude & Longitude
* Latitude

Latitude and longitude can be given either in degrees, minutes and seconds (dms) or in degrees with decimals (dec). The user interface fills automatically corresponding dms or dec fields and its therefore not necessary to know the coordinates in both of the coordinate systems.
* Longitude

Latitude and longitude can be given either in degrees, minutes and seconds (dms) or in degrees with decimals (dec). The user interface fills automatically corresponding dms or dec fields and its therefore not necessary to know the coordinates in both of the coordinate systems.
* Approximate Coordinates


### Locality
* Country

The country where the locality is found.
* State

The state or province (or other first-order national subdivision) where the locality is found.
* County

The county or parish (or other second-order national subdivision) where the locality is found. For U.S. counties, do not include an abbreviation for (or the word) "county" as part of the name.
* Detail

Any relevant details about the geographical location of the locality, or peculiarities of its situation. Examples: "Road cut 6 km west of Dirtville," "Within Badlands National Park," "Acme Corp. strip mine # 47."
* Site Area

The approximate area covered by the actual fossil site. See also the General Locality? field.
* General Locality

In some cases, there may be several specific localities in an area, but in addition important information and/or specimens may be known from the area that cannot be associated with any particular one. (For example, museum collections may contain specimens from the area collected before detailed records were kept, or ones that for various reasons no longer have sufficient information.) It is possible to create a new locality and designate it as a "general" locality. A general locality is defined as a locality in the database that contains within its area other localities recorded separately in the database. A general locality can thus "hold" information not recordable in any of the various other primary localities. The nature of the general locality can be described in the appropriate comment fields. Most localities will not be general localities. See also Site Area.
* Plate


### Synonyms
* Synonym


### Status
* Status
Every species or locality record in the Database at any moment is assigned a status, which indicates the level of access permitted to that record. Currently, the value "public" indicates that the record is essentially "public domain" and will be made available without restriction in the public domain version of the ETE Database. The value "private" indicates that the record will be accessible only to those researchers who have access to the ongoing working database. Records will ordinarily be entered with "private" status until the members of the Project (q.v.) that has generated them releases them to the public. The Data Coordinator (q.v.) for each record is ultimately responsible for any changes in its status. Additional values for status may eventually be added if it becomes necessary to specify in finer detail the access level of an entity.

[Top](#browsing-the-database)
## Locality Species
The **Species** tab shows all species associated with the locality. Click on the column headers to sort. Click on the ">" button next to a taxon to view a full record (all taxonomic information, locality occurrences, etc.) of each species present.

[Top](#browsing-the-database)
## Locality Lithology
The **Locality Lithology** tab contains information on [Lithology](#lithology), [Sedimentary Environment](#sedimentary-environment), [Sed Structures & Taphonomic Detail](#sed-structures-&-taphonomic-detail), [Depositional Context](#depositional-context).

### Lithology
* Rock Type

A single term describing the general rock type in which the fossils are found. For clastic sediments, this is one of the usual grain-size descriptors. However, other major lithological types are also to be entered here. [The current list may not be complete.]
* Short Descriptor

Most lithologies can be succinctly described by a general rock type (such as is entered in the Rock Type field) in conjunction with one or two adjectives (calcareous sandstone; grey laminated shale; red mudstone). Enter these adjectives here. Further detail can be entered in the Lithology Comments field. See also the Sedimentary Structures and Taphonomic Detail List.
* Comments

Miscellaneous short description of the lithology of the locality and the fossil-bearing deposit in particular. Restricted to a few words. See also Rock Type and Short Descriptor.

### Sedimentry Environment
* General

The general sedimentary environmental setting of the locality. This can be augmented by more detailed description in Sedimentary Environment 2, Event/Circumstance, and Sedimentary Environment Comments (which see). Lakes ('lacustrine') are divided into large and small. See Behrensmeyer and Hook, et al. (1992) for more detailed discussion of sedimentary environments for terrestrial fossil assemblages.
* Specific

The specific sedimentary environment of the locality. These entries are meant to be hierarchically subordinate to Sedimentary Environment 1. Most terms are self-evident. Explanations of a few are given below. See Behrensmeyer and Hook, et al. (1992) for more detailed discussion of sedimentary environments for terrestrial fossil assemblages. See also Sedimentary Environment 1, Event/Circumstance and Sedimentary Environment Comments.
* Event / Circumstance

Within a particular sedimentary environment, there may be more specific events or circumstances associated with the formation of the fossil deposit. See also Sedimentary Environment 1, Sedimentary Environment 2, Sedimentary Environment Comments.
* Comments

Brief comments on the sedimentary environment, augmenting the other sedimentary environment fields. See also Sedimentary Environment 1, Event/Circumstance, and Sedimentary Environment 2.

### Sed Structures & Taphonomic Detail

### Depositional Context
* Depo Context 1
* Depo Context 2
* Depo Context 3
* Depo Context 4
* Comments

[Top](#browsing-the-database)
## Locality Taphonomy
The **Locality Taphonomy** tab contains information on [Fossil Assemblage](#fossil-assemblage), [Taphonomy](#taphonomy), [Collecting Methods](#collecting-methods).

[Top](#browsing-the-database)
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

[Top](#browsing-the-database)
## Locality Ecometrics
The **Locality Ecometrics** tab contains information on Ecometrics.

[Top](#browsing-the-database)
## Locality Archaeology
The **Locality Archaeology** tab contains information on Archaeology.

[Top](#browsing-the-database)
## Locality Museums
The **Museums** tab shows all museums with specimens associated with the locality. Click on the ">" button next to a record to view the full record

[Top](#browsing-the-database)
## Locality Projects
The **Projects** tab shows all projects associated with the locality. Click on the ">" button next to a record to view the full record

[Top](#browsing-the-database)
## Locality Updates
The **Updates** tab shows all updates to data for this record, sorted by date.
