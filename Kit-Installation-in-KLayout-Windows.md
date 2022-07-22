Welcome to the sky130_klayout_pdk wiki!

- **FORK** sky130_klayout_pdk repository by clicking the fork button in the upper right hand corner of a repo page.
- **Download** Git Desktop app and **CLONE** your repo into you local Git Folder. the path to Git can be KLayout installation path or other. by default, the tech file is setup so that $(app_data) path is pointing to KLayout installation path. However, you can go ahead and specify another Git path of your preference, and sky130 techfile can customized. The way of doing it is explained below.  
- If a different local Git path was selected other than KLayout's, then KLayout will have to look for techfile elsewhere. After installing KLayout, Edit **system environment variables** to point to sky130 folder under Git.
![image](https://user-images.githubusercontent.com/109545544/180517495-73aa4f15-0731-4423-9e02-6c31488713a2.png)

- Start KLayout, click on File->New Layout to open an empty layout view. A new technology package (sky130) have been detected by KLayout and can be selected from "Select Technology Button" in the Toolbar
![image](https://user-images.githubusercontent.com/109545544/180518607-629b0fa2-cd19-4e91-b444-52b55c5f1d50.png)

- sky130 Layermap file and path to Design Package are not yet set. To set them, click on Tools->Manage Technology from Toolbar. Technology Manager window popsup and paths to .lyp file, DesignPackage, DRC, and LVS runset files can then be defined. By default, the paths are generically defined as $(app_data) concatenated by sky130 path extension. Under General tab, define Base PATH as path to folders pymacros/ruby which include .py/rb Pcell files. Layer Properties file should exactly point to sky130.lyp file location.
![image](https://user-images.githubusercontent.com/109545544/180525497-813c9560-ee46-493c-896e-0afea0164e8e.png)

- DRC and LVS runsets path are then automatically set to $(BASE_PATH)/drc and $(BASE_PATH)/lvs, respectively.
- Connectivity and Z Stack setups are automatically imported and appended to sky130.lyt file.
- Apply changes to .lyt file and click once more on SKY130 icon from the ToolBar to load .lyp file and path to PDK library.
- To instantiate pcells, click on "Instance" icon from Toolbar, and select "Skywaters 130nm Pcells" PDK library
![image](https://user-images.githubusercontent.com/109545544/180565198-3efb26f3-0a6a-4bf5-8c69-5d6cad62981e.png)

- Navigate through Pcells list by clicking on "Cell" search icon
![image](https://user-images.githubusercontent.com/109545544/180566161-6255a0d6-a1b8-4cd6-8c26-0468c9895103.png)
