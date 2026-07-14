# Touch-sensitive-security-alarm
Touch Sensitive Security Alarm circuit using BC547 NPN transistors and active buzzer on 400-point breadboard

# 🔔 Touch Sensitive Security Alarm

A simple and effective Touch Sensitive Security Alarm circuit 
built on a 400-point breadboard using BC547 NPN transistors 
and an active buzzer, powered by a 9V battery.



## 📌 About the Project

This project demonstrates the use of BC547 NPN transistors 
as a touch sensor and signal amplifier. When a person touches 
both open-ended jumper wires simultaneously, the body's 
electrical charge triggers the transistor circuit and activates 
the buzzer as an alarm.



## 🛠️ Components Used

| Component | Value | Quantity |
|---|---|---|
| BC547 NPN Transistor | TO-92 | 2 |
| Resistor | 10KΩ | 1 |
| Resistor | 220Ω | 1 |
| Active Buzzer | 5V | 1 |
| Breadboard | 400 points | 1 |
| HW Battery | 9V | 1 |
| Jumper Wires | Male-Male | 1 pack |



## ⚙️ Working Principle

1. Two jumper wires act as touch points (open ends)
2. When finger touches both open wire ends simultaneously
3. Body's electrical charge flows through 10KΩ resistor
4. Signal reaches Base of BC547 T1 → T1 switches ON
5. T1 Collector triggers Base of BC547 T2 → T2 switches ON
6. T2 Collector drives buzzer through 220Ω resistor
7. Buzzer produces alarm sound 🔔
8. Alarm stops when finger is removed



## 📊 Circuit Block Diagram

[Touch Point 1 - Orange Wire]  [Touch Point 2 - Red Wire]
↓                          ↓
[10KΩ Resistor]                  |
↓                          |
[BC547 T1 - Base] ←————————————————
↓
[BC547 T1 - Collector]
↓
[BC547 T2 - Base]
↓
[BC547 T2 - Collector]
↓
[220Ω Resistor]
↓
[Active Buzzer]
(Alarm Output)
↑
[9V HW Battery]
(Power Supply)



## 📋 Pin Connection Table

| S.No | From | To | Wire |
|---|---|---|---|
| 1 | 9V Battery + | Breadboard + rail | Red |
| 2 | 9V Battery − | Breadboard − rail | Black |
| 3 | Touch point 1 (open end) | 10KΩ Resistor | Orange |
| 4 | 10KΩ Resistor | BC547 T1 Base | Orange |
| 5 | Touch point 2 (open end) | BC547 T1 Collector | Red |
| 6 | BC547 T1 Collector | BC547 T2 Base | Red |
| 7 | BC547 T1 Emitter | GND rail | Black |
| 8 | BC547 T2 Collector | 220Ω Resistor | Jumper |
| 9 | 220Ω Resistor | Buzzer + | Jumper |
| 10 | BC547 T2 Emitter | GND rail | Black |
| 11 | Buzzer − | GND rail | Black |



## 🔋 Power Supply

- Battery: 9V HW Battery
- Connection: Directly via battery wires to breadboard power rails
- No switch required — disconnect red wire to turn OFF


## ✅ How to Test

1. Connect 9V battery wires to breadboard power rails
2. Take orange and red open-ended touch wires
3. Touch both wire ends simultaneously with one finger
4. Buzzer triggers alarm sound immediately 🔔
5. Remove finger → buzzer stops


## 📝 Observations

| Test | Condition | Buzzer Output | Result |
|---|---|---|---|
| 1 | No touch | Silent | ✅ Pass |
| 2 | Touch both wires | Buzzer ON | ✅ Pass |
| 3 | Remove finger | Buzzer OFF | ✅ Pass |
| 4 | Battery disconnected | No output | ✅ Pass |


## 💡 Applications

- Home security alert system
- Restricted area intrusion detection
- Touch activated alarm for doors/windows
- Educational demonstration of transistor switching


## 🔮 Future Scope

- Add latching circuit to keep alarm ON until reset button pressed
- Add LED indicator along with buzzer
- Upgrade to Arduino based touch alarm with SMS notification
- Use capacitive touch sensor for better sensitivity



## 👩‍💻 Author

**Mayuka**
B.E. Electronics and Communication Engineering
VSB Engineering College, Karur
Anna University | Batch 2025–2029

---

## 🏷️ Tags

`Electronics` `BC547` `Touch Alarm` `Breadboard` 
`ECE Project` `Hardware` `Transistor` `Security Alarm`
