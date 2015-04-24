## Build basic functionalities for Image visualization
(being used in mi2b2 viewer for instance)

###  Load DCM
* external
* from url
* from HTML5 file object
* from array buffer
* use promise -> blob -> array buffer

### Parse DCM
* image structure
* filled with dicomParser, then dcmjs
* follow dicom multi frame new standards/logic

### Visualize DCM
* visualize "stack". Stack.view? Stack.core? or all in image? (better in stack for modularity)
* spacing is frame-specific whereas geometry is stack-specific

### Basic interaction
* 2d interactor
* camera
* go over frames in a stack
* window-level
* thresholding
* invert colors

### Dev environment
* Gulp
* Example
* Doc
* Testing (ideally 50+ random dicom images)
* Compilation
* Deployment

## Next
* Get pixel intensity at cursor position
* Navigator widget?
* Image Space to LPS in 1 click!
* Multilpe slices visualization
* Reslicing
* N stacks?
* Temporal resolution
* More file formats
* Models
* Tracts