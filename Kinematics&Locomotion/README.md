# Pembagian Tugas Project Robot


## 2. Kinematics and Locomotion

**Tim Terlibat:** Shaq, Ara, Khanyfa  
**Fokus Utama:** Mengatur sistem gerak robot hexapod, inverse kinematics, pola langkah, dan kontrol servo Dynamixel. Terutama ubah kode dari ros1 ke ros2 jazzy



### 2.1 Konfigurasi `hexapod_controller`

**PIC:** Shaq

**Detail Tugas:**
- hexapod_controller (gait.cpp/h, control.cpp/h, hexapod_controller.cpp, joint_command_publisher.cpp)
- hexapod_msgs



### 2.2 Inverse Kinematics pada Kaki dan Claw

**PIC:** Khanyfa
**Detail Tugas:**
-  hexapod_descripsion
- hexapod_controller (ik.cpp/h, servo_driver.cpp/h)

### 2.3 Gerakan Kaki Robot di Uneven Terrain

**PIC:** Ara

**Detail Tugas:**
- hexapod_gazebo
- hexapod_navigation
- gazebo_odom

### 2.4 Konfigurasi Servo Driver Dynamixel

**PIC:** Shaq

**Detail Tugas:**
- dynamixel_dk
- hexapod_bringup

| Task Section | Task Description | Related Folder(s) |
| :--- | :--- | :--- |
| **2.1** | Movement logic & Teleop | `hexapod_controller`, `hexapod_msgs` |
| **2.2** | Math & Physical Dimensions | `hexapod_description`, `hexapod_controller` |
| **2.3** | Simulation & Testing Gaits | `hexapod_gazebo`, `hexapod_navigation`, `gazebo_odom` |
| **2.4** | Physical Motor Hardware | `dynamixel_sdk`, `hexapod_bringup` |

---


