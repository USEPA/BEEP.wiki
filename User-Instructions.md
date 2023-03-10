Installing and launching BEEP is a simple process that can be completed in just a few easy steps. However, before proceeding, it is important to ensure that your system meets the necessary requirements to run BEEP smoothly. BEEP is a powerful software application that requires specific hardware and software configurations to run effectively. In this section, we will guide you through the process of installing and launching BEEP, while also outlining the necessary system requirements.

To download BEEP, select the “Code” button (top right corner of the Code page), and select “Download Zip” or simply [click here](https://github.com/USEPA/BEEP/archive/refs/heads/main.zip). To install BEEP, unzip the package “EPA-HSRP-WESTTool” somewhere convenient on your machine (it is recommended the install folder not contain spaces in the filename). Once BEEP is installed, you can launch it by double-clicking on the EPA-HSRP-WESTTool.aprx file. Before proceeding with the installation process, it is important to ensure that your system meets the following minimum requirements:

• Internet connection<br>
• ArcGIS Pro 3.0<br>
• An Advanced License<br>
• A Spatial Analyst extension<br>

> Important note: ArcPro limits the use of spaces in root folder and file names. It is highly recommended that the install folder does not contain spaces in its naming convention. For example, a directory name of “My Install Folder” will need to be renamed “MyInstalllFolder” or “My_Install_Folder”. Otherwise, BEEP may fail to run. 

Once you open the project navigate to the catalog and find the EPA-HSRP-WESTTool toolbox:

![Catalog](https://user-images.githubusercontent.com/49237705/224423796-0fa186a4-37dc-47a8-aaf2-49348925a0f5.png)

Of the three tools, the first two in the list are setup items that only need to run once.

**Click Fetch Census Tracts**:

![Fetch Census Tracts](https://user-images.githubusercontent.com/49237705/224424358-30e9e5a5-15e3-45c4-9de6-51ac0e74bf59.png)

This tool will download the 2010 national census tract layer. The download may take some time depending on your internet connection speed.  

**Click Setup Working**:

![Setup Working](https://user-images.githubusercontent.com/49237705/224424443-f9636e35-d3ef-442b-a4d6-c63d47ef37a7.png)

This tool will run some one-time-only project setup tasks. 

**Click Process Plume Scenario**: 

![Process Plume Scenario](https://user-images.githubusercontent.com/49237705/224424467-a471102c-efee-4550-8fdb-43f8908e2c06.png)

This tool processes a plume (or area of interest) and can be run as many times as needed for as many plumes that you want to incorporate into your project. Each Plume Scenario requires a unique name. You can name these using any meaningful convention; otherwise, Scenario1, Scenario2, etc. is sufficient.

The checkbox “Overwrite Datasets” governs whether one can overwrite an existing scenario.  The original code is strict that you cannot without first manually cleaning up.

The checkbox “Clear existing projects” governs whether you remove previous projects from the map before proceeding.  

The primary input to the tool is the “Plume”.  There are two distinct forms of plumes:

1) A “composite” plume which is a feature class having three records representing zones 1, 2 and 3.  The records may or may not be tagged as 1, 2 and 3.  If not, the tool will tag them by size assuming zone 1 is the smallest and zone 3 is the largest.
2) Individual plumes in separate features classes (e.g., the example WARRP plumes that can be found in the “sample_plumes” file geodatabase).

Conversely you can sketch their own plumes using the pencil tool.  You could sketch a composite plume or sketch each zone individually with the latter choice providing more control.

The tool includes additional housekeeping steps ensure plumes have the correct fields and correct spatial information (e.g., plumes cannot overlap and yet often they do; the tool clips the lower zones from the higher zones, etc.)  

Lastly, you must provide an imagery layer to do the imagery analysis. Options include providing a named basemap layer or providing a layerfile with imagery. Basemaps are provided through a combination of the user’s license level and what is granted by your logged in portal identity.

Analysis results are exported to the project directory in a subdirectory called “output” with subdirectories named as per the scenario. Output files include the following:

• custom_infrastrucure.csv<br>
• plume_area.csv<br>
• tract_area.csv<br>
• ground_surface_data.csv<br>
• project_summary.xlsx<br>

Example WEST GIS Module Project Summary Output

![Example Summary Output](https://user-images.githubusercontent.com/49237705/224424959-e4722ea1-9dda-4660-be9a-c03836d2f4aa.png)

The four Comma-delimited (.csv) files can be imported into other decision support software tools or models, such as EPA’s Waste Estimation Support Tool (WEST)for further analysis of decontamination options and generating waste estimates.
