# Image Processing-Based 6-DOF Robotic Arm for Automatic Screw Detection and Manipulation

Mechatronics Engineering graduation thesis — **İstanbul Bilgi University** (January 2026).

**Authors:** Melikşah Altuntaş · Yunus Emre Demirel
**Advisor / Department:** Mechatronics Engineering, Faculty of Engineering and Natural Sciences

## 📄 Thesis Paper

**[➡ Read the full thesis (PDF)](Image-Processing-Based-6-DOF-Robotic-Arm-Thesis.pdf)**

## Abstract

A computer-vision–based robot manipulator that detects target objects through real-time
image analysis, extracts their 3D positional data, and automatically performs precise
manipulation. The system integrates a visual sensing module, a kinematic calculation
unit, and a servo control mechanism:

- **Vision:** color-space transformations, morphological operators, and geometric feature
  extraction (HSV + Hough Circle Transform) to locate target screw holes; stereo vision with
  disparity mapping for real-time 3D position estimation.
- **Kinematics:** manipulator modeled with the Denavit–Hartenberg convention; an inverse
  kinematics solver maps from joint space to task space (forward/inverse kinematics).
- **Control:** eye-to-hand (vision-to-robot) calibration and PID servo control for precise
  positioning.

System validation was performed experimentally under varying conditions, evaluating
positional repeatability and detection accuracy. Results show the system is suitable for
integration into flexible manufacturing systems, intelligent assembly cells, and adaptive
production lines.

**Keywords:** computer vision · robot manipulator · inverse kinematics · automatic assembly · visual servo control

## Topics

`computer-vision` · `stereo-vision` · `6-dof` · `robotic-arm` · `inverse-kinematics`
`denavit-hartenberg` · `opencv` · `hough-transform` · `pid-control` · `mechatronics`
