Features we want to have:

Data visualization
*  Multichannel RGB images: we need to support multichannel images, in US for instance
*  Time series: Some sequences allow operator to acquire time series. We should be able to visualize it (as a mosaic or not?)
*  Multiple frames: we should allow the user to visualize a Z stack as a mosaic and vice-versa. (be careful with time series)
*  Switch between Image/Patient space easily to be able to match models if any. Spacing should remain the same, only orientation should be adapted.
*  Support LUTs

File format support
*  All modalities/file formats
*  JPEG compressed dcms

Events handling
*  Bind interactors/events easily
*  Switch to turn on/off events. It is needed if we want to drag a renderer around, without affecting what is being renderer.

Widget
* Shared Pointer: the idea it to have a unique object using sprites. Users can point something or "track mouse". It will update the pointer position. The position of the pointer is then updated for all the collaborators

Volume object
* return raw data array to create thumbnail
* should be dicom like (x frames)