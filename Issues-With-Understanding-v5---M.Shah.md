**Import Orientation File(s) to H5Ebsd:**
- nothing under Advanced Inputs 

**Read H5Ebsd File:**
- BUG:Sometimes when I open D3D (also happens in Read D3D Data File), ReadH5ebsd does not recognize that my file exists even though the path is correct. When I rebuild, the problem disappears. Also, I can just 'select' my file and it works too. 
- Documentation does not appear to be up to date
- What happens if I uncheck 'Use recommended transformations'? No transformation? 

**Write DREAM3D Data File:**
- nothing under Advanced Inputs

**Threshold Objects**
- multiple features to filter on are 'and' statements? 'or' statements? 

**Align Sections (Misorientation)**
BUG: I changed from 'cell data' to something that didn't make sense. When I switched back it still gave me a preflight error. 

**Minimum Size Filter** 
BUG: In Advance Inputs, under Feature Phases, the default Attribute Matrix Selection is "CellFeatureData", and the default Data Array Selection is "Active". I can switch the Data Array selection to "Phase" even though if I look at the HDF5, "Phase" does not exist in CellFeatureData. If you toy with it a little, (change from "CellFeatureData" to "CellData" and back to "CellFeatureData", "Phase" no longer shows up as an option. 

**Segment Features (Misorientation)** 
- What does Active mean? Is it a data array describing weather each feature is active?



**Identify Sample** 
- Not an intuitive name for what it does, but the documentation does clarify.
- Is this supposed to reassign all 'bad voxels' that are not the outside, continuous border? It does not appear to do that in Matlab.


GENERAL: 
- Difference between 'CellData' and 'CellEnsembleData'? 
- Why call it 'CellFeatureData?' 
- Might be useful to label drop down menus. Ie. 'Data Container', 'Attribute Matrix' 
- Might include an Hdf5 type viewer in D3D to see data structure
- In 'Segment Features', I get an error saying an Attribute Matrix with the name 'CellFeatureData' already exists (which it did). Is the only way to overwrite that using the same name to not read it in by unclicking it in Read DREAM3D Data File? 
- BUG: if you hit GO button, pipeline looks error free when it isn't