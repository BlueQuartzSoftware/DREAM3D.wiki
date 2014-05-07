**Import Orientation File(s) to H5Ebsd:**
- nothing under Advanced Inputs 

**Read H5Ebsd File:**
- Documentation does not appear to be up to date
- What happens if I uncheck 'Use recommended transformations'? No transformation? 

**Write DREAM3D Data File:**
- nothing under Advanced Inputs

**Threshold Objects**
- multiple features to filter on are 'and' statements? 'or' statements? 

**Align Sections (Misorientation)**

**Segment Features (Misorientation)** 
- What does Active mean? Is it a data array describing weather each feature is active?

BUG: I changed from 'cell data' to something that didn't make sense. When I switched back it still gave me a preflight error. 

**Identify Sample** 
- Not an intuitive name for what it does, but the documentation does clarify.
- Is this supposed to reassign all 'bad voxels' that are not the outside, continuous border? It does not appear to do that in Matlab.


GENERAL: 
- Difference between 'CellData' and 'CellEnsembleData'? 
- Might be useful to label drop down menus. Ie. 'Data Container', 'Attribute Matrix' 
- Might include an Hdf5 type viewer in D3D to see data structure
- In 'Segment Features', I get an error saying an Attribute Matrix with the name 'CellFeatureData' already exists (which it did). Is the only way to overwrite that using the same name to not read it in by unclicking it in Read DREAM3D Data File? 