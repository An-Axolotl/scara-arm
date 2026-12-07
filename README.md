# SCARA Robot Arm

<table>
  <tr>
    <td align="center" width="50%"><img src="images/scara_assembled.png" alt="The finished SCARA arm, background removed"></td>
    <td align="center" width="50%"><img src="images/scara_parts.png" alt="All printed parts laid out before assembly: base with linear rods, arm links, gripper and covers, background removed"></td>
  </tr>
  <tr>
    <td align="center"><sub>Finished arm</sub></td>
    <td align="center"><sub>Printed parts before assembly</sub></td>
  </tr>
</table>

<p align="center">
  <img src="images/arm_joints.gif" alt="Arm swinging on its shoulder and elbow joints" height="420">
  <img src="images/arm_wrist.gif" alt="Arm rotating while the wrist turns" height="420">
</p>
<p align="center">
  <img src="images/gripper.gif" alt="Close-up of the gripper rotating" width="480">
</p>

My build of How To Mechatronics' open-source 4-axis SCARA arm ([tutorial](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/) by Dejan Nedelkovski). I 3D printed, assembled and wired the arm; all four axes and the gripper run under Arduino control.

- **Axes:** two arm joints, wrist rotation and a lead-screw Z axis on four linear rods
- **Actuation:** four NEMA 17 steppers with belt reductions and a servo gripper
- **Electronics:** Arduino UNO, CNC shield, A4988 drivers, 12 V supply
- **Structure:** 3D-printed PLA

## Design and code

The design and code belong to How To Mechatronics; this repository only documents my build.

- [Build guide](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/)
- [Arduino firmware and Processing GUI](https://howtomechatronics.com/download/scara-robot-arduino-and-processing-codes/)
- [STL files](https://cults3d.com/en/3d-model/various/scara-robot-arm)
