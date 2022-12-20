# Reference
Details of the selected Reference are displayed in the right window. The total number of records displayed (found set) are those found by the search performed in the list.

The top of the record displays the Reference ID. Below is the citation.

The Reference has the following tabs:
[Reference Details](#species-reference details), 
[Locality](#species-locality), and 
[Species](#species-species).

![image](https://user-images.githubusercontent.com/19990676/208680605-bda668dd-b4bc-482a-bf7b-2fca02ad6713.png)


## Obligatory information

Book must have Authors, Editors or Series Editors and surname and initials fields must be set.

Book Chapter must have Authors, Editors or Series Editors and surname and initials fields must be set.

Conference Proceeding must have Authors, Editors or Series Editors and surname and initials fields must be set.

Editing must have Authors and surname and initials fields must be set.

Electronic Citation must have Authors or Editors and surname and initials fields must be set.

Internet Communication must have Sender or Recipient and surname and initials fields must be set.

Journal must have Authors or Editors of Issue and surname and initials fields must be set.

Manuscript must have Authors, Editors or Series Editors and surname and initials fields must be set.

Notes must have Authors and surname and initials fields must be set.

Personal Communication must have Authors or Recipients and surname and initials fields must be set.

Report must have Authors, Editors or Series Editors and surname and initials fields must be set.

Thesis/Dissertation must have Authors and surname and initials fields must be set.

Undefined must have authors_primary, authors_secondary or authors_series and surname and initials fields must be set.

Unpublished Work must have Authors, Editors or Series Editors and surname and initials fields must be set.

[Top](#Reference)
# Reference Reference Details
The **Reference Details** tab contains information on [Reference Details](#reference-details).

[Top](#Reference)
## Reference Details
### Reference Type

**Allowed values**
* 2 /Book
* 3/Book Chapter
* 5/Conference Proceeding
* 13/Editing
* 6/Electronic Citation
* 7/Internet Communication
* 1/Journal
* 11/Manuscript
* 12/Notes
* 10/Personal Communication
* 8/Report
* 4/Thesis/Dissertation
* 14/Undefined
* 9/Unpublished Work

Table 1. Fields used for various Reference Types.
|                   | Book | Book Chapter | Conference Proceeding | Editing | Electronic Citation | Internet Communication | Journal | Manuscript | Notes | Personal Communication | Report | Thesis/Dissertation | Undefined | Unpublished Work  |
|-------------------|------|--------------|-----------------------|---------|---------------------|------------------------|---------|------------|-------|------------------------|--------|---------------------|-----------|-------------------|
| Abstract          | 1    | 1            | 1                     |         | 1                   |                        | 1       |            |       |                        | 1      | 1                   | 1         | 1                 |
| Access Date       |      |              |                       |         | 1                   |                        |         |            |       |                        |        |                     |           |                   |
| Authors           | 1    | 1            | 1                     | 1       | 1                   |                        | 1       | 1          | 1     | 1                      | 1      | 1                   |           | 1                 |
| authors_primary   |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| authors_secondary |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| authors_series    |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| Book Title        |      | 1            |                       |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| Chapter No        |      | 1            |                       |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| Chapter Title     |      | 1            |                       |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| City              | 1    | 1            | 1                     |         |                     |                        | 1       |            |       |                        |        |                     |           |                   |
| Date              |      |              |                       | 1       |                     |                        |         | 2          | 1     |                        |        |                     |           |                   |
| Date of Message   |      |              |                       |         |                     | 1                      |         |            |       |                        |        |                     |           |                   |
| Date Sent         |      |              |                       |         |                     |                        |         |            |       | 1                      |        |                     |           |                   |
| date_primary      |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| date_secondary    |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| Degree            |      |              |                       |         |                     |                        |         |            |       |                        |        | 1                   |           |                   |
| Edition           | 1    | 1            | 1                     |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| Editors           | 1    | 1            | 1                     |         | 1                   |                        |         | 1          |       |                        | 1      |                     |           | 1                 |
| Editors of Issue  |      |              |                       |         |                     |                        | 1       |            |       |                        |        |                     |           |                   |
| End Page                |      | 1            | 1                     |         |                     |                        | 1       |            |       |                        | 1      |                     | 1         |                   |
| exact_date              |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| gen_notes               |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| Initials                | 3    | 3            | 3                     | 1       | 2                   | 2                      | 2       | 3          | 1     | 2                      | 3      | 1                   | 3         | 3                 |
| Institution             |      |              |                       |         |                     |                        |         |            |       |                        |        | 1                   |           |                   |
| ISBN                    | 1    | 1            |                       |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| ISSN/ISBN               |      |              |                       |         |                     |                        | 1       |            |       |                        |        |                     |           |                   |
| issn_isbn               |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| Issue                   |      |              |                       |         |                     |                        | 1       |            |       |                        |        |                     | 1         |                   |
| Journal                 |      |              | 1                     |         |                     |                        | 1       |            |       |                        |        |                     | 1         |                   |
| Language                | 1    | 1            | 1                     |         | 1                   | 1                      | 1       | 1          |       | 1                      | 1      | 1                   | 1         | 1                 |
| Last Update (Day Month) |      |              |                       |         | 1                   |                        |         |            |       |                        |        |                     |           |                   |
| Last Update (Year)      |      |              |                       |         | 1                   |                        |         |            |       |                        |        |                     |           |                   |
| misc_1                  |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| misc_2                  |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| No of Pages             | 1    |              |                       |         |                     |                        |         |            |       |                        |        | 1                   |           |                   |
| Notes                   | 1    | 1            | 1                     | 1       | 1                   | 1                      | 1       | 1          | 1     | 1                      | 1      | 1                   |           | 1                 |
| Organisation            |      |              |                       |         | 1                   |                        |         | 1          |       |                        |        |                     |           | 1                 |
| Pub Place               |      |              |                       |         |                     |                        |         |            |       |                        | 1      |                     | 1         |                   |
| Publication Year    |      |              | 1                     |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| Publisher           | 1    | 1            | 1                     |         |                     |                        | 1       |            |       |                        | 1      |                     | 1         |                   |
| Recipient           |      |              |                       |         |                     | 1                      |         |            |       |                        |        |                     |           |                   |
| Recipients          |      |              |                       |         |                     |                        |         |            |       | 1                      |        |                     |           |                   |
| Recipient's e-mail  |      |              |                       |         |                     | 1                      |         |            |       |                        |        |                     |           |                   |
| Reference Type      | 1    | 1            | 1                     | 1       | 1                   | 1                      | 1       | 1          | 1     | 1                      | 1      | 1                   | 1         | 1                 |
| Report Name         |      |              |                       |         |                     |                        |         |            |       |                        | 1      |                     |           |                   |
| Report Number       |      |              |                       |         |                     |                        |         |            |       |                        | 1      |                     |           |                   |
| Sender              |      |              |                       |         |                     | 1                      |         |            |       |                        |        |                     |           |                   |
| Sender's e-mail     |      |              |                       |         |                     | 1                      |         |            |       |                        |        |                     |           |                   |
| Series Editors      | 1    | 1            | 1                     |         |                     |                        |         | 1          |       |                        | 1      |                     |           | 1                 |
| Series Title        | 1    | 1            | 1                     |         |                     |                        | 1       | 1          |       |                        | 1      |                     |           | 1                 |
| Start Page          |      | 1            | 1                     |         |                     |                        | 1       |            |       |                        | 1      |                     | 1         |                   |
| Subject             |      |              |                       |         |                     | 1                      |         |            | 1     |                        |        |                     |           |                   |
| Surname             | 3    | 3            | 3                     | 1       | 2                   | 2                      | 2       | 3          | 1     | 2                      | 3      | 1                   | 3         | 3                 |
| Title               | 1    |              | 1                     | 1       | 1                   |                        | 1       | 1          |       |                        | 1      | 1                   |           | 1                 |
| Title of Conference |      |              | 1                     |         |                     |                        |         |            |       |                        |        |                     |           |                   |
| Title of Issue      |      |              |                       |         |                     |                        | 1       |            |       |                        |        |                     |           |                   |
| title_primary      |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| title_secondary    |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| title_series       |      |              |                       |         |                     |                        |         |            |       |                        |        |                     | 1         |                   |
| Type               |      |              |                       |         |                     |                        |         |            |       | 1                      |        |                     |           |                   |
| Volume             | 1    | 1            | 1                     |         |                     |                        | 1       |            |       |                        |        |                     | 1         |                   |
| Web/URL            | 1    | 1            | 1                     |         | 1                   |                        | 1       |            |       |                        | 1      | 1                   | 1         | 1                 |
| Year               | 1    | 1            |                       | 1       |                     | 1                      | 1       |            | 1     | 1                      | 1      | 1                   |           | 1                 |
| Year of Conference |      |              | 1                     |         |                     |                        |         |            |       |                        |        