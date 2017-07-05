# Need for the function
The data from the experiments is prone to have measurement noise which is assumed to be Gaussian white in nature. Further, the sensor on the robot's base link is at a prefixed arbitrary location. However, kinematic data from ReDySim is free of measurement noise and the data provided for the base link is about its geometric centre. Hence, this code snippet has to transform the simulated data to mimic the real data.

# Inputs
## Function arguments
- Robot make
- Sensor position on the robot

## Run time inputs
- Predefined location of the simulation data, real data, and the config files
- Noise type and its level

# Output
- Real state, momentum and time data as .dat files in the predefined folder

# Requirements from the function
- Transform the kinematic data which is wrt CoM based inertial frame to sensor based inertial frame
- Change the reference frame of momentum to sensor based inertial frame
- Add measurement noise to all the states and momentum data

# Features required
- Given the robot type, fetch the simulated data files
- Understand the robot's make from the inputs file available at a predefined location
