Want to impress your friends by making your own virtual water Cherenkov detector? Then this tutorial is for you!

## In this tutorial you will learn
* Which files contain information about the detector configuration
* Which variables must be specified in a new detector set up
* How to use a macro to simulate and visualize your new detector

## Important files
The relevant files we will be looking at are:
* src/WCSimDetectorConfigs.cc (This file is the real work horse where we will do most of the changes)
* include/WCSimDetectorContruction.hh (We only need this file to declare the new detector function)
* vis.mac (We will use this as a template to make our own macro which will construct the new detector)
* src/WCSimDetectorMessenger.cc (This controls what can be specified in the macro. We will need to add in the new detector to the list of available configurations to construct.) 

## Getting started
If this is your first tutorial, I would recommend making a tutorial branch to work on. To do this, go into your WCSim directory and type: `git checkout -b tutorial`  
  
To check that you are on the tutorial branch, type: `git branch` and make sure that you see `* tutorial`.  

If you want to switch back to the development branch at any time, commit your changes using `git commit -a -m "<commit message>"`. Then type `git checkout develop`. 

## Make the detector configuration in src/WCSimDetectorConfigs.cc  

### Set up the function using a template  

We will use SetSuperKGeometry() as the template for our new detector. 
* Copy the SetSuperKGeometry() function in WCSimDetectorConfigs.cc and paste it
* Rename the new function SetTestGeometry()   

