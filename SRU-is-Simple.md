_**This page illustrates how simple SRU is.  Click on the links below for a demonstration; each link is an SRU URL representing an SRU request. Clicking on the link will result in the corresponding SRU response.**_

 1. Start with an Explain request.
	 [http://lx2.loc.gov:210/LCDB](http://lx2.loc.gov:210/LCDB)

The Explain record for an SRU server is an XML document that explains features, defaults, etc. It may be used by a client 
to self-configure and allow it to fully interoperate with the server. 

As an example, for the above server/database (http://lx2.loc.gov:210/LCDB) you can see that "title" is a supported index, within context set "dc". That means that the query "dc.title=<search term>" is supported. This is used in step 6 below.
Advanced clients may use Explain information in more sophisticated ways, but this is not strictly necessary. Most clients don't rely on Explain.

 2. Next, a simple search for the term "United+States+Department+of+Agriculture".
	 [http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture](http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture)

For this SRU request, no records are requested in the response. The response shows that there are 2492 records containing the term "United+States+Department+of+Agriculture". (This is subject to change.)

 3. Now the user wants to see the first of the 2492 records.

[http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture&maximumRecords=1](http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture&maximumRecords=1)

The response includes a single record -- a marcxml record.  Note that the request does not specify a particular schema for the record-to-be-retrieved, and so the default, marcxml, is used.

4. Retrieve the same record, different schema -- DC.

[http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture&maximumRecords=1&recordSchema=dc](http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture&maximumRecords=1&recordSchema=dc)

Again the response includes a single record -- this time a DC record.  Note that DC is one of the supported-schemas listed in the Explain record.

5. Retrieve the next five records, this time, MODS records:

[http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=United+States+Department+of+Agriculture&startRecord=2&maximumRecords=5&recordSchema=mods](http://lx2.loc.gov:210/lcdb?%20version=1.1&operation=searchRetrieve&%20query=United+States+Department+of+Agriculture&startRecord=2&maximumRecords=5&recordSchema=mods)

6. This request says start with record 2 and return five records. The response includes five MODS records, each wrapped with a `<recordPostition>`, two through six.

Search for "United+States+Department+of+Agriculture" in the title.

[http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=dc.title=United+States+Department+of+Agriculture](http://lx2.loc.gov:210/lcdb?version=1.1&operation=searchRetrieve&query=dc.title=United+States+Department+of+Agriculture)

This query turned up 1928 records (as in step 2, the number is subject to change).
sru home » sru simple

###### Adpated search guide from [The Library of Congress](http://www.loc.gov) » [Standards](http://www.loc.gov/standards/) » [SRU](https://www.loc.gov/standards/sru/index.html)