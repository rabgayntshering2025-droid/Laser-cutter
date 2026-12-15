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




[Trigger: Surface EMG Sensor OR Opposite-Hand Push-Button]

->

[ESP32 / Arduino Microcontroller]:

 ![](https://drive.google.com/thumbnail?id=1EGn5GrpdxuC4TMH0QRRmUewWsc_4mJqR&sz=600)

->

[2x High-Torque Metal-Gear Servos]:

 ![](https://drive.google.com/thumbnail?id=1q7V539SIybbyr-Uf8dku5qfUjdgWfHRW&sz=400)

->

[BraidedCables + Finger Rings]:

 ![](https://drive.google.com/thumbnail?id=1wCgWhTErQk7ihSqRk_wFM__A20I8T-An&sz=600)

 




## Things needed.

### 1. 3D Printer

* **To print the design of GripMate with the measurements of user forearm,cuff and wrist.**

### 2. Laser Cutter 

* **To create a straps and hang a keychain or a name tag to know the owner**

### 3. Vinyl cutter

* **To make it more beautifull or to mak eit more aesthetic.**


## Safety Measures


Because GripMate applies mechanical force to human joints, the following hardware and software safeguards are built into every version:

* Physical blocks printed onto the finger hinges prevent backward (hyperextension) movement even if a cable tangles or a servo malfunctions.

*  All Velcro straps use wide pull-tabs so the entire cuff can be removed in under 3 seconds using the opposite hand.

**Straps**:

![](https://drive.google.com/thumbnail?id=1wglVsHbqcjqgAptt1uWywTRTsZjrKyUB&sz=800)


* **Current Fuse:** A fuse protects the battery rail in case a motor stalls against a heavy object.

**Fuse**: 

 ![](https://drive.google.com/thumbnail?id=1xuadGftgPMygf2Vbx5MVkdIEHTvEZ3sk&sz=600)

* **Skin Care :** Neoprene padding is removable and washable; inspect skin after the first 15-minute session for any redness or pressure marks.

**Neoprene padding** :

 ![](https://drive.google.com/thumbnail?id=1QeIKhTLQcG9UgB6YCOipfjYHRMmsSo6o&sz=w300)


## Sketches

## MY draft sketch 

**Gripmate(only)**: 





**GripMate with Hand**:



