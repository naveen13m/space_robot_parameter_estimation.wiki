# Need for the function
To obtain a full dimension GKM certain columns have to be removed which leads to coupling of dynamic parameters. The reduced GKM can only be multiplied with the coupled dynamic parameter vector to satisfy the momentum laws. Further, when based on the trajectory the consecutive links can be formulated as a compound link with it compound dynamic parameters. A matrix which relates the decoupled dynamic parameters of the links with the coupled simple, as well as compound parameters, is the parameter coupling matrix.

# Inputs
## Run time inputs
- Total number of links in the system
- Kinematic parameters (Joint twist, link length, link offset, static joint angle)
- Dynamic parameters (Inertia about the link frame, Mass, CoM in the link frame)

# Output
- Reduced parameter vector for all the trajectories
- Parameter coupling matrix which when multiplied by the decoupled vector produces the reduced parameter vector

# Features required
- Should work for spatial chains as well