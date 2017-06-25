# Need for the function
- Visualise the symbolic regressor matrix
- Get an estimate of the rank of the global regressor matrix

# Inputs
## Function arguments
- Number of links in the system (including the base) (n_l)
- Number of time instants (n_t)

## Run time inputs (symbolic)
- Base frame position (3 X n_t)
- Base frame orientation (3 X n_t)
- Base frame linear velocity (3 X n_t)
- Base frame angular velocity (3 X n_t)
- Joint twist angle (1 X n_l)
- Link length (1 X n_l)
- Joint offset (1 X n_l)
- Joint angular position (n_t X (n_l - 1))
- Joint angular speed (n_t X (n_l - 1))

# Output
- Rank of the global regressor matrix

# Derived data size
- Rotation matrix wrt previous frame (3 X 3 X n_t X n_l)
- Rotation matrix wrt global frame (3 X 3 X n_t X n_l)
- Link frame position (3 X n_t X n_l)
- Link frame linear velocity (3 X n_t X n_l)
- Link frame angular velocity (3 X n_t X n_l)
