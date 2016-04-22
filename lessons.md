# What is a lesson?

# Setup

# Develop

# Tips
## Generate thumbnails
To generate correct thumbnails, we use image magick.

The thumbnail should be colorful and attract the visitor attention.

#### Generate JPG
```
$> convert <IMAGE TO CONVERT> -resize x128 -gravity center -crop 128x128+0+0 +repage -strip thumbnail-128x128.jpg
$> convert <IMAGE TO CONVERT> -resize x256 -gravity center -crop 256x256+0+0 +repage -strip thumbnail-256x256.jpg
```

#### Generate GIF
```
$> convert <IMAGE TO CONVERT> -resize x128 -crop 128x128+0+0 +repage -strip -deconstruct -coalesce thumbnail-128x128.gif
$> convert <IMAGE TO CONVERT> -resize x256 -crop 256x256+0+0 +repage -strip -deconstruct -coalesce thumbnail-256x256.gif
```