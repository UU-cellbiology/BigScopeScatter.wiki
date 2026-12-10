At this point it is assumed that you've run [[Build 2D Histogram Scatter]] command  
and want to extract some regions of a histogram back to  volumetric image file.    

So at this stage:
* the histogram image with calibration should be open and active (selected) in FIJI;
* there should be some ROIs in [ROI Manager](https://imagej.net/ij/docs/menus/analyze.html#manager),  
that were drawn on the histogram.   

Per each ROI the plugin will create a dataset of the same size as the original,
initially with zero values.   
But then only pixels/voxels located inside the ROI   
will be populated with real intensity values (or ratio, see below).  

Once you run a command, the following dialog appears:  
<img width="347" height="340" alt="Extract_ROI_dialog" src="https://github.com/user-attachments/assets/1944fee5-2419-41d3-916f-be1f54866180" />
* **Image** field defines what kind of image would be extracted per ROI. 
    * **Scatter ROIs (2 channels)** will make a two-channel image with non-zero intensity only inside the ROI;
    * **Ratio axes X/Y or Y/X** will produce a single-channel image with specified intensity ratio (inside the ROI).
* **Extract to** has two options: "show in FIJI" or "Save as TIFFs".
* If **Subtract background** is selected, each channel intensity of the output would be subtracted with specified values.

That is pretty much everything.