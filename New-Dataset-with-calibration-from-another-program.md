XMALab also allows to use its functionality when the cameras were calibrated outside of XMALab. In order to use your own calibration data start by clicking "New dataset with external calibration".
![image](https://github.com/user-attachments/assets/bb31c9af-6efb-458a-adf4-47c32c766ad8)
or
![image](https://github.com/user-attachments/assets/24b412ea-ab69-4f3a-be59-141192325467)

In the next steps you will be asked how many cameras your setup is using. Once you entered the data a dialog for each camera will appear in the calibration workspace.
![image](https://github.com/user-attachments/assets/286c7802-f47b-4ca7-8d68-04dfd7f79853)

Here you will have to enter: the image size, the camera matrix containing the focal lengths in x and y and the principal point of the image in x and y, the rotationmatrix and the translation of the camera, as well as the optional distortion parameters. Once all parameters are entered you need to hit APPLY before your changes take effect.

You can also load mayacam files to enter all the values from the file but you still have to click apply before the changes are set in your dataset. A link to download matlab scripts for saving mayacams and for converting a projectionmatrix/dlt-coefficients from e.g. EasyWand can be downloaded [here](https://github.com/XROMMPackages/xmalab/releases/download/Additional/externalCalibration_Matlab_scripts.zip). 

XMALab uses the OpenCV pinhole camera model. For more information we recommend to read [the calibration reference of the OpenCV documentation](https://docs.opencv.org/3.3.0/d9/d0c/group__calib3d.html)