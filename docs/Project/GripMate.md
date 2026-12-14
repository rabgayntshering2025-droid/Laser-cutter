# GripMate 

![](https://drive.google.com/thumbnail?id=1ew2_-TcVWqEp67Vw3MuThc72FwOwF4Hc&sz=w400)

GripMate is a wearable mechanical glove which helps people with disability(Hand) such as paralyzed,weak or stiff hands. It can help them improve thier Grip by allowing them to relax thier finger and contract or to hold tools such as pen, spoon and cups.

## Its Benefit

- It helps the user to eat, drink, write, and carry item on thietr own without caregiver.

- It helps the user to exercise thier finger that prevent joint stifness and also helps in nerve recovery.

- It is more cheap than buying from a store and it also helps user to prevent pressure and shock.

## Why i am making this.

**I am making this project because there are many people in thw world with hand problems which makes thier life difficult to work, eat, or drink.I am also hoping that, with the project that I could help my friend Palden who stuggles to hold or balance his hand.**

## Duration 

**1 Month**:  measure the shape of user's forearm, wrist and finger length. Be able to be design it.

**2 Month**: Design in fusion360 or in tinkercad of GripMate according to the users fingers connected by flexible hinges and soft surface to minimize the pressure.

**3-4 Month**: 1–2 connect  servo motors on the forearm cuff controlled by an ESP32/Arduin.Trigger the grip using either a simple push-button on the opposite hand or put a sensor onto forearm.

**5 Month**: Laser-cut or make straps for one-handed fastening and connect PCB for battery management, make a prototype (3.7V or 5V ).   

**6 Month**: Test grip force on lightweight plastic cups first, then heavier tools, adjusting cable tension so the fingers never hyperextend.

---- 

## System Architecture

GripMate translates a simple user input into controlled finger movement via a tendon-driven mechanism:

```text
[Trigger: Surface EMG Sensor OR Opposite-Hand Push-Button]
                           │
                           ▼
             [ESP32 / Arduino Microcontroller]
                           │
                           ▼
         [2x High-Torque Metal-Gear Servos]
                           │
                           ▼
   [Braided Tendon Cables + Finger Rings]

   