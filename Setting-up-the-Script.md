The first part of the script (#### USER INPUT) expects all initial setting. 
In the variable "path" you need to define the file path on your computer, where the CSV-files of your FRAP measurements are located. Please paste the path to the FOLDER. You can see an example right in the provided script. My measurements are located in the folder "S100A11-EGFP_woBLM_29_07_17" and ends with a "/".
In the next varibale "file_name" you define the (hopefully uniform) name of your CSV-files. In my case they were called "test.csv". Important here is that the file name starts with a "/". These path definitions expect folder names that can be iterated (1, 2, 3, ...). The whole file path would then read: ".../S100A11-EGFP_woBLM_29_07_17/1/test.csv".

In the next section you have to provide the column number for the measurement (colMeas), background (colBack) and reference ROI (colFade). The first row is usually the time, at least it is expected in this script. In my example we want to evaluate the column number 2, which contains measurements from the nucleus. The column 3 containts measurements from the cytoplasm, column 4 the background and column 5 the reference ROI.

Now you need to define the interval of the prebleaching phase, that you want to use to to normalise your data. The absolute fluorescence intensities of this interval will be averaged and used as maximum value. In this case, interval refers to the iteration of the measurement in your column and not the time. For example, if you defined 50 prebleaching, 2 bleaching and 50 postbleaching iterations, "preInterVal" would get the value 1:50.
The variable postInterval you set the the first iteration of your postbleaching phase. In the above example you would need to set 53.

The last variable is "measurement_name". Here you can define the name of the output of the script. Two CSV-files, the averaged data and the fitted values, will be stored in the location on your hard drive, that you provided with the variable "path". 

That's it. Now you can run the whole script by clicking on "run" in RStudio or selecting the whole script and pressing "Cmd + Enter".