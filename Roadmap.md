### Guidelines

:white_check_mark: done

:hotsprings: in progress

:x: not started
____

## :x: Beta
### Models
#### Mesh?

#### Trk?

### Parser
#### Nii

#### VTK

#### TRK

### Helpers
#### Frame (no fancy reslicing but low memory footprint)

### Shaders
#### Data shaders
* Multiple (2) volumes (use RG for first volume and BA for second volume)
* Volume rendering

### Tools
#### Build system

#### Tag/version mechanism
___

## :hotsprings: Alpha
### Models

#### Frame
* :hotsprings: structure
* :hotsprings: methods

#### Stack
* :hotsprings: structure
* :hotsprings: methods

#### Series
* :hotsprings: structure
* :hotsprings: methods

### Parsers
#### DCM
* :hotsprings: grayscale
* :hotsprings: rgb
* :hotsprings: compressed (j2k)
* :hotsprings: int8, unit8, int16, unit16

### Loaders
#### DCM
* :hotsprings: Creates series
* :hotsprings: Returns stack helper

### Shaders
#### Stack

### Helpers
#### Stack (should be "slice helper")
* :hotsprings: bouding box
* :hotsprings: slice
* :hotsprings: slice border

#### Othogonal

### Geometries
#### Slice
* :hotsprings: oriented slice in a box

#### Orthogonal
* :hotsprings: 3 orthogonal slices in a box

### Widgets

### Examples
#### Linked  views

#### Dicom upload