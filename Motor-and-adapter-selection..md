# 9. MOTOR AND ADAPTER SELECTION

## 9.1 INTRODUCTION

Motor and adapter selection is an important part of the Wall Painting Machine design. The motor provides the mechanical movement required to move the painting roller vertically along the wall, while the adapter supplies the electrical power required by the motor and control circuit.

The selected components should provide sufficient torque or thrust, suitable movement speed, reliable operation, and compatibility with the electrical control system.

The main factors considered during selection are:

- Load carried by the motor or actuator
- Required vertical travel distance
- Desired movement speed
- Torque or thrust requirement
- Operating voltage and current
- Power consumption
- Compatibility with the motor driver
- Safety and availability of components
- Overall cost

---

## 9.2 MOTOR SELECTION

### 9.2.1 Purpose of the Motor

The motor is used to drive the vertical movement mechanism of the Wall Painting Machine. It moves the roller assembly along the supporting frame to apply paint to the wall.

Depending on the final mechanical design, the motor may drive a belt-and-pulley mechanism, a lead screw, or a geared transmission.

### 9.2.2 Proposed Motor Type

A **12 V DC geared motor** is a possible option for driving a suitable belt or pulley mechanism. A geared motor provides reduced output speed and increased output torque compared with a high-speed motor of similar design.

However, the motor must be selected only after calculating the required torque and checking the actual load. If the roller assembly is raised vertically, the drive must also safely support the load and prevent uncontrolled downward movement when power is removed.

A properly rated linear actuator is an alternative if the design requires direct linear motion.

### 9.2.3 Motor Selection Criteria

| Sl. No. | Parameter | Requirement |
|---:|---|---|
| 1 | Motor type | DC geared motor or suitable linear actuator |
| 2 | Rated voltage | Compatible with the selected power supply |
| 3 | Output torque or thrust | Sufficient for the moving assembly and friction |
| 4 | Speed | Suitable for the required painting movement |
| 5 | Current rating | Within the motor driver's and power supply's ratings |
| 6 | Duty cycle | Suitable for the intended operating duration |
| 7 | Mounting arrangement | Compatible with the supporting frame |
| 8 | Speed control | Compatible with the selected controller or driver |
| 9 | Safety | Must prevent uncontrolled movement of the vertical assembly |

### 9.2.4 Motor Load Calculation

The motor torque requirement depends on the transmission mechanism.

For a rotating drive, the basic relationship is:

Torque = Force × Radius

\[
T = F \times r
\]

Where:

- \(T\) = required torque in N·m
- \(F\) = driving force in N
- \(r\) = effective pulley or drum radius in m

For a vertically moving assembly, the gravitational force is:

\[
F_g = m \times g
\]

Where:

- \(m\) = total moving mass in kg
- \(g\) = gravitational acceleration, approximately \(9.81\ \text{m/s}^2\)

The drive force must account for the load, friction, and transmission efficiency. The motor must be selected with an appropriate design margin and a mechanism that prevents the assembly from falling if power is lost.

**Illustrative example:**

Assume the moving assembly has a mass of 3 kg.

\[
F_g = 3 \times 9.81 = 29.43\ \text{N}
\]

For an ideal direct lifting mechanism, the upward force must exceed 29.43 N, plus friction and other losses.

This force calculation alone is not enough to select a motor. The transmission type, pulley radius or screw lead, required speed, efficiency, starting load, and safety requirements must also be considered.

### 9.2.5 Motor Power Calculation

Mechanical power for linear movement is:

\[
P = F \times v
\]

Where:

- \(P\) = mechanical power in watts
- \(F\) = required force in newtons
- \(v\) = linear speed in metres per second

For rotational motion:

\[
P = T \times \omega
\]

Where:

- \(T\) = torque in N·m
- \(\omega\) = angular speed in rad/s

The selected motor must provide sufficient power under the expected operating load. Electrical input power will be higher than mechanical output power because of motor and transmission losses.

### 9.2.6 Final Motor Selection

The final motor model, rated voltage, rated current, torque, speed, and power must be entered after the actual design requirements have been calculated and verified.

| Parameter | Selected Value |
|---|---|
| Motor type | To be finalized from the load calculation |
| Rated voltage | To be confirmed from the selected motor datasheet |
| Rated current | To be confirmed from the selected motor datasheet |
| Output torque or thrust | To be calculated from the final mechanism |
| Output speed | To be selected according to the painting speed |
| Duty cycle | To be checked against the intended operating time |
| Drive mechanism | Belt and pulley, lead screw, or suitable linear actuator |

---

## 9.3 ADAPTER SELECTION

### 9.3.1 Purpose of the Adapter

The adapter converts AC mains electricity into a suitable DC output for the motor and control electronics, where a DC-powered system is used.

The adapter must provide the correct output voltage and sufficient current for the connected loads. It must also be compatible with the motor driver and any controller or sensors in the system.

