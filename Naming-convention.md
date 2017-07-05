Each word in a variable and function name has to be separated by an underscore. <br/>

For position vectors, the name should include the point being referred to and the frame of reference. If the reference frame is not mentioned, then by default, it is the inertial frame of reference. <br/>
__Examples:__ <br/>
- Link CoM position vector in its corresponding link frame: link_com_position_link_frame
- Sensor position in inertial frame: base_sensor_position
- Position vector connecting sensor origin to joints on the base link in the inertial frame: base_arm_joint_base_sensor_position_base_sensor

For rotation matrices, the name should start with rot_mat followed by the frame being seen followed by the reference frame. If the reference frame is the inertial frame, then it is not required int he name. <br/>
__Examples:__ <br/>
- Link CoM frame in the corresponding link frame (also the previous joint frame): rot_mat_link_com_link_frame
- Link CoM frame in the inertial: rot_mat_link_com


