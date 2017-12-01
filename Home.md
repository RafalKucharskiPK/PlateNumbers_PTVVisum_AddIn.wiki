## APNR 
Welcome to Automatic Plate Number Recognition support by intelligent-infrastructure.

## Main functionalities:
APNR:
- works as a script run from Visum 12 script menu,
- uses data from Visum network,
- uses data and parameterization from Visum predefined Count Location (CL) objects,
- imports and process APNR data from ASCII files.
- works in acceptable calculation times for 250 000 APNR records (~0,3s per database query)
- generates virtual traffic assignment zones based on topology of network and CLs.
- provides advanced queries to APNR database (i.e. list of trucks which have passed between two count locations between 7am and 8am)
- user friendly GUI shows clearly all required data in tables, lists and plots.
- shows results as a plot of travel times, traffic volumes, histogram of travel times etc.
- transfers calculations results to Visum both in form of detected pathsets and demand matrix.
- handles with detection errors (unread plates) and summarizes unread observations.
- calculates basic characteristics based on Visum network and Count Locations:
        - Distances
        - Free flow and congested travel times
        - Impedance
        - Visum flow bundle Volume between two Count Locations
        - export data to Excel 
Dependencies 
To work with APNR you need to have PTV Visum installed full python installation (If During installation of PTV Visum you disabled options to install Python25, PythonWin, Python Collection, etc.- script will most likely not work.)
Additionally to calculate statistical features of results you will need to update both scipy and numpy
Moreover, to import data from Excel files you would need additional xlrd module. 
Installation 
1. Unpack the rar package into "Visum_Working_Folder/Exe/Addins" (after unzipping the script itself should be in i.e. C:\Program Files\PTV_Vision\Visum115\Exe\AddIns\intelligent-infrastructure\APNR
2. Run Visum (or restart, if it was opened).
3. Run APNR from Menu->Scripts->intelligent-infrastructure->APNR
4. The script uses numerous python libraries, all of which should have been already installed with Visum. However it might be needed to download and install additional freeware libraries: wx, random, Matplotlib, numpy, scipy, sqlite3. Mind, that that up to Visum 12, Python 2.5 is used, so remember to install packages for Python 2.5. In any case of 'import error' dialog boxes, read which module is missing, try to install it and run script again. 
5. In rar package, sqlte3.dll file can be found. Unfortunately default visum installation contains a little out of date .dll file, so swap file C:\Python25\DLL\sqlite3.dll with sqlite3.dll provided within rar package.
6. Run APNR from Menu->Scripts->intelligent-infrastructure->Optimal Count Locator 

GUI 













GUI:
1 - Menu Bar (see 8:13)
2 - Panels
3 - Basic parameters:
     a) specify single TSys and single DSeg (used in skim matrix calculation, flow bundle executing)
     b) Interpolation of detection times - possible to use interval detection times (start of interval is used as a value), or interpolated times (linear interpolation within single interval)
4 - console - with basic info about program (status, database connection, etc.)
5 - CLs table - containing everything that is needed about Count Locations
6 - Help button - press to get to this html file
7 - Cancel - click to quit working
8 - Initialize button (see below)
9 - Connect with database (see below)
10 - Import results (see below)
11 - Process Database - opens new dialog window
12 - Export respective tables to Excel
13 - Export to Visum
14 - Choose certain graph to be plotted
15 - Plot graph with last filtered data
16 - Export plot data to Excel
17 - Data Plot
18 - 21 Process database dialog window
18 - select time interval for database analysis
19 - select vehicle type for database analysis
20 - select filtering conditions for database analysis (procedure will exclude trips with travel time below ith percentile, and above jth percentile
21 - Progress bar used in cases when calculations may take some time
22 - Filter parameters:
     a) b) c) following count location IDs - single select
     d) Vehicle types- multi select
     e) time interval (seconds) (see below)
     f) Plate number (see below)
23 - Table with filtering results, data about PlateNo, Type and detection times at following CLs
24 - List to choose certain values to be shown in Matrix
25 - Press to calculate selected data
26 - Press to show selected data in the matrix
27 - Press to export Visum paths using selected data as a volumes
28 - Matrix (dimension = noCL x noCL, color depends on state (see below)
Visum input requirements
1. Create a set of Count Location objects (CLs) in Visum, which reflect real locations of CLs. 
2. Mind that CLs are directed (one per direction). 
3. Every CLs' name must match appropriate filename of respective txt file with input data. 
4. No special characters allowed for CLs names.
5. Backup your version file and results of APNR (before script will do something harmful it will ask you first, but better be on a safe side).
6. Backup your database for various scenarios, i.e. initial database with imported results. 
7. Mind that a database can calculate at a time: volumes, matrix, and travel times only for single time interval and vehicle type selection. It's good to copy Database for certain type of analysis. 
APNR input requirements
1. all provided files should be saved in txt format,
2. every filename should match appropriate count location name in visum
3. every file should start and finish with timestamp 
*hh:mm -> two digits for hour, two digits for minutes of observation 
*06:15 - ok
*6:15 - wrong
*0615 - wrong

4. L- or l- -> such prefix is considered as a observation of LKW. To add more vehicle types, let us know about the meaning of new prefixes.
5. "-" is considered as unread private car
6. We found plate no consisting of numbers only ('5923'), that confuses DataBase, please avoid it

7. Plate no should be in format: LL34234: 
-no spaces 
-letters in beginning 
-no special characters '?$&' allowed

Below, the sample correct file is shown
*05:15 - 
M5983
RS89
*05:20
FZ223
AA2888
FG188
L-AA202
JG1048
KW459
EX161
*05:25
PB659
Y1352
MK985
MT2880
-
FW644
BS3372
FK468
EL2287
GW1020
*19:10
SM1889
M7600
BG1169
CJ2182
PP82931
ZA227
BS1256
BD958
AX580
GR906
-
C9700
EE1834
RO1052
FR810
P3972
UE573
RT519
RJ222
*19:15
Philosophy of working with APNR.
We've created tool which can help you to create complex reports from APNR results. It's not meant to automatically calculate anything in way of 'black-box'. We know that APNR users are in most cases experienced transport modelers who know how to calculate matrices, include errors etc. That's why our aim was to create tool for analysis, rather than 'black-box'.
We provided Visum and Excel export for most of reports. 
You can always inspect SQL database with additional software (see section below), additionally we provide you with tool to query database for most frequent cases, i.e.: "How many Vans traveled between CL1 and CL2 from 6 to 9". Main functionality is creation of OD matrices and skim matrices from APNR results. It's straightforward procedure with no hidden assumptions. You have optional parameter for filtering travel-times described in section below.

Workflow - how to use it?
1. Run Visum with properly prepared version file.
2. Initialize Database in selected file (only new ones).
3. Import results from properly prepared folder.
4. Process database for selected filter. This will create matrices for [!!!] selected time interval and VehTypes [!!!]. So if You select i.e. Trucks from 6AM to 9AM you will get matrix for Trucks from 6AM to 9AM.
5. See if created matrices are acceptable (APNR_VOLUME_OD) (APNR_TMEAN_OD).
6. Create Zones in Visum.
7. Export OD matrix to Excel or Visum.
8. Export errors from diagonal (APNR_VOLUME_ERROR) to Excel or Visum.
9. or Export paths to Visum.

1. Creating new database.
First of all, create database instance (DB), which contains empty tables prepared to import data and handle analysis. The script will ask for a path to new database (by default database has .db extension, keep it for simplicity). 
To browse data in DB, see SQL data browser below.
After this step, a table in Init Panel is populated with CLs data. On click, the appropriate CL is marked in Visum.
2. Importing results
When a new empty DB is created , it's possible to import and process results of your calculations. Specify the folder with .txt result files 
To avoid unexpected errors, there should be only necessary .txt files
Important issues :
Do not import results twice for the same db file, cause it will duplicate results. To reimport txt files, please create new db instance � see section above.
All data in txt files should utterly fulfill requirements provided in section APNR input requirements. 
3. Opening existing db
Select previously created db file, check whether CL list reflects one in working visum version file 
4. Process Database.
Main procedure to calculate OD matrices and skim matrices. New dialog window will popup,you should select proper filtering for resulting OD matrix. Mind that for broad filtering it can take a lot of time to calculate. 
5. Init Parameters.
To make sure that visum calculations are handled properly, specify respective Tsys for shortest path, and Dseg for flow bundle. 
Interpolate Travel Times: Possible choice of linear interpolation detection and travel times within single interval 
6. CL table
Contains all CLs data stored in database. On click, highlight respective CL in visum. 
7. Filtering
To filter data specify.
set of consequent CLs
- Vehicle type
- Time interval
- Plate no ( wildcards like * $ accepted )
Broad searches can slow down filling the table.
Available export to excel.
Filtering single CL shows all counts (including unread), filtering two or more CLs shows only read counts (no errors included) 
8. Statistics
for filtering results, basic statistics are provided 
available export results to excel 
9. Plot
for filter results, plotting tools (several plots & histograms) are provided. 
10. CLs Matrix
Table shows values of respective directed pair of CLs (FromCL/ToCL). Values can be shown, but first they need to be calculated. Calculation results are stored in database. They can be reused in following sessions.

A. STATE
Parameter shows what kind of path is between pair of CLs. Matrix is colored regarding to state of the cell. See how it works.
a) ok - path exists + shortest path between 2CLs crosses them naturally
b) diag - FromCl = ToCL
c) reverse - FromCL LinkNo = ToCL LinkNo - count locations on opposite sides of the road
d) no SP found 
e) loops, see below:






