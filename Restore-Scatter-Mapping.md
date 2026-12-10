The 2D histogram image created by the plugin comes with its own calibration  
(the method of intensity mapping, its range, bins number and axis names per channel).  

Without this info, it is hard to map back the values shown in the image.   
The plugin stores the calibration inside the image metadata,
(you can look at it via _Image-> Show info..._, `BSS` fields).  

It is recommended to save the histogram as TIF,   
so that all the calibration info is stored too.  

If you open a stored image and want to see the mapping   
to the true intensity values, run this function on it   
and now when hovering a mouse over it, you will see the counts   
and real intensity values.   

<img width="508" height="556" alt="live_view" src="https://github.com/user-attachments/assets/fd75912a-662e-4c59-b925-23ddd4c944d0" />
