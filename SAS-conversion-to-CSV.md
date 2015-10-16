Q: Does anyone have a complete program and documentation to convert NHANES data from the binary format into CSV?
* (Alternatively it would be useful for NHANES to convert all its files to text format so that they are readable by programs without having to have a specialized semi-proprietary Windows-only Operating-System-specific program.)

A: You can use the SAS Universal Viewer to do it, but I'm not a fan, as it seems to throw in dummy records at the end.  Stata will read XPT files, if you have it available.  That's what my students wound up doing last summer.

Here a link to the SAS Universal Viewer:
http://support.sas.com/software/products/univiewer/
It is freeware -- but it might in fact be the 'specialized semi-proprietary Windows-only
Operating-System-specific program' about which you write.  :-)

And I do agree with the sentiment that having these files in the simplest possible format would best serve the needs of the community.  Comma-delimited or tab-delimited; why not!?


-----
As a SAS user I appreciate being able to download the more sophisticated SAS transport files which provide variable labels, data type (character or numeric), length, and format. It’s pretty time consuming to have to do that and a waste of time since CDC has already developed the SAS datasets for cleaning etc. 

So I would object to only getting data in delimited text format. I have no objection to NHANES providing text files as well as SAS transport files.
-----
I initially tried StatTransfer to make CSV from a SAS file (and other binary stat software formats), but ended up not using it. It works, but I was expecting something better.

Then I tried SAS Viewer. SAS Viewer is pretty limited, and requires manual control (StatTransfer can be run from a script). But it seems to work well for creating a delimited file from a SAS file, and I did not need to automate the task. I never ran into extra records, but I appreciate the other poster mentioning that, I will be extra careful to double-check in the future. I don't recollect if SAS Viewer saves as TSV or CSV. Also, I see there is "SAS Universal Viewer" and older "SAS System Viewer". I'm not sure which I use (do not have access right now).

You might run into a problem that the NHANES data dictionary is more difficult to match up with the delimited file than the SAS file, especially as obviously the SAS file has much metadata built in. This was mentioned in another answer. But in my experience the delimited file has been useable, and the advantages far outweigh the inconvenience (at least for what I was doing). Obviously, if one is using SAS to analyze the data, there is no point converting...

To make the data dictionary match well, and also for what you mention about proprietary format, it seems much better (IMO) to provide the data in text format in addition to binary format. And think of future generations! SAS and other such binary formats will certainly some day disappear and all those binary data files may well be unreadable. I don't think text format will go away any time soon.

I somewhat prefer fixed column format over delimited, and I have seen more large data sets provided in fixed column than delimited. SAS Viewer does not make fixed column format, to my recollection.

I think the original poster was looking for a free or open source approach that would work on multiple platforms. For example, SAS Universal Viewer does not work on Mac OS (this may have changed). Stat/Transfer does work on a Mac, but requires a license. 

The only thing I can think of would be to use the "foreign" package in R, which can import SAS transport files and then export them as CSV files. This doesn't preserve labels and does a few strange things to the treatment of missing values (which can easily be handled in whatever stats package will be used), but it is free. 

```
library(foreign)
mydata <- read.xport(("/DIRECTORY/filename.xpt"))
write.csv(mydata, file = "/DIRECTORY/filename.csv", row.names = FALSE)
```

----------------------
I have downloaded most of NHANES and have converted it to a JMP PRO File 
------------------
If you have access to "StatTransfer" or something like it,  you can transfer proprietary system files (from SAS, stata, SPSS) to Excel and then save the *xls file to a *.csv.  However StatTransfer is not open source.

So, here's another solution:

http://r.789695.n4.nabble.com/SAS-to-R-if-you-don-t-have-a-SAS-license-td843777.html
------------------

I have used R to do this for NHANES files (open source and available for Mac)

This bit should get you started: http://www.statmethods.net/input/importingdata.html 

```
# in R 
library(Hmisc)
mydata <- sasxport.get("file.xpt")
# character variables are converted to R factors
```

-------------------------------


small xpt files are easily readable by both non-proprietary software and non-windows operating systems

here are complete instructions about how to work with nhanes in R
to solve your specific problem, run this script up to line 138, then run the command

```
write.csv( NHANES.0506.demographics.df , "c:/my directory/file.csv" )
```

if you don't care to learn R, #041 on twotorials.com is a two-minute video detailing how to run someone else's code
hth :)
----
Funny this should come up - I've been working on this in the past few days.  I'm not a SAS guy, so I prefer to monkey around with the data in Excel.  Here's the format of the code I used to extract some data across several years, and dump it out as a tab-delimited text file, which is amenable to being opened in pretty much any other program:

Obciously, you can replace my directory structure with your own

```
libname NHANES "Z:\NHANES\NHANES IV\Working Files (NHANES Library in SAS)";

libname TEMP xport "Z:\NHANES\NHANES IV\2005-2006\Questionnaire\SAS Files\KIQ_U_D.xpt"; proc copy in=TEMP out=NHANES; run; libname TEMP xport "Z:\NHANES\NHANES IV\2007-2008\Questionnaire\SAS Files\KIQ_U_E.xpt"; proc copy in=TEMP out=NHANES; run; libname TEMP xport "Z:\NHANES\NHANES IV\2009-2010\Questionnaire\SAS Files\KIQ_U_F.xpt"; proc copy in=TEMP out=NHANES; run;

data NHANES.ExtractedAndMerged;
set NHANES.KIQ_U_D (keep= SEQN KIQ025) NHANES.KIQ_U_E (keep= SEQN KIQ025) NHANES.KIQ_U_F (keep= SEQN KIQ025); run;

PROC EXPORT DATA= NHANES.Extractedandmerged 
            OUTFILE= "Z:\NHANES\NHANES IV\Working Files (NHANES Library in SAS)\Extracted Data for Import Into Excel.txt" 
            DBMS=TAB REPLACE;
     PUTNAMES=YES;
RUN;
```

Stat/Transfer will convert a SAS transport file into an ASCII comma delimited (CSV) file in a matter of minutes.


--------------------

You can obtain a free program from SAS called the universal viewer which will allow you to view  SAS datasets in the XPT format and to copy data into Excel or other programs or to save the data as a csv file.

http://support.sas.com/software/products/univiewer/#s1=1
-----------------------
There is a program called StatTransfer -- I know it easily converts SAS/STATA/SPSS (which is the .csv data) - almost certainly does binary to csv.

----
after you convert to SAS dataset  from transport file then you have to use either export option in the file menu or proc export procedure.

Here is an example code:

```
libname diet "F:\Dietary_NHANES";
libname dm1  xport  "F:\Dietary_NHANES\demo_F.xpt";

 data demo_0910;
 set dm1.demo_F;
 run;

proc export data= demo_0910;
   outfile='F:\ Dietary_NHANES \demographic.csv'
   dbms=csv
   replace;
run;
```
