# TODO

**Done for the new release**

+ Fixed *boundary line in ccx_dom.inp: added missig NEW|MOD values of parameter OP.

+ In the HTML help window line breaks are replaced by spaces, avoiding words to be glued together.

**Improvements and bugfixes:**

- Get all keyword arguments from the manual.

- Better ViewSurfaceWithEdges - implement it manually without EdgeVisibilityOn().

- Better surface highlight: remove original face for pure color.

- During keyword's edit parse arguments and pass them to Dialog. Reparse *NODE, *ELEMENT, *NSET or *ELSET after edit.

- Do not remove comments. Include them into apropriate tree item's INP_code.

- There is a glitch in the graphics window. If you click left and drag even just a little, then the model disappears. I guess this is due to inappropriate center of rotation. Recovery is by the Fit view button. Middle-drag and right-drag work ok.

- "I am not quite sure, what the intended workflow is. I'd expect some representation (object tree) of what has been imported and/or has been already defined. The tree in the CAE window seems to be just sort of a menu but not an actual object tree."

**New features:**

- PDF manual for beginners

- Visualize BC's, constraints and loads in VTK.

- Python code (*PYTHON keyword) in INP_code for step repetition and other kind of model generation.

- Save display options.

- Run job from CAE. Settings for path to *ccx* command.

- Import certain keyword with descendants (tree branch) from INP-file.

- Import mesh from FRD, [VTK](https://lorensen.github.io/VTKExamples/site/Python/IO/ReadLegacyUnstructuredGrid/), [VTU](https://lorensen.github.io/VTKExamples/site/Python/IO/ReadUnstructuredGrid/), [Gmsh](http://gmsh.info/), UNV.

- Prool's INP-templates. Materials library - set of INP files or one big file with all materials.

- Include 'Examples' into releases. Martin Kraska examples. HTML page with tags/groups for all INP files.

- Interactor to select nodes and elements for model construction.

- Open 'New keyword' dialog in a tab, not in separate window. Ctrl+Tab to switch between tabs.

- In 'New keyword' dialog propose implementation variants for corresponding keyword arguments.

<!--
    DistanceBetweenPoints:  
    https://lorensen.github.io/VTKExamples/site/Python/SimpleOperations/DistanceBetweenPoints/

    Screenshot:  
    https://lorensen.github.io/VTKExamples/site/Python/Utilities/Screenshot/

    Text actor for displaying model info:  
    https://lorensen.github.io/VTKExamples/site/Python/GeometricObjects/TextActor/
-->
