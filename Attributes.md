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
* **visualization**: true if the artifact is a visualization

## Artifact content
* **data** (array): list of filenames included in the 'data' directory
* **parents** (hash): all the ancestor artifacts are listed as UUID (key), plus a 'self' key for the artifact's metadata. Each key has *metadata* and *action* hashes, plus the *from* array that lists the UUIDs of the artifact's parents. See [a single parent example](attribute-"parents")

* **ancestry** (array): array of lists. `$array[0]` contains the UUID of the artifact (self), `$array[1]` its generators and so and forth up to `$array[-1]` containing the (furthest) original artifact.