B. VOLUME_VISUM 
matrix containing flow bundle volumes for respective CL pairs. 

C. VISUM SKIM MATRICES (T0,TCur,IMP,DIST) 
Respective shortest path costs in visum are calculated. It can take up to few minutes per calculation. 

D/E. APNR_VOLUME_OD/Detected/ALL 
OD matrices from APNR. Calculated while processing database (for selected then time interval and veh type). Let's assume that within selected time interval vehicle with plate no HH-DS 2343 was detected on count locations, as shown below. 



APNR_VOLUME_OD 

trip is regarded as Cl1-CL5 




APNR_VOLUME_DETECTED 

trip is split into adjacent CL pairs: CL1-CL2, CL2-CL3, CL3-CL4, CL4-CL5 




APNR_VOLUME_ALL 

trip is split into any acceptable "sub-trips": CL1-CL2,CL1-CL3,CL1-CL4,CL1-CL5,CL2-CL3,CL3-CL4,CL3-CL5,CL4-CL5 


Those matrices might be confusing, but we left them as they might be helpful in route choice analysis. 

F. APNR_VOLUME_ERROR 
Diagonal matrix. Values on diagonal reflects number of unread vehicles on respective count locations. 
G. APNR SKIM MATRICES 

Set of four various skim matrices calculated during processing database.
Tmin is minimal travel time observed - mind that result is respective to ith percentile defined in 'process database' dialog.
Tmean is mean observed travel time for selected time interval.
Tmod is most frequent travel time, which equals zero when none of travel times is observed more than once.
Tmax is maximal travel time observed - mind that result is respective to jth percentile defined in 'process database' dialog.
Mind that difference between T*_OD and T*_DETECTED matrices in analogical to difference for Volume matrices defined above. For T*_OD only travel times for complete trips starting in CL1 and finished in CL2 are calculated. 
H. APNR SKIM MATRICES 

Set of node numbers between CL1 and CL2 calculated based on shortest path search in Visum. 
H. Is contained in, contains 


Calculates dependencies between paths. Pathnodes need to be calculated first.
Shows set of references to paths contained/containing respective path. Helpful in calculating 12. Export to excel
All selected grids apart from First panel can be exported to visum. Select from menu what you want to export. Plots can also be exported to excel. 
13. Export to Visum
A. Zones
For each CL One zone with two connectors is created. Connectors are parameterized to reflect direction of CL. This procedure deletes all zones from visum. Zone names are taken from respective CLs.

B. Paths
Calculated volumes can be exported either as visum matrix, either as paths.
Paths with respective volumes are based on t0 shortest path search in visum. Pathset no 12 is created to contain paths.

C. Matrix
Matrix with selected values, selection in MTX sel list, is exported to visum. Non numerical values are saved as zero.
Mtx no 1212 is created in visum. 
14 Creating OD matrix. 
Final OD matrix being result of DB processing is stored as VOLUME_APNR_1 in the Matrix. However, before it's calculated, following actions need to be done:
1. Opened, or initialized database with imported results
2. Calculated CLs statistics for single CLs and Pairs on CL (takes some time) - mind that at this point you select what kind of matrix you will get- if you select time interval here you will get matrix for this interval. 3. Calculated PATHNODES in 'Matrix' Panel 4. Calculated STATE in 'Matrix' Panel 5. Calculated IS_CONTAINED_IN in 'Matrix' Panel (progress bar with: "Calculating Matrix Topology" label should pop up for a while. 6. Now you can check if VOLUME_APNR_1 is what You expected 
17 Time interval filtering 
Filtering trips on basis of time can be problematic and confusing. We chosen most error-prone method that we figured out. For selected FromTime ToTime result is: all trips that were observed at first CL after time FromTime and has been observer at last CL before time ToTime. This can influence expected results, so keep it in mind. 
Mind that in this version of software time is always given in seconds: 06:00 = 3600*6s = 21600s 
18 Database processing 
A. Exclusions - in APNR database in table of matrices you have column "Enabled" with boolean value "Yes/No" in this column you can store information about special CL pairs which should be disabled from calculations. 
What does it mean? 
When line for path between CLs "32" and "51" has value of enabled = False then any car which was observed as passing consequently CL no 32 and straight after CL no 53
will be treated by APNR as two separate journeys, i.e.: car BR 23453 was observed at CLs:10,32,14,53,32 -> this is one trip through five CLs, not affected by exclusions.txt, but
if car BR 23453 was observed at CLs:[10,32,14,53,32,51,43], and line "32;51" is in exclusions.txt then in database data will be stored as two separate journeys: 
[10,32,14,53,32] , and [51,43] 

B. Min/Max travel time - two additional columns in Matrix table: "mint" and "maxt", are responsible respectively for specifying minimal and maximal accepted travel time to include a journey in OD matrix. Trips between respective CLs with duration outside of range (mint, maxt) will not be considered in OD matrix. 
Matrices are imported from Visum via "Menu->Import->Import SkimMtx of min/max travel times" - you select matrices by their number. 
C. Fratar - additional procedure available under "Menu->Extrapolate Fratar". To use it you need to define two additional UDAs for Count Locations: "i2_APNR_VOL_FRATAR_FROM", and "i2_APNR_VOL_FRATAR_TO". You shall store updated volumes there. Procedure will calculate new, extrapolated matrix accordingly. 
19 Additional software. 
For advanced filtering of database and editing it's highly recommended to use powerful freeware sql database browser available here: http://sqlitebrowser.sourceforge.net/ 
Trouble shooting:
With any problems don't hesitate to write to us at info@intelligent-infrastructure.eu. Please provide us with description of the error, and screenshot of window popping-up ("Python Error", or similar). 
Please read the content of error message. If there is a problem related to module import, you can try to Google name of unimported module (i.e. Scipy, Numpy, Matplotlib, SQlite3) and install them using windows installer package (mind that up to Visum 12, python version 2.5 is installed with Visum). 
