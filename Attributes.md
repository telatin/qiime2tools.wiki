An artifact has a series of defined attributes:

## Object related parameters
* **filename_arg**: the filename passed by the user via the _new()_ method (the user will supply a _filename_ attribute).
* **filename**: the absolute path to the filename passed by the user.
* **unzip_path**: the path to the `unzip` binary (default: "unzip", the user will supply an _unzip_ attribute). 
* **debug**: enable debug mode (default: 0)
* **verbose**: enable verbose mode (default: 0)

## Artifact attributes
* **loaded**: true if loading of attributes succeded
* **id**: UUID v4 of the artifact
* **version**: Qiime2 framework used to create the artifact
* **archive**: Artifact archive version
* **imported**: True if the artifact is a primary artifact (imported from files, not derived from another artifact).
* visualization: true if the artifact is a visualization
* data (array):
* parents:
* ancestry:
