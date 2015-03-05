This is an example of a script which contains the proper Geant paths needed to compile and run WCSim. 

``` bash
setenv G4SYSTEM          Linux-g++
# BASE is the directory where Geant is installed
setenv BASE              /var/phy/project/hep/neutrino/soft-SL6/geant4 
setenv G4INSTALL         ${BASE}/geant4.9.4.p01
setenv G4LIB             ${BASE}/geant4.9.4.p01/lib
setenv CLHEP_BASE_DIR    ${BASE}/clhep-2.1.0.1
setenv LD_LIBRARY_PATH   ${G4LIB}/${G4SYSTEM}:${CLHEP_BASE_DIR}/lib:${LD_LIBRARY_PATH}

# DATADIR is the directory where your Geant data files are stored
setenv DATADIR  /var/phy/project/hep/neutrino/soft/geant4/data-files
setenv G4LEVELGAMMADATA       ${DATADIR}/PhotonEvaporation2.1
setenv G4RADIOACTIVEDATA      ${DATADIR}/RadioactiveDecay3.3
setenv G4LEDATA               ${DATADIR}/G4EMLOW6.19
setenv G4NEUTRONHPDATA        ${DATADIR}/G4NDL3.13
setenv G4ABLADATA             ${DATADIR}/G4ABLA3.0

setenv G4UI_USE_TERMINAL 1
setenv G4UI_USE_TCSH 1
setenv G4VIS_USE_OPENGLX 1
setenv G4VIS_USE_RAYTRACER 1
setenv G4VIS_USE_RAYTRACERX 1
setenv OGLHOME /usr/X11R6

setenv G4WORKDIR .
```