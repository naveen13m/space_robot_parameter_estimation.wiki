Each word in a variable and function name has to be separated by an underscore. <br/>

For position vectors, the name should include its head, tip and the frame of reference. If the reference frame is not mentioned, then by default, it is the inertial frame of reference. If the tip is not mentioned, then it is the origin of the inertial frame. <br/>
head_tip_position_reference_frame <br/>
__Example:__ <br/>
- Link CoM position vector in its corresponding link frame: link_com_link_origin_position_link_frame
- Link CoM position vector in the previous link frame: link_com_link_origin_position_prev_link_frame
- Link CoM position vector in the inertial frame: link_com_position

For rotation matrices, the name should start with rot_mat followed by the frame being seen followed by the reference frame. If the reference frame is the inertial frame, then it is not required in the name. <br/>
__Examples:__ <br/>
- Link CoM frame in the corresponding link frame (also the previous joint frame): rot_mat_link_com_link_frame
- Link CoM frame in the inertial: rot_mat_link_com


