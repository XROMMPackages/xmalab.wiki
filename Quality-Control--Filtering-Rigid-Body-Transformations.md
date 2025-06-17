When you have created all rigid bodies, you have to check the rigid body transformations and filter them. 

First, view unfiltered rigid body transformations. All translations and rotations should be fairly smooth. If not, go back and refine the points. Note that these motions are in the coordinate system of the calibration cube, so pitch, roll and yaw likely have no biological meaning.

![image](https://github.com/user-attachments/assets/276d1dad-7456-461e-8487-8c37b8590b6b)

Filter Rigid Body Transformations  
  - Select the cog wheel icon to the right of the '+' sign up near the trial name;   
  - Enter the Frame Rate and Cutoff frequency (rule of thumb; the cutoff frequency should be no lower than 5 times the fastest frequency of the motion; start with 10x);  
  - Select 'Both' (filtered and unfiltered) in plot window and click 'Update'. 

![image](https://github.com/user-attachments/assets/253b006c-41f8-4cb9-b5f4-1a9ea476b032)

Rigid bodies can be filtered at different frequencies:  
  - Click on the cube next to a rigid body in the Points window;  
  - Select 'Override Trial Cutoff Frequency';  
  - Enter a new cutoff frequency;  
  - Click 'OK' in the Rigid Body window;  
  - Click 'Update' in the Plot window and select 'Both'.

An example of over-filtered data is shown below. The filtering has changed the shape of the curve.

![image](https://github.com/user-attachments/assets/45d3b9df-25f7-41d9-8042-fb94eec43cc8)

View the Rigid Body Error in the Plot Window. If there are bad frames, go back and fix them. The filtered rigid body error is generally slightly worse than the unfiltered error. A large difference can indicate too much filtering (cutoff frequency is too low relative to the frequency components of the motion).

![image](https://github.com/user-attachments/assets/e790445c-d0c2-4376-ab08-d9d253f92519)