# Face Recognition Access Control System

Bachelor's thesis project, ITMO University, Faculty of Control Systems and Robotics, 2023.
Thesis grade: 5/5 (Excellent).
Supervisor: Olga Slita, Associate Professor, ITMO University.

A working physical prototype of a door that recognizes a registered user by face and opens automatically. The project covers the whole chain: system architecture, component selection, control-system modelling, wiring, Python software, mechanical design, 3D printing, assembly and testing.

**Author:** Maria Seturidze ([GitHub](https://github.com/crazy-elf) · [LinkedIn](https://www.linkedin.com/in/mariaseturidze))

**Live demo, the system recognizes the user, the LED turns green and the door opens:**

https://github.com/user-attachments/assets/96a4615d-896e-4402-870c-a879a2eefcf8


## Results

| Metric | Requirement | Result |
|---|---|---|
| User appears in front of the camera to door starts opening | 5 s or less | 2 s (measured on the prototype) |
| Full door opening (90 degrees) | 3 s or less | about 0.3 s transient time (modelled in MATLAB/Simulink) |

The parameters obtained from the model and the assembled prototype met the technical requirements of the thesis.

## How it works

1. The camera captures frames in real time.
2. The system detects a face and encodes it as a feature vector.
3. The encoding is compared with the database of registered users. Faces count as a match when the vector distance is below 0.6.
4. An RGB LED shows the result:
   - steady green: the user is recognized and access is granted;
   - steady red: the face is processed but not found among registered users;
   - red blinking three times: an error while processing the image.
5. After the green signal, the servo opens the door by 90 degrees and then returns it to the initial position.

The door drive was described as a chain of controller, DC motor and gearbox. Its transfer function was derived from the DC motor equations and simulated in MATLAB/Simulink before the physical build.

Why 2D face recognition: 2D, 3D, skin-texture and thermal approaches were compared. 2D recognition was the most feasible within the hardware, data, cost and implementation limits of the project.

![Assembled prototype](images/prototype.jpg)

## Hardware

- **Raspberry Pi 4 Model B, 4 GB:** image processing, access decision and GPIO control
- **AverMedia PW313 camera:** 1080p, 30 fps, 65 degree field of view
- **SG90 servo:** 180 degree range, 100 ms per 60 degrees, 1.6 kg·cm torque
- **BL-L515RGBW-CC RGB LED:** visual feedback
- **Door model:** 70 × 200 × 10 mm, about 150 g, designed in SOLIDWORKS and 3D-printed in ABS

The servo and the LED are connected through the Raspberry Pi 40-pin GPIO header according to the wiring schematic in the presentation.

![Door model in SOLIDWORKS](images/door-cad.jpg)

## Software

Python, OpenCV, face_recognition, NumPy, gpiozero.

Face detection and encoding use established computer-vision libraries. My part was the system integration: the decision and control logic, GPIO interfacing, and connecting recognition results to the LED and the servo.

## My work

- System architecture and hardware selection
- Face recognition pipeline and Python implementation
- Electronics, wiring and servo integration
- Mechanical design in SOLIDWORKS and 3D printing
- Control-system modelling in MATLAB/Simulink and experimental testing

## Repository contents

```
docs/
  Maria_Seturidze_Access_Control_Engineering_Portfolio.pdf   project presentation
images/
  demo.jpg        live demonstration
  prototype.jpg   assembled prototype with Raspberry Pi and wiring
  door-cad.jpg    door model in SOLIDWORKS
```

## Presentation

[View the thesis presentation (PDF)](docs/Maria_Seturidze_Access_Control_Engineering_Portfolio.pdf)
