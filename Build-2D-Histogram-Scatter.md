This menu function calculates 2D histogram for two channels.  
When you start it, file opening dialog is shown.   
As an input you need to provide multi-channel (more than 2) image in:
* [BioFormats-supported](https://www.openmicroscopy.org/bio-formats/) format (tif, lif, czi, etc);
* [BDV](https://imagej.net/plugins/bdv/#multi-view-data-converted-to-xmlhdf5) XML/HDF5 format.
(if you need Zarr support, get in touch).

The input file can have other dimensions (like time **T** or **Z** slices or both),   
they will all be pulled into a single histogram.    
The size of the file is not limited by your RAM,   
the plugin will lazy-load it in small blocks, analyze and work on next.

Once a file was selected, a following menu appears:   
<img width="420" height="561" alt="buildhist_params" src="https://github.com/user-attachments/assets/fc8faa94-b9b5-4bec-b6b8-a794fbaa72a7" />


Here you specify for which channels the 2D histrogram/scatterplot  
is built and how they are mapped on the axis.  
* **Invert Y-axis** will make the lower intensity values of Y axis   
positioned at the bottom of an image.   
* **Axis mapping** can be _Linear_ or _Log_. In case of _Log_, the intensity values   
will be log-scaled _before_ building a histogram ([see why](https://forum.image.sc/t/cytofluorogram-for-multichannel-colocalization-in-logarithmic-axes/117371/4?u=ekatrukha) it is important).  
* **Bins number** per axis can be adjusted.
* **Intensity ranges** per axis can be adjusted too.
* **Add axes names** is handy if you want to remember what is exactly contained in each channel.

After clicking OK, plugin will start the analysis.  
Depending on the file size it can take some time.    
In the end, an image of 2D scatterplot histogram is shown.  
The image is bins X by bins Y and the "intensity values" are pixel counts.  
For large data with many pixels, sometimes it helps  
to apply "_Image -> Math -> Log_" in FIJI, to see the log of counts.

This image comes with its own calibration (taking into account   
the method of intensity mapping, bins number and range).   
So if you hover the mouse over the image, an info line in the FIJI   
will show you counts and original intensity values (see the illustration below).    
<img width="508" height="556" alt="live_view" src="https://github.com/user-attachments/assets/1a3b9fac-c8b6-4957-aa5e-2c294a521fe6" />

If you save this image and open it again later, this "calibrated view" will be lost.    
Then you can use [[Restore Scatter Mapping]] command.   

All the info on the histogram is stored inside the image metadata,   
(you can look at it via _Image-> Show info..._, `BSS` fields). 

It is recommended to save it as TIF, so then all the calibration info is stored too.   

Now that you have it, you can  [[Extract ROIs from Scatter]].