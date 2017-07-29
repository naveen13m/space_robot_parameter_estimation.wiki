# Need for the function
To obtain a full dimension GKM, certain columns have to be removed which leads to coupling of dynamic parameters. The reduced GKM can only be multiplied with the coupled dynamic parameter vector to satisfy the momentum laws. Further, based on the joint trajectory the consecutive links can be formulated as a compound link with its own compound dynamic parameters. Parameter coupling matrix, when multiplied to the decoupled dynamic parameters, outputs simpled coupled as well as compound coupled parameters.

# Inputs
## Run time inputs
- Total number of links in the system
- Kinematic parameters (Joint twist, link length, link offset, static joint angle)
- Dynamic parameters (Inertia about the link frame, Mass, CoM in the link frame)

# Output
- Reduced parameter vector for all the trajectories
- Parameter coupling matrix (when multiplied by the decoupled vector produces the reduced parameter vector)

# Features required
- Should work for spatial chains as well