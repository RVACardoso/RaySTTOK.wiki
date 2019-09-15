Welcome to the RaySTTOK wiki!

# `class RaySTTOK`

Allows easy ray-tracing simulations within the environment of ISTTOK's tomography system. It implements several possible radiation sources and allows the simulation of their corresponding detector measurements.

### &nbsp;&nbsp;&nbsp;&nbsp;  Parameters: 
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   **reflections** (bool) - True if the simulation should take into account reflections in the vessel's inner   walls, False otherwise. Default is True.

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **pixel_samples** (int) - Number of samples per pixel used for the Monte-Carlo integral computation.  Default is 2000.

* ## `check_scene()`

   Uses Raysect's pinhole camera to display the current simulation environment. It is very useful during the positioning of the simulated objects.
                   
* ## `add_isttok()`

   Adds ISTTOK's vessel, top and outer pinhole cameras, and the 32 tomography detectors to the simulation environment. It is called by the constructor.

* ## `place_source()`

   Abstract method that allows easy placement of any desired radiation source into the simulation environment.

* ## `place_lamp()`

   Adds a cylindrical lamp with 4.1mm of diameter to the simulation environment. The lamp's position inside the vessel can be customized.

   ### Parameters: 
     * **radius** (float) - Distance between the lamp's position and the center of the vessel in meters.
     * **angle** (int) - Angle in degrees between the lamp's position and the positive xx semi-axis.







* ## `reconstruct_profile()`

   Reconstructs the emissivity profile corresponding to a particular set of top and outer cameras' detector measurements.

   ### Parameters: 
     **real_detectors** (array-like) - Set of 32 detector measurements obtained from ISTTOK's tomography signals.
   ### Returns: 
     * **pred_tomogram** (numpy.ndarray) - Predicted emissivity profile.
     * **pred_detect** (numpy.ndarray) - Detector measurements corresponding to the predicted emissivity profile.
