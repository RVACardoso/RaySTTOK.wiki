Welcome to the RaySTTOK wiki!

# `class RaySTTOK`

Allows easy ray-tracing simulations within the environment of ISTTOK's tomography system. It implements several possible radiation sources and enables the simulation of their corresponding detector measurements.

### &nbsp;&nbsp;&nbsp;&nbsp;  Parameters: 
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   **reflections** (bool) - True if the simulation should take into account reflections in the vessel's inner   walls, False otherwise. Default is                                True.

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **pixel_samples** (int) - Number of samples per pixel used for the Monte-Carlo integral computation.  Default is 2000.

* ## `check_scene()`

   Uses Raysect's pinhole camera to display the current simulation environment. It is very useful during the positioning of the simulated objects.
                   
* ## `add_isttok()`

   Adds ISTTOK's vessel, top and outer pinhole cameras, and the 32 tomography detectors to the simulation environment. It is called by the constructor.

* ## `place_source()`

   Abstract method that allows easy placement of any desired radiation source into the simulation environment.

* ## `place_lamp()`

   Adds a cylindrical lamp with 4.1mm of diameter to the simulation environment. The lamp's position inside the vessel can be customised.

   ### Parameters: 
     * **radius** (float) - Distance between the lamp's position and the center of the vessel in meters.
     * **angle** (int) - Angle in degrees between the lamp's position and the positive xx semi-axis.

* ## `plot_lamp_tomogram()`

   Displays the tomogram corresponding to the placement of the lamp in a specific position. It is called by the place_lamp() method.

   ### Parameters: 
     * **radius** (float) - Distance between the lamp's position and the center of the vessel in meters.
     * **angle** (int) - Angle in degrees between the lamp's position and the positive xx semi-axis.

* ## `place_plasma()`

   Adds a synthetic plasma emissivity profile to the simulation environment. Such a profile can correspond to a Gaussian function or a random Fourier-Bessel decomposition.

   ### Parameters: 
     * **shape** (string) - Either "gaussian" or "bessel". Function used to obtain the synthetic emissivity profile. 
     * **emissiv_gain** (float) - Multiplicative factor to scale the emissivity profile. Default is 1.0.  
     * **mean** (array-like) - Only available for "gaussian" shape. List or array with 2 elements corresponding to the gaussian centre in the xx and yy directions.
     * **cov** (array-like) - Only available for "gaussian" shape. Matrix with dimensions 2x2, corresponding to the positive semi-definite covariance matrix of the gaussian function.

* ## `place_single_pixel()`

   Discretises the vessel's cross-section into a grid and creates a single radiative pixel with emissivity 1 W/m^3.

   ### Parameters: 
     * **pixel_side** (int) - Lenght of the grid's side. The vessel's cross-section is discretized into a pixel_side x pixel_side grid.
     * **pixel_id** (int) - Number of the radiative pixel. From 0 to pixel_side x pixel_side, with 0 corresponding to the top left pixel.

* ## `simulate_rays()`

   Computes the detector measurements corresponding to the current simulation environment.

   ### Parameters: 
     * **pixels** (array-like) - Set of detectors, from 0 to 15, whose meausurements should be computed.
   ### Returns: 
     * **top_data** (numpy.ndarray) - Simulated detector measurements for the top camera.
     * **out_data** (numpy.ndarray) - Simulated detector measurements for the outer camera.

* ## `plot_detectors()`

    Displays the simulated detector measurements.

* ## `print_detectors()`

    Prints the simulated detector measurements.

* ## `get_proj_matrix()`

   Discretizes the vessel's cross-section into a grid and computes ISTTOK's projection matrix by simulating the effects that each grid pixel has on the detectors.

   ### Parameters: 
         * **pixel_side** (int) - Lenght of the grid's side. The vessel's cross-section is discretized into a pixel_side x pixel_side grid.
         * **out_file** (string) - Name of the file where the projection matrix should be saved.

* ## `plot_line_matrix()`

    Plots a line of the projection matrix. Each line of this matrix corresponds to effects that each pixel has on a specific detector. Thus, the present plot shows the viewing geometries for each detector.

   ### Parameters: 
         * **line** (int) - Number of the detector. From 0 to 31, with 0-15 corresponding to the top camera and 16 to 31 to the outer camera.
         * **mat_file** (string) - Name of file where the projection matrix is saved. This file should have extension ".npy".

* ## `show_plots()`

    Shows the previously made plots.
