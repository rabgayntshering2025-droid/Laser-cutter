# GripMate 

![](https://drive.google.com/thumbnail?id=1ew2_-TcVWqEp67Vw3MuThc72FwOwF4Hc&sz=w400)

GripMate is a wearable mechanical glove which helps people with disability(Hand) such as paralyzed,weak or stiff hands. It can help them improve thier Grip by allowing them to relax thier finger and contract or to hold tools such as pen, spoon and cups.

## Its Benefit

- It helps the user to eat, drink, write, and carry item on thietr own without caregiver.

- It helps the user to exercise thier finger that prevent joint stifness and also helps in nerve recovery.

- It is more cheap than buying from a store and it also helps user to prevent pressure and shock.

## Why i am making this.

**I am making this project because there are many people in thw world with hand problems which makes thier life difficult to work, eat, or drink.I am also hoping that, with the project that I could help my friend P who stuggles to hold or balance his hand.**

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

[BraidedCables]:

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

### MY draft sketch 

**Gripmate**: 



![](https://drive.google.com/thumbnail?id=14NGHSoSoIlFO4AHhkAwQb50LIx64BFcD&sz=w400)


## 3D design(tinkercad) Prototype V1


## **First Phase**

![](https://drive.google.com/thumbnail?id=1eKC73xiDlKuUWJnOMBGEg7EZvPExcMLb&sz=w400)

---

**This is design where I put my two motor(servo) and ESP32. It covers the cuff from the top and bottom with the help of straps.**



## **Second Phase**

![](https://drive.google.com/thumbnail?id=1jziReA4CDWkSNX6qF_Dvq9LBh5eog48j&sz=w400)

---

**This is finger holder which acts as a bridge between finger rings and the cuff,it is flexible.**


## **Third Phase**

![](https://drive.google.com/thumbnail?id=1ry29h_bkHkhjr3hV0LjajYsXplvzzXUT&sz=w400)

---

**This is finger rings which has 14 rings.It got three rings for each finger except thumb which has 2 finger rings and separated.It can be adjusted according to the user and sitituation.** 

## **Final Phase**


![](https://drive.google.com/thumbnail?id=1I32N-B6o_HaFkDHq1zRZbqG0oyDoTL88&sz=w400)


---


**This is my final design of my prototype v1.**


# Circuit Design 


**This is my simple Circuit**


![](https://drive.google.com/thumbnail?id=1-lVKteAMuvjCRqVm8YtL3o1wurSc6o4A&sz=w400)

## Component Use

* **ESP 32**: Reads the incoming trigger signal from the EMG sensor or push-button, checks software angle limits so fingers never hyperextend, and sends precise PWM timing signals to move the servos smoothly.

* **3.7V LiPo Battery:**: It supplies energy to ESP 32 and motors.

* **On/Off Toggle Switch**:Acts as a  power cutoff so user can turn the glove completely off when putting it on, taking it off, or storing it.

* **Adapter**: Safely recharges the LiPo battery via USB-C.

* **Push Button**: A switch worn on the opposite hand or shirt cuff—pressing it toggles the glove between open and closed grip if EMG placement is difficult.

* **Servo 1**:(Index & Middle Fingers) motor that pulls the primary tendons for precision gripping (holding pens, spoons, and cup rims).

* **Servo 2**:(Ring & Pinky Fingers):  motor that wraps the outer fingers around objects for extra stability and balance.







## My working code.

```

#include <ESP32Servo.h>

Servo servoPrimary;    // Index & Middle fingers
Servo servoSecondary;  // Ring & Pinky fingers

const int BUTTON_PIN = 14;
const int EMG_PIN    = 34;
const int SERVO1_PIN = 18;
const int SERVO2_PIN = 19;

// Safe angle limits (calibrate with Palden before tightening cables)
const int OPEN_ANGLE   = 10;
const int CLOSED_ANGLE = 115;

bool isGripping = false;
bool lastButtonState = HIGH;

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  
  servoPrimary.attach(SERVO1_PIN);
  servoSecondary.attach(SERVO2_PIN);

  // Start safely in open-hand position
  servoPrimary.write(OPEN_ANGLE);
  servoSecondary.write(OPEN_ANGLE);
}

void loop() {
  bool currentButtonState = digitalRead(BUTTON_PIN);

  // Toggle grip when push-button is pressed
  if (lastButtonState == HIGH && currentButtonState == LOW) {
    isGripping = !isGripping;
    int targetAngle = isGripping ? CLOSED_ANGLE : OPEN_ANGLE;
    
    servoPrimary.write(targetAngle);
    servoSecondary.write(targetAngle);
    
    Serial.println(isGripping ? "Grip: CLOSED" : "Grip: OPEN");
    delay(250); // Debounce delay
  }

  lastButtonState = currentButtonState;
}


