# Need for the function
- Visualise the symbolic regressor matrix
- Get an estimate of the rank of the global regressor matrix

# Inputs
## Function arguments
- Number of links in the system (including the base) (n_l)
- Number of time instants (n_t)

## Run time inputs (symbolic)
- Link frame positions (3 X 1 X n_t X n_l)
- Base frame orientation (1 X 3 X n_t) 
- Joint angular position (n_t X (n_l - 1))
- Joint angular speed (n_t X (n_l - 1))
- Joint twist angle (1 X n_l)
- Link length (1 X n_l)
- Joint offset (1 X n_l)

# Output
- Rank of the global regressor matrix


