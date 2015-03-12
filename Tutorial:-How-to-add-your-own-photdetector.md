Want to simulate a detector with a new photosensor? Don't see it in the list of currently available photosensors? Then this is the tutorial for you!

## In this tutorial you will learn
* Which files contain information about the photosensor
* Which variables must be specified in a new photosensor configuration

## Important files
The relevant files we will be looking at are:
* src/WCSimPMTObject.cc (This file is where all of the new photosensor parameters will be specified.)
* include/WCSimPMTObject.hh (We will declare the new photosensor functions here.)
* src/WCSimDetectorConstruction.cc (We will add the new photosensor to the CreatePMTObject function.)

## Getting started

To do this tutorial, you must have a working copy of WCSim. If you need help setting that up, check out the [tutorial on how to set up GitHub](https://github.com/WCSim/WCSim/wiki/Tutorial:-How-to-set-up-GitHub-%28in-the-context-of-WCSim%29). 

If this is your first tutorial, I would recommend making a tutorial branch to work on. To do this, go into your WCSim directory and type: `git checkout -b tutorial`  
  
To check that you are on the tutorial branch, type: `git branch` and make sure that you see `* tutorial`.  

If you want to switch back to the development branch at any time, commit your changes using `git commit -a -m "<commit message>"`. Then type `git checkout develop`.

## Define your new photosensor in src/WCSimPMTObject.cc  

In this tutorial, we will implement a new (hypothetical) type of 12" PMT. Our new PMT is has the radius and height of a standard 12" PMT, but has a high quantum efficiency, an ultra-thin glass face, and really good timing resolution.  

### Copy a template for your new detector in WCSimPMTObject.cc  

We will use PMT20inch as the template for our new detector. 
* Copy the PMT20inch functions in WCSimPMTObject.cc and paste it. This should include the constructor and destructor, as well as GetPMTName(), GetExposeHeight(), GetRadius(), GetPMTGlassThickness(), GettimingResolution(float Q), Getqpe(), GetQEWavelength(), GetQE(), and GetmaxQE().  
* Replace PMT20inch with PMTTest for all of the above pasted functions.  

```C++
PMTTest::PMTTest(){}
PMTTest::~PMTTest(){}
G4String PMTTest::GetPMTName() {G4String PMTName = "20inch"; return PMTName;}
G4double PMTTest::GetExposeHeight() {return .18*m;}
G4double PMTTest::GetRadius() {return .254*m;}
G4double PMTTest::GetPMTGlassThickness() {return 0.4*cm;}
float PMTTest::GettimingResolution(float Q) {
float timingConstant = 10.0;
float timingResolution = 0.33 + sqrt(timingConstant/Q);
// looking at SK's jitter function for 20" tubes
if (timingResolution < 0.58) timingResolution=0.58;
return timingResolution;
}
G4float* PMTTest::Getqpe()
{
static G4float qpe0[501]= {
// 1
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000129, 0.000754, 0.004060, 0.028471,
...

// 10
0.999965, 0.999965, 0.999966, 0.999968, 0.999969,
0.999971, 0.999972, 0.999972, 0.999973, 0.999975,
0.999975, 0.999975, 0.999975, 0.999975, 0.999975,
0.999975, 0.999979, 0.999979, 0.999980, 0.999982,
0.999983, 0.999985, 0.999986, 0.999987, 0.999987,
0.999988, 0.999989, 0.999989, 0.999989, 0.999989,
0.999990, 0.999990, 0.999992, 0.999993, 0.999994,
0.999994, 0.999994, 0.999994, 0.999994, 0.999995,
0.999995, 0.999995, 0.999996, 0.999996, 0.999996,
0.999996, 0.999998, 0.999999, 1.000000, 1.000000,
// Dummy element for noticing if the loop reached the end of the array
0.0
};
return qpe0;
}
G4float* PMTTest::GetQEWavelength(){
static G4float wavelength_value[20] = { 280., 300., 320., 340., 360., 380., 400., 420., 440., 460., 480., 500., 520., 540., 560., 580., 600., 620., 640., 660.};
return wavelength_value;
}
G4float* PMTTest::GetQE(){
static G4float QE[20] = { 0.00, .0139, .0854, .169, .203, .206, .211, .202,.188, .167, .140, .116, .0806, .0432, .0265, .0146, .00756, .00508, .00158, 0.00};
return QE;
}
G4float PMTTest::GetmaxQE(){
const G4float maxQE = 0.211;
return maxQE;
}
```

### Change the PMT name  

The PMTName parameter is currently not used in the code, though it could be useful in the future to differentiate between different PMT types. We will change our PMTName to “test”.
* Change PMTName from "20inch” to “test”  

```C++
G4String PMTTest::GetPMTName() {G4String PMTName = "test"; return PMTName;}
```

### Change the exposure height  

The WCPMTExposeHeight is the height of the PMT sphere. 
* Change WCPMTExposeHeight to 15 cm.  

```C++
G4double PMTTest::GetExposeHeight() {return .15*m;}
```

### Change the radius 

The WCPMTRadius parameter varies the radius of the photosensor. It is currently set to 25.4 cm (20”). Let’s change it to 15.24 (12”). 
* Change WCPMTRadius from .254 meters to 0.1524 meters. 

```C++
G4double PMTTest::GetRadius() {return .1524*m;}
```
### Change the glass thickness  

The WCPMTGlassThickness parameter controls the thickness of the PMT glass. It is currently set to 0.4 cm. Let’s make an extra thin PMT with 0.1 cm glass thickness.  
* Change GetPMTGlassThickness to 0.1 centimeters 
```C++
G4double PMTTest::GetPMTGlassThickness() {return 0.1*cm;}  
```
### Change the timing resolution  

The function which describes the timing resolution is defined here. The timing resolution of the 20" PMT is modeled as a function with the form x + √(y/Q) where x and y are constants and Q is the charge. We will use the same function, but will decrease y to improve the timing resolution.
* Change timingConstant to 5.0.

```C++
float PMTTest::GettimingResolution(float Q) {
float timingConstant = 5.0;
float timingResolution = 0.33 + sqrt(timingConstant/Q);
// looking at SK's jitter function for 20" tubes
if (timingResolution < 0.58) timingResolution=0.58;
return timingResolution;
}
```

### Look at the array for the single pe response  

The Getqpe() function describes how a single pe maps to charge for a given photosensor. We will assume our PMT has the same pe response as the 20" PMT and leave it unchanged. 
* Look through the array in the Getqpe() function to see how the single pe response is defined for our photodetector.

```C++
G4float* PMTTest::Getqpe()
{
static G4float qpe0[501]= {
// 1
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000000, 0.000000, 0.000000, 0.000000,
0.000000, 0.000129, 0.000754, 0.004060, 0.028471,
...

// 10
0.999965, 0.999965, 0.999966, 0.999968, 0.999969,
0.999971, 0.999972, 0.999972, 0.999973, 0.999975,
0.999975, 0.999975, 0.999975, 0.999975, 0.999975,
0.999975, 0.999979, 0.999979, 0.999980, 0.999982,
0.999983, 0.999985, 0.999986, 0.999987, 0.999987,
0.999988, 0.999989, 0.999989, 0.999989, 0.999989,
0.999990, 0.999990, 0.999992, 0.999993, 0.999994,
0.999994, 0.999994, 0.999994, 0.999994, 0.999995,
0.999995, 0.999995, 0.999996, 0.999996, 0.999996,
0.999996, 0.999998, 0.999999, 1.000000, 1.000000,
// Dummy element for noticing if the loop reached the end of the array
0.0
};
return qpe0;
}
```
### Change the quantum efficiency of the PMT

We will use the quantum efficiency that was measured for the high quantum efficiency phototubes. These functions can be found in the definition for PMT12inchHQE, PMT10inchHQE, HPD20inchHQE, and HPD12inchHQE.  
* Cut and paste the GetQE(), GetQEWavelength(), and GetmaxQE() functions from PMT10inchHQE. 
```C++
G4float* PMTTest::GetQE(){
static G4float QE[20] =
{ 0.00, .0502, .2017, .2933, .3306, .3396, .3320, .3168, .2915, .2655,
.2268, .1971, .1641, .1102, .0727, .0499, .0323, .0178, .0061, 0.00};
return QE;
}
G4float* PMTTest::GetQEWavelength(){static G4float wavelength[20] = { 280., 300., 320., 340., 360., 380., 400., 420., 440., 460., 480., 500., 520., 540., 560., 580., 600., 620., 640., 660.};
return wavelength;}
G4float PMTTest::GetmaxQE(){
const G4float maxQE = 0.3396;
return maxQE;
}
```

***Congratulations! You have now implemented a new photosensor!*** 

## Now for some bookkeeping...

### Add the new photosensor to include/WCSimPMTObject.hh  

Declare the functions in the library file.  

* Add the following code to the file:  

```C++
class PMTTest : public WCSimPMTObject
{
public:
PMTTest();
~PMTTest();
public:
G4String GetPMTName() ;
G4double GetExposeHeight();
G4double GetRadius();
G4float* Getqpe();
G4float* GetQE();
G4float* GetQEWavelength();
G4float GetmaxQE();
float GettimingResolution(float);
G4double GetPMTGlassThickness();
}
```

### Add the new photosensor to the CreatePMTObject function in src/WCSimDetectorConstruction.cc

Adding PMTTest to the CreatePMTObject function allows you to use your new photosensor when you make a detector configuration in WCSimDetectorConfigs.cc.

```C++
WCSimPMTObject *WCSimDetectorConstruction::CreatePMTObject(G4String PMTType)
{
if (PMTType == "PMT20inch"){
WCSimPMTObject* PMT = new PMT20inch;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "PMT8inch"){
WCSimPMTObject* PMT = new PMT8inch;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "PMT10inch"){
WCSimPMTObject* PMT = new PMT10inch;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "PMT10inchHQE"){
WCSimPMTObject* PMT = new PMT10inchHQE;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "PMT12inchHQE"){
WCSimPMTObject* PMT = new PMT12inchHQE;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "HPD20inchHQE"){
WCSimPMTObject* PMT = new HPD20inchHQE;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "HPD12inchHQE"){
WCSimPMTObject* PMT = new HPD12inchHQE;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else if (PMTType == "PMTTest"){
WCSimPMTObject* PMT = new PMTTest;
WCSimDetectorConstruction::SetPMTPointer(PMT);
return PMT;
}
else { G4cout << PMTType << " is not a recognized PMT Type. Exiting WCSim." << G4endl; exit(1);}
}
```
### You have now learned how to add a photosensor to WCSim!

Recompile your code to check that there is no mistakes by typing `make` in the WCSim directory. Your photosensor is now ready to use. 

Other things you can try:
* Do the [how to make your own detector tutorial ](https://github.com/WCSim/WCSim/wiki/Tutorial:-How-to-make-your-own-detector) and try adding in your new photosensor to a detector configuration. 

 


 
 


 

