Welcome to the SCTBuilder wiki!

# NOT FOR REAL WORLD NAVIGATION

## Purpose
SCT Builder allows the VATUSA Facility Engineer to use the unzipped FAA 28-day NASR text files (https://www.faa.gov/air_traffic/flight_info/aeronav/aero_data/NASR_Subscription/) to update their Virtual Radar Client (http://www1.metacraft.com/VRC/) (VRC) sector files version 2 (SCT2).

Instructions (same as on project help window):
## Welcome to the VATUSA SCT Builder by ZJX ARTCC!
This program will read the 28-day NASR subscription cycle,   
and import the data into the program.  You may then modify some settings,    
and the program will generate an ENTIRE sector file with airports, VORs, NDBs,   
FIXes, Airways, SIDs & STARs (with waypoint labels), and ARTCC boundaries.  To do this:      

	1.   Open the link below and download the desired set of files.   
	2.   Unzip the files to any desired folder.   
	3.   Use the Data Folder textbox or selection button to identify the folder.   
		  NOTE: SCT Builder reads subfolders but will only accept ONE folder of data.   
				Do not select a parent folder containing multiple NASR subscription!   
	4. Choose a folder to receive the data (Output folder).   
	5. Select YOUR ARTCC and YOUR center for VRC (must be a Class B or Class C airport).   
	6. Modify the format (boundaries, a square defined by the limits of the ARTCC, or a    
	   circle based upon the airport used for centering.   
	7. Review the datagrids, unchecking items that you do not feel should be included.   
	   NOTE: Changing your ARTCC will reset ALL the selected items for boundary or squares.   
			 Changing the Center Airport will reset ALL selected items ONLY if the circle was   
			 previously selected AND you choose yes to the challenge question.   
	 8. When you are satisified with your settings, click the 'WRITE SCT' button!   
		The file will always be named 'cycle_ARTCC' in the output folder.




