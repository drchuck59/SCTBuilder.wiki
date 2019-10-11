# ** FAA data conversion routine for **SIMULATED** Air Traffic control
## ** NOT TO BE USED FOR REAL AVIATION NAVIGATION **

SCT Builder is a c# application that takes downloaded [FAA 28-day NASR subscription data](https://www.faa.gov/air_traffic/flight_info/aeronav/Aero_Data/NASR_Subscription/) and converts it to the various tabs required for [Virtual Radar Client](http://www1.metacraft.com/VRC/).

[INFO], [VOR], [NDB], [RUNWAY], [AIRPORT], [ARTCC {<>, HIGH, LOW}], [SID], and [STAR] (with labels) are supported.
[LABELS] will be added soon.

** CHECK MAGNETIC VARIATION - FAA TEXT FILES FREQUENTLY MISTAKE E AND W (change to a negative value)

To use:
1. Download and run compile in (free) C# compiler
2. Download the FAA data and unzip into any folder (remember the folder)
   ** The file reads all subfolders and will FAIL if more than one FAA NASR folder is found **
4. Add the data folder and output folder
5. Complete the essential [INFO] entries
6. Select an ARTCC or a square (defaults to the ARTCC selected)
7. (optional) Update the grid views to select/de-select individual items
8. Write the Sector file (.sct2) to the pre-designated folder.  
   The file will always be named ARTCC_AIRAC#.sct2 (e.g., ZJX_1910.sct2).
   This provides the opportunity to rename the previous file.

Generation of the very-large text file from the many very-large FAA text files takes 1-2 minutes.

STILL TO DO:
_Assistance appreciated, but must be in c#_

- Convert FAA Approach information 
- Does anyone know of a free CIFP interpretation program?
- Convert Airport Mapping Database to build ASDEX-like regions (resources?)
- Add a pseudo-VRC map capability for WYSIWYG and direct-draw capability

Contact me directly on ZJX discord

ZJX/S3/FE
1429208

