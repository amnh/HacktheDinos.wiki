###Crowdsourcing System To Catalog The World Famous Frick Collection

####Background

Half of fossil mammal collection is Frick collection

World famous

Not catalog into the AMNH system

Frick Shipping Records - Frick number is a 3 part number

[Location]-[Numbers Indicating Box]-[Unique Specimen Number]

Partial list of possible locations (AINS, A, CLAR, S)

Example: AINS-12-3456

As an item is requested, a number is assigned

The fields of data that appear in the horizontal section at the top of the page refer to every specimen listed on the page below. The Frick shipping number needs to be created from a letter code that we would provide (it doesn’t appear on the page), the box number on the upper right of the page and the individual number in the "Field No." column. So If I told you the letter code for this record was A, then for the specimen listed next to the Field No 88, the Frick shipping number would be A-5-88. The columns/fields we would need out of this project (for every specimen listed on the page) would be:

* Frick shipping number - this should be parsed into three parts
* AMNH catalog number (e.g. F:AM 42326) - this should be parsed into two parts: F:AM and 42326
* Shipping point
* Collector - parsed into first and second names
* Date recorded
* Date
* Season at 
* Description (called Specimen on the page)

####Solutions

* Text recognition - has OCR improved? Or Crowdsourcing (also sensitive location data)
* Detect Handwritten or typewritten; red marks in it to recognize - or starts with F:AM

####Resources

* [Sample Frick shipping record](https://github.com/amnh/HacktheDinos/blob/master/challenges/Frick-Fossil-Finder/images/FrickShippingRecords.pdf)
* [Protocol for data entry](https://github.com/amnh/HacktheDinos/blob/master/documents/DataEntryProtocol.pdf)
* [Official CAPTCHA site](http://www.captcha.net/)