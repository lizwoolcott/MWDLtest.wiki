## 1. Best Practices for Creating Metadata
### MARC mapping
MARC tags are provided in each table to clarify the type of data contained in a field as well as to
facilitate mapping data from Dublin Core records to MARC records.
### Requirement status
****Required****: Field must be included in record. There are eight required fields:  
* date
* description
* format
* identifier
* rights
* subject
* title
* type

****Mandatory if applicable****: If the data is known, field must be included in record. There are two
mandatory if applicable fields:
* conversionSpecifications
* creator

****Optional****:  Inclusion of field is up to the discretion of the collection manager

### Adding local fields not covered by this profile
This profile does not prohibit collection managers/metadata creators from adding other fields to
their metadata records as needed to serve local needs. Some examples of fields needed locally may
include:
* fields for data specific to a particular discipline or user community
* tags needed for customized searching
* natural language date fields to display unformatted dates
* other optional Dublin Core elements such as audience or bibliographicCitation

### Use of the term “resource”
This profile uses the term resource to refer to the digital resource provided for direct access by users
and described by the metadata record. This resource may be a born‐digital object, a digital object
converted from another digital format, or a digital object converted from a non‐digital format such
as text, taped recordings, slides, film, etc.

### Same field, multiple vocabularies
When an element uses two or more different controlled vocabularies (example: subject using both
Library of Congress Subject Headings and Medical Subject Headings), use a different field for each
vocabulary and identify the vocabulary in the field label ‐‐ e.g., SubjectLCSH or Subject (LCSH), and
SubjectMeSH or Subject (MeSH).

### Additional guidelines
For additional guidelines from the Metadata Task Force, see also the General Guidelines for Digital
Metadata available on the Mountain West Digital Library website at http://mwdl.org.

## 2. Explanation of Table Components

|Element Name|The unique name given to the element within the list of Dublin Core terms or elements namespace|
|------------|-----------------------------------------------------------------------------------------------|
|Label|Commonly assigned name for the field in the metadata record|
|DC Definition|Definition as stated in the DCMI DC Metadata Element set [http://dublincore.org/documents/dces/](http://dublincore.org/documents/dces/) and DCMI Metadata Terms [http://dublincore.org/documents/dcmi‐terms/](http://dublincore.org/documents/dcmi‐terms/)|
|Is Field Required?|Indicates the extent to which this field is required in a record: * Required: Field must be included in record.* Mandatory if applicable: If the data is known, field must be included in record.* Optional: Inclusion of field is up to the discretion of the collection manager.|
|Is Field Repeatable?|“No” indicates a field may occur just once in a single record. “Yes”indicates a field may appear multiple times in a single record.|
|How to Use|Guidelines for what to put into a field and how to enter the data.|
|Refines/Refinement|****Refines**** provides the larger element refined by the element in question. In other words, the element described by a table containing a Refines statement is a sub‐property or child element of a broader, parent element. __Example: The element tableOfContents is a specialized form of the description element. The table for tableOfContents would state: Refines Description in its Refines/Refinement section.__  A single metadata record might contain both a description field and a tableOfContents field. If tableOfContents is mapped to dcterms:tableOfContents as recommended here, when the record is harvested as Qualified Dublin Core, these two elements are harvested as two separate fields and kept distinct. If, however, an aggregator can harvest only simple Dublin Core, then the data in these two fields are combined into a single description field. The tableOfContents data loses its specificity and is mixed in with other description data (i.e., is “dumbed down”). When harvesting is limited to Simple Dublin Core, it may be advisable to omit child elements like tableOfContents rather than dump them into the broader parent element field with other data.   To “omit” an element from a harvest, simply map the field to “none.” ****Refinement**** lists child element(s) that may more finely describe the data contained in the field. __Example: The title table lists in its Refines/Refinement section: Refinement: alternative. Another table profiles the element alternative and indicates in its Refines/Refinement section: Refines title.__ |
|Schemes|Identifies controlled vocabulary or format convention used to structure the data contained in the field; these are called schemes.  For more information about a mentioned scheme, click the scheme name.  Section V: Vocabulary Encoding Schemes of this profile provides tables for the most commonly encountered vocabulary encoding schemes while Section VI: Syntax Encoding Schemes provides tables for format conventions for languages and dates.  The last row of each table provides a link to a list of controlled vocabulary terms or explanation of a format convention such as how to structure dates or language codes.    A few controlled vocabulary schemes do not have tables in this profile; for these, an external link to more information is provided. DC Mapping Lists the Dublin Core element to map to for harvesting purposes.  Some element tables provide two different mappings, one for harvesting using Simple Dublin Core (simple DC) and the other for harvesting using Qualified Dublin Core (QDC).|   
|MARC Mapping|Tag in the MARC record to which this element is normally mapped. This information is provided to help metadata creators conversant in MARC better understand the contents of this field.|


