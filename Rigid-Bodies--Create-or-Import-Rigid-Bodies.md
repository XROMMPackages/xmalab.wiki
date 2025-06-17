Rigid bodies are solid bodies that do not deform. In XMALab, we group markers of the same bone into a single rigid body. We use these to animate the bones later on in Maya.

First, create Rigid Bodies:  
- In XMALab, select the points of one bone in the Points window.   
- Right-click and select 'Create Rigid Body from selected'. 
  You can also add points to rigid bodies later when you right-click on them and select 'Add selected to Rigid Body' which gives you a pop-up window to select the Rigid Body you need.  
  - Repeat until all the bones have one rigid body. You will now see that the points are grouped together per rigid body.

![image](https://github.com/user-attachments/assets/4bd3a67c-2c31-4aa0-859a-9634c14f1ea1)

Next, you need to get "CT marker coordinates" for setting the rigid bodies. This is explained on the *vAv2* and
*CTex* Maya shelftool pages, See [XROMM Maya Tools Shelf Overview](https://github.com/XROMMPackages/xromm_mayatools/wiki).   

Then, when you have the CT marker coordinates, you can load them into XMAPortal:  
  - Click on the red cube in the Points window to set the rigid body correspondences from the CT marker .csv files  
  - Click 'Set Body from File'  
  - Select the correct CT_Markers file  
  - Select 'Draw Rigid Body'  
  - Select the color you want  
  - Make sure 'Rigid Body Constellations' is selected from the Display Options menu  
  - Repeat until all rigid bodies are done, you should see colored lines connecting the points of all of your rigid bodies.

Now, you will need to filter the rigid body transformations. For instructions, see *Rigid Bodies: Refinement based on Tracked Data* ([Table of Contents](https://github.com/XROMMPackages/xmalab/wiki/Home))

![image](https://github.com/user-attachments/assets/02bc2ffe-cf1c-4ae3-a841-95fa9bd2d3a2)

![image](https://github.com/user-attachments/assets/3e41ec88-fc37-435b-a832-a45ebb62a0a7)

You can also select 3D World View from the View Menu to see your rigid bodies.
![image](https://github.com/user-attachments/assets/5dcc09e5-71a7-4dde-941c-34d16032868f)