# 7.5 Motor and Adapter Selection

## 7.5.1 Motor Sizing Calculations

### Rotary Platform Motor Calculations

The rotating platform is used to rotate the object during the scanning process. The estimated mass supported by the platform is:

* Turntable Assembly = 0.15 kg
* Acrylic Supports = 0.10 kg
* Maximum Object Weight = 0.50 kg

Total Mass,

m = 0.15 + 0.10 + 0.50

m = 0.75 kg

Force due to weight,

F = mg

F = 0.75 × 9.81

F = 7.36 N

Assuming the turntable radius is 0.08 m,

Required Torque,

T = F × r

T = 7.36 × 0.08

T = 0.589 N-m

Considering a Factor of Safety (FOS) of 1.5,

Total Required Torque

T = 0.589 × 1.5

T = 0.884 N-m

### Motor Selection

Therefore, a **NEMA 17 Stepper Motor** was selected for the rotary platform. The motor provides approximately 1.2 N-m holding torque, which is sufficient for smooth and accurate rotational movement during scanning.

---

### Vertical Motion Motor Calculations

The vertical motion mechanism consists of the rack-and-pinion assembly, carriage, and sensor mount.

* Rack and Pinion Assembly = 0.15 kg
* Acrylic Carriage = 0.10 kg
* Scanner/Sensor Mount = 0.10 kg

Total Mass,

m = 0.35 kg

Force Required,

F = mg

F = 0.35 × 9.81

F = 3.43 N

Assuming a pinion radius of 0.02 m,

Required Torque,

T = F × r

T = 3.43 × 0.02

T = 0.069 N-m

Considering a Factor of Safety of 1.5,

Total Required Torque

T = 0.069 × 1.5

T = 0.104 N-m

### Motor Selection

Therefore, a **NEMA 17 Stepper Motor** was selected for the vertical positioning mechanism. The available motor torque is significantly greater than the required torque, ensuring smooth and reliable vertical movement.

---

### SG90 Servo Motor Calculations

The SG90 servo motor is used for positioning and alignment of the scanning assembly.

Estimated Load = 0.10 kg

Force Required,

F = mg

F = 0.10 × 9.81

F = 0.981 N

Assuming a servo arm length of 0.02 m,

Required Torque,

T = F × r

T = 0.981 × 0.02

T = 0.0196 N-m

The SG90 Servo Motor provides approximately 0.18 N-m (1.8 kg-cm) stall torque.

### Motor Selection

Therefore, the **SG90 Servo Motor** was selected as it provides sufficient torque, precise angular positioning, low power consumption, and easy integration with the control system.

---

## 7.5.2 Adapter Selection

### Power Requirement

NEMA 17 Stepper Motor = 12 V, 1 A

Number of Stepper Motors = 2

Current Required for Stepper Motors

I₁ = 2 × 1

I₁ = 2 A

SG90 Servo Motor Current Requirement

I₂ = 0.5 A

Total Current Required

I = I₁ + I₂

I = 2 + 0.5

I = 2.5 A

Power Required

P = V × I

P = 12 × 2.5

P = 30 W

### Adapter Selection

Therefore, a **12 V, 3 A DC Adapter** was selected to provide sufficient power for both NEMA 17 stepper motors and the SG90 servo motor while maintaining safe and reliable operation.

---

## Conclusion

Two NEMA 17 Stepper Motors were selected to provide rotational and vertical motion for the 3D scanning process. An SG90 Servo Motor was used for positioning and alignment. Based on the calculated power requirements, a 12 V, 3 A DC Adapter was selected to power the complete 3D Scanner prototype efficiently and reliably.
