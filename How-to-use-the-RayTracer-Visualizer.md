RayTracer can now be used along with OGLSX in the WCSim code, which will allow easy visualization of geometries of theoretical Water Cherenkov detectors. 

The first step to using RayTracer is to specify the visual attributes of the geometries you want to visualize. For example, the PMTs in the Super-K geometry need to have their auxiliary edges defined, need to be solid, and need to be given a color to be visualized. The annulus holding the PMT’s and blacksheet needs to be made invisible on the other hand to see what it holds. The way to adjust the visual attributes of the logical volumes is to first define a visual attributes variable with the desired visualization traits. Then, define the logical volume to have the visual attributes assigned to the visual attributes variable. Here is a specific case showing how the rings containing the PMTs could be given different visual attributes.

	{G4VisAttributes* tmpVisAtt = new G4VisAttributes(G4Colour(0,0.5,1.));
	tmpVisAtt->SetForceSolid(true); // force the object to be visualized with a surface
	tmpVisAtt->SetForceAuxEdgeVisible(true); // force auxiliary edges to be shown
	logicWCBarrelRing->SetVisAttributes(tmpVisAtt);

In the first line of code, a visual attribute variable called tmpVisAtt is created with the properties of being greenish blue (The three values after G4Colour show how red, green, and blue the object should be, respectively). The second line makes the visual attribute variable solid, which is not automatic with RayTracer. The third line makes the auxiliary edges of the volume visible, and the fourth sets the logical volume to have the visual properties of tmpVisAtt. All of this code would be implemented in an IF statement that depended on the variable WCVisChoice, specified in the macro file vis.mac or visRayTracer.mac. The options for the variable have so far been set to only OGLSX or RayTracer. If you are still unsure about how to format the visualization properties of logical volumes, look into the WCSim/src/WCSimConstructCylinder.cc code for examples.

If you want to make a volume invisible, you can do that with the following command. 

logicWCBarrel->SetVisAttributes(G4VisAttributes::Invisible);

Notice that when making volumes invisible, it is not necessary to create a visualization variable. Here are some more possible visual properties available in geant4 (full list on the geant4 website [https://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch08s06.html](https://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch08s06.html)), that can be set to visual attribute variables like in the first example above.

  SetDaughtersInvisible  (G4bool);
  SetLineWidth           (G4double);
  SetForceWireframe      (G4bool);
  SetForceSolid          (G4bool);
  SetForceAuxEdgeVisible (G4bool);
  SetForceLineSegmentsPerCircle (G4int nSegments);
  // Allows choice of circle approximation.  A circle of 360 degrees
  // will be composed of nSegments line segments.  If your solid has
  // curves of D degrees that you need to divide into N segments,
  // specify nSegments = N * 360 / D.
  SetStartTime           (G4double);
  SetEndTime             (G4double);
  SetAttValues           (const std::vector<G4AttValue>*);
  SetAttDefs             (const std::map<G4String,G4AttDef>*);

The SetForceWireframe will make visualization seen in wireframe. When used on the PMTs, they appear two dimensional, despite having been given three dimensional properties.

Once all the visual properties are correctly set for the geometries, WCSim can be compiled and run. The next step to visualize your geometry is to adjust the visRayTracer.mac file in WCSim. The bottom portion of the code consists of RayTracer commands that determine where the detector will be visualized from. The initial commands are 
  /vis/open RayTracer
  /vis/viewer/set/upVector 0 0 1

  /vis/rayTracer/eyePosition -15 0 -15
  /vis/rayTracer/trace g4RayTracer.jpeg

These four lines of code open RayTracer, set a positive vector direction, determine where the geometry will be viewed from (in the X, Y, and Z directions with default unit being meters), and traces the geometry and saves the output to g4RayTracer.jpeg. Some other examples of RayTracer commands that can be used are shown below, with the full list on [http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/AllResources/Control/UIcommands/_vis_rayTracer_.html](http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/AllResources/Control/UIcommands/_vis_rayTracer_.html).
  /vis/rayTracer/column int
  /vis/rayTracer/row int
  /vis/rayTracer/target [X int] [Y int] [Z int] [unit string]
  /vis/rayTracer/lightDirection [Px double] [Py double] [Pz double]
  /vis/rayTracer/span [span double] [unit string]
  /vis/rayTracer/attenuation [Length double] [unit string]

The column and row commands define the number of horizontal and vertical pixels respectively. The target command is extremely useful to observe the geometry of the detector in any direction. If not specified (like in the initial code), RayTracer will just look towards the center of the world volume. The target command lets you specify what point you actually want to look at, with the unit string options being meters (default), parsec, kilometer, centimeter, millimeter, micrometer, nanometer, angstrom, and fermi. The lightDirection command will define the direction of illumination light, and the vector cannot be zero. Span will define the angle between 100 pixeks, and attenuation will define the attenuation distance for transparent material.

Using these tools, you can visualize any geometry you would like to create in WCSim with RayTracer! The output will be in the form of jpeg files saved in the WCSim directory.