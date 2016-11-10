Welcome to the TSim wiki!

TSim Matlab scripts were updated 10 Nov 2016.  User guide updates are still pending.
Here is the list of what has changed:

* Added TSIM_location() function which returns the value of the TSIM_DIR environmental variable.  This should have been set to the location of your TSIM installation.
* To reduce test time, commented out calls to trajectory animation in many places in which they occur.  The function is still operational and can be uncommented if desired.
* Added a differentiate() function which replaced inline code used previously
* AttitudeTrajectory:
  * added low pass filtering option for orientations
  * swapped out quaternion normalization functions
  * added calls to new differentiate() function
  * turned grid “on” on plots.
  * Modified savePlot() calls
  * Added data_dump() function
* CompositeTrajectory:
  * Modified savePlot() calls
  * Added data_dump() function
* Env:
  * Deleted generic ENU option
  * Renamed “AccelAtRest” to “gravity”
  * Reworked initialization of magnetic calculator and gravity properties
  * * Added report() function
* ExampleSensorPod
  * Updated default model parameters
  * Added ability to save and restore sensor state information
  * Can now collect & plot gyro output  plus drift over time
  * Added report generation function
* IdealSensorPod
  * Refactored report generation across multiple class types
  * Modified savePlot() calls
  * turned grid “on” on plots.
  * Misc other updates for consistency with other class changes
* PositionTrajectory
  * Modified savePlot() calls
  * Added data_dump function
* avatar
  * changed some graphic options
* savePlot
  * Now calls process_plot();
* single_axis_sensor_model_2
  * added “type” property
* three_axis_sensor_model_1
  * updated noise models
  * added “type” property
  * enhanced constructor
  * added add_scale_factor(), set_gain(), set_offset() functions
  * Modified corrupt() function to also output gyro offset plus drift
  * Added report function
* Added vertical_cursors()  function previously published on mathworks.com/matlabcentral/answers
* Added avg_quaternion_markley() function originally published by Tolga Birdal.
* Added fix_quaternion_polarity() function to force q0 to always be positive (a common convention)
* Added normalize_quaternion() function.  Removed normalize() function.
* Added process_plot() function, which forces a standard set of dimensions on a graph prior to saving it as PDF
* Deleted quaternion_to_eulers() and added quaternion_to_eulers_AndrENU/NED/Win8.  Added quaternions_to_eulers().
* Added standard_orientation() utility function
* Removed testDeadZone() function.
