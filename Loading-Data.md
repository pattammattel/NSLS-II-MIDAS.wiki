
 # Loading an Image
 
 ## Supported Formats
 
 ### XRF Data
 
 MIDAS can unpack fluorescence **.h5 data** from NSLS-II beamlines, HXN, XFM, SRX, and TES.XRF data will be normalized with the I0 (scalar) value on the file. 
 
 ### 2D-XANES Data
 
 2D and 3D **tiff** images (stacks). The list of energies has to be loaded as a separate tiff file (see load energy section below)
 
To open the above data types use the "Open Image Data" option in the File menu and select the file. 

### Create an image stack:
You can also create a 3D image stack from a selection of single tiff files. To do so choose "Open Multiple Files" options from the File menu.



![File_Open](https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/FileOpen.JPG)


Once loaded correctly you should see the image on the top panel and the spectrum on the bottom panel. In case of incorrect formatting or unsupported formats, the bottom left corner of the program shows the error. 

![Image Open](https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/Midas_view.JPG)


<!-- blank line -->
<figure class="video_container">
  <video controls="true" allowfullscreen="true" poster="https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/Midas_view.JPG">
    <source src="path/to/video.mp4" type="https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/midas1.mp4">
  </video>
</figure>
<!-- blank line -->



