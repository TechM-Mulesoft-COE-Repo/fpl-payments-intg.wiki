description: 
Billing engines send the customer information via nightly feed, Both comes in different formats CSV, XML ... iPAAS will combine both outputs and transform it to be consistent and single format and sends to the vendor.

Flows:
1) Gulf-Customer-Files-Flow.
2) FPL-Customer-Files-Flow.


1) Gulf-Customer-Files-Flow:
                           The Gulf customer files flow will get the csv file form Corresponding source folder and convert into json stranded format and store into destination folder with name and time stamp.    


2) FPL-Customer-Files-Flow: 
                           The FPL customer files flow will get the XML file form Corresponding source folder and convert into json stranded format and store into destination folder with name and time stamp. 