![screen shot 2015-02-11 at 12 19 08 pm](https://cloud.githubusercontent.com/assets/1578443/6152079/581fef90-b1e8-11e4-91fe-56c48137bf1a.png)

### Change the type of photodetector  

The first few lines of the function deal with the PMT properties. To change the type of PMT in the detector, change the key word in the bracket of the CreatePMTObject function. Available options are: PMT20inch, PMT8inch, PMT10inch, PMT10inchHQE, PMT12inchHQE, HPD20inchHQE, and HPD12inchHQE. Let's use 8 inch PMTs in our detector.

* Change the key word in CreatePMTObject from PMT20inch to PMT8inch  

![slide1](https://cloud.githubusercontent.com/assets/1578443/6152688/1f665afe-b1ed-11e4-8248-e5bbb7e8a2e4.png)

### Change the diameter of the detector

WCSim builds cylindrical detectors (except for the default HK design which is a separate section of the code). We can change the diameter of the cylinder which will make up the inner detector. Let’s make this value 30 meters.  

* Change the WCIDDiameter value to 30.0*m 
![slide02](https://cloud.githubusercontent.com/assets/1578443/6152832/3bdee3d0-b1ee-11e4-8d0f-0b18a527ad54.png)   

### Change the height of the detector  
You can also specify the height of your inner detector. Let’s change the height to 20 meters. 
* Change the value of WCIDHeight to 20.0*m
![slide03](https://cloud.githubusercontent.com/assets/1578443/6152893/8ecc8aac-b1ee-11e4-9ee5-87611e080ebc.png)  

### Change the PMT offset
WCBarrelPMTOffset is the width of the vertical stripe left at the top and bottom of the detector for the cap. We can change this parameter, and we would like it to be larger than the WCPMTExposeHeight (which for an 8” PMT is 91.6 mm) so that the cap PMTs do not block the side PMTs.
* Change WCBarrelPMTOffset to 0.1*m
![slide04](https://cloud.githubusercontent.com/assets/1578443/6152950/f45b038a-b1ee-11e4-8946-f4fa9d7ee338.png)    
![slide11](https://cloud.githubusercontent.com/assets/1578443/6153305/c17cf01a-b1f1-11e4-9579-e63070ff7e2e.png)  

### Change the number of PMTs per cell

PMTs are placed in the detector in rectangular groupings called cells. You can specify the number of PMTs which are placed horizontally and vertically in a cell. If the number of PMTs in a cell does not evenly divide the total number of PMTs necessary, an extra tower with the appropriate number of PMTs will be added. Let’s change our cell dimension from 4x3 PMTs to 6x2. 
* Change WCPMTperCellHorizonal to 6
* Change WCPMTperCellVertical to 2

![slide04](https://cloud.githubusercontent.com/assets/1578443/6153478/ecfee9ea-b1f2-11e4-9399-f902992912f0.png)
![slide12](https://cloud.githubusercontent.com/assets/1578443/6153474/e3a22588-b1f2-11e4-9b62-8f8ca27dac95.png)

### Specify the number of PMT cells

You can directly specify the number of PMTs you want to place circumferentially using WCBarrelNumPMTHorizontal, and the number of rings of cells you want to place vertically using WCBarrelNRings. Alternatively, you can specify what photocoverage you want and use that to calculate these values. Let’s specify a 40% photocoverage and use a formula for WCBarrelNumPMTHorizontal and WCBarrelNRings. You can copy this from the DUSEL detector configurations.
* Add the line: `WCPMTPercentCoverage   = 40.0;`
* Cut and paste the formula for  WCBarrelNumPMTHorizontal and WCBarrelNRings.
![slide06](https://cloud.githubusercontent.com/assets/1578443/6153552/5d494a06-b1f3-11e4-933c-423438af7e85.png)


### Set the spacing of the PMTs on the top and bottom caps of the detector  
The WCCapPMTSpacing variable sets the centre-to-centre spacing of the PMTs on the caps. Again, we could hard code this, but instead we will just calculate what it should be to match the spacing on the walls of the cylinder. Once again, you can copy this from the DUSEL detector configurations.
* Copy the formula for WCCapPMTSpacing from the DUSEL configurations.   
![slide07](https://cloud.githubusercontent.com/assets/1578443/6153573/8b1c3ef2-b1f3-11e4-89c8-ad262dac495d.png)

### Set the boundary for PMT placement on the cap  
WCCapEdgeLimit sets the maximum distance between the centre of the cap and the outer edge of a PMT placed on a cap. To ensure all of the PMTs stay in the detector volume, we want this to be the radius of the inner detector, minus the radius of the PMT.   
* Set `WCCapEdgeLimit = WCIDDiameter/2.0 -WCPMTRadius;`  
![slide08](https://cloud.githubusercontent.com/assets/1578443/6153701/8d263dd2-b1f4-11e4-98f3-587ccb040205.png)

### Set the thickness of the blacksheet  
Blacksheet is the material which goes around the back of the PMTs to reduce reflections and to optically separate the inner and outer detector. The thickness of the blacksheet in SK is 2 cm. Change it to 1 cm in our configuration. 
* Set `WCBlackSheetThickness = 1.0*cm;` 
![slide09](https://cloud.githubusercontent.com/assets/1578443/6153702/8e3b0f22-b1f4-11e4-843f-741ae3d5bfae.png)
![slide13](https://cloud.githubusercontent.com/assets/1578443/6153792/27d4d488-b1f5-11e4-8677-1fbe02306dcf.png)  

### Add Gadolinium to the detector  
The WCAddGd option uses the GEANT default properties for Gd in water. We will change this from false to true so that we have a Gd loaded detector. 
* Set `WCAddGd = true;`  
![slide10](https://cloud.githubusercontent.com/assets/1578443/6153844/729a34d6-b1f5-11e4-810b-aedd81dabee5.png)  

**Congratulations! You have made a new detector configuration!!!**  
## Now for some bookkeeping...  

### Add the new detector to the .hh file
We need to add SetTestGeometry to the possible detector configurations in the include/WCSimDetectorConstruction.hh file.
* Open WCSimDetectorConstruction.hh 
* Add a line to the public member section of the WCSimDetectorConstruction class to declare `void SetTestGeometry();`  

![slide14](https://cloud.githubusercontent.com/assets/1578443/6154056/dfa0c63e-b1f6-11e4-82a0-08b090905574.png)  

### Add a Test option to the DetectorMessenger
* Open src/WCSimDetectorMessenger.cc
* Add test to the PMTConfig->SetGuidance with the line: `"Test\n”`
* Add to the PMTConfig->SetCandidates with the line: `"Test"`  

![slide15](https://cloud.githubusercontent.com/assets/1578443/6154107/1eb5c950-b1f7-11e4-9fcc-22d491cceb2b.png)  

### Link the Test option to the new detector configuration
Still in src/WCSimDetectorMessenger.cc,
* In the SetNewValue function, add the line: `else if ( newValue == "Test") {WCSimDetector-> SetTestGeometry;}`  

![slide16](https://cloud.githubusercontent.com/assets/1578443/6154130/4a8ac940-b1f7-11e4-8689-309887bdafad.png)  

## Use a macro to visualize our new detector and to simulate events.   
 
### Use vis.mac as a template for the macro  
vis.mac is an example macro which simulates and visualizes a detector and runs 100 mu+ particles with 1000MeV of energy. We will use this as our template.
* Open vis.mac
* Rename it vis_test.mac  

### Include the name of the new detector in the macro  

In the macro, we will tell WCSim to build the Test geometry. 
* Add the line: `/WCSim/WCgeom Test`
* Uncomment the line: `/WCSim/Construct`  

![slide17](https://cloud.githubusercontent.com/assets/1578443/6154188/bec12bc4-b1f7-11e4-9d82-31ac614f6193.png)  

### Compile WCSim and run vis_test.mac  

* Recompile WCSim (in the main directory of WCSim, type: `make`)
* To run the macro, in the main directory of WCSim type: `bin/Linux-g++/WCSim vis_test.mac`
* A window should pop up with the visualization of your detector
* The program will simulate 100 muons in your detector  

![slide18](https://cloud.githubusercontent.com/assets/1578443/6154571/b55be6a2-b1fa-11e4-800d-61282db0462c.jpg)

### You have now learned how to simulate a detector in WCSim! This is a fundamental ability of this program.  
Other things you can try:
* Change the length of your cylinder by varying the WCIDHeight parameter. When you run vis_test.mac, you should see the change.
* Try changing the mu- particles to e-
* Try adding in different types of PMTs. Because different PMTs have different values for WCPMTExposeHeight, you might need to set WCBarrelPMTOffset=WCPMTExposeHeight to ensure the cap PMTs don’t overlap with the side PMTs. 
* Use novis.mac to simulate events in your detector. You lose the ability to visualize your detector, but you will notice that the simulation runs much faster.  
* Do the tutorial on [how to add your own photosensor](https://github.com/WCSim/WCSim/wiki/Tutorial:-How-to-add-your-own-photdetector) and try making a new detector configuration with your photosensor. 

Further reading
* The [detector documentation](https://github.com/WCSim/WCSim/tree/develop/doc) contains more information on setting up a detector in WCSim. Some of the figures in this tutorial were copied from the manual. 







 

























 