### 9.3.2 Adapter Selection Criteria

| Sl. No. | Parameter | Requirement |
|---:|---|---|
| 1 | Input voltage | Compatible with the local AC mains supply |
| 2 | Output voltage | Matches the motor driver and connected loads |
| 3 | Output current | Sufficient for the combined operating current |
| 4 | Output power | Adequate for the expected electrical load |
| 5 | Protection | Suitable overload, short-circuit, and thermal protection |
| 6 | Output type | DC output with the correct polarity |
| 7 | Connector | Compatible with the circuit or wiring arrangement |
| 8 | Certification | Appropriate safety certification for the intended use |

### 9.3.3 Adapter Current Calculation

For a DC supply, the basic power relationship is:

\[
P = V \times I
\]

Therefore:

\[
I = \frac{P}{V}
\]

Where:

- \(P\) = electrical power in watts
- \(V\) = supply voltage in volts
- \(I\) = current in amperes

**Illustrative example:**

Assume the motor has a nominal voltage of 12 V and a rated electrical input power of 36 W.

\[
I = \frac{36}{12} = 3\ \text{A}
\]

The motor's nominal current in this example is 3 A.

The power supply must also account for startup or stall current, other connected components, and the requirements of the motor driver. The actual current must be obtained from the motor datasheet or measured under the intended operating conditions.

### 9.3.4 Adapter Power Rating

The minimum nominal output power is calculated as:

\[
P_{\text{supply}} = V_{\text{supply}} \times I_{\text{required}}
\]

The selected supply should provide sufficient continuous current and appropriate transient capacity for the system. A supply should not be selected solely from the motor's nominal running current if its startup or stall current is significantly higher.

If the controller and sensors use a different voltage, a separate regulated supply or suitable DC-DC converter may be required.

### 9.3.5 Final Adapter Selection

| Parameter | Selected Value |
|---|---|
| Adapter type | Regulated DC power supply |
| Input voltage | According to local mains requirements |
| Output voltage | To match the selected motor driver |
| Output current | To be calculated from the motor and control loads |
| Output power | To be verified against the total load |
| Protection | Overload and short-circuit protection |
| Polarity | Must match the connected equipment |

The final adapter voltage and current ratings must be confirmed after the motor, motor driver, and control components have been selected.

---

## 9.4 MOTOR DRIVER COMPATIBILITY

A motor driver or suitable switching device may be required between the power supply and the motor.

The driver must be compatible with:

- The motor's rated voltage
- The motor's continuous operating current
- Startup and stall current
- Required direction and speed control
- The controller's output signals, if a controller is used
- The thermal and protection requirements of the system

For a DC motor requiring bidirectional movement, an appropriately rated H-bridge driver or equivalent arrangement may be used. A linear actuator may require a different driver depending on its internal design and control method.

The motor driver must not be operated beyond its voltage or current ratings.

---

## 9.5 PROPOSED ELECTRICAL CONFIGURATION

The proposed power arrangement for a DC motor-driven design is shown below.

```text
          AC MAINS SUPPLY
                  |
                  v
       REGULATED DC ADAPTER
                  |
                  v
          MOTOR DRIVER
                  |
                  v
            DC MOTOR
                  |
                  v
       VERTICAL DRIVE MECHANISM
                  |
                  v
           ROLLER MOVEMENT

     CONTROL SWITCHES / CONTROLLER
                  |
                  v
             MOTOR DRIVER

       LIMIT SWITCHES, IF REQUIRED,
       CONNECTED TO THE CONTROL SYSTEM
```

The diagram illustrates the functional arrangement only. The actual wiring diagram must be prepared according to the selected motor driver, controller, switches, and power supply.

An emergency-stop arrangement and suitable electrical protection must be incorporated where required by the design.

---

## 9.6 FINAL COMPONENT SELECTION SUMMARY

| Component | Selection Requirement | Verification Required |
|---|---|---|
| Motor | Suitable torque, speed, and duty cycle | Load and motion calculations |
| Adapter | Correct voltage and sufficient current | Total load and startup current |
| Motor driver | Compatible voltage and current ratings | Motor datasheet and driver datasheet |
| Control switches | Suitable electrical ratings | Circuit requirements |
| Limit switches | Suitable operating range and contact ratings | Mechanical travel and control logic |
| Wiring | Suitable conductor size and insulation | Current, environment, and safety requirements |

---

## CONCLUSION

Motor and adapter selection are essential for reliable operation of the Wall Painting Machine. The motor must provide sufficient torque or thrust to move the painting assembly at the required speed, while the adapter must supply the correct voltage and adequate current to the electrical system.

The final selection must be based on the actual moving load, drive mechanism, operating speed, motor datasheet, driver ratings, and electrical protection requirements. These checks help ensure reliable movement, efficient energy use, and safe operation of the prototype.