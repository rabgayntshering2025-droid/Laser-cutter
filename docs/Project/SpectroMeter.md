# Spectrometer Detector.(Spring sense)

![](https://drive.google.com/thumbnail?id=1qEjn-dBDDUruO6vQsNt6sAxyEpUyHzgQ&sz=w400)

SpringSense is a small handheld spectrometer (Portable) which helps people to check their spring water. It shines light through a water sample and measures which colors of light pass through. When we add a testing reagent, the water changes color, and SpringSense can help us estimate how much of a substance is in it.

## Its Benefit

- It helps people to screen their spring water near their home, without going to a big laboratory.
- It gives readings in numbers, so we do not have to guess the color with our eyes.
- It is cheaper than a professional spectrometer, and it is open source so other people can make it too.

**Note:** SpringSense is only for screening and learning. It cannot prove that water is safe to drink.

## Why I am making this

**I am making this project because many people depend on springs and streams for their water, and it is difficult for them to know if something has changed in it. Laboratory machines are expensive and far from many villages. I am hoping that with this project I can help people in my community to check their water in an easy way.**

## Duration

**1 Month**: Learn how light and spectroscopy work. Make a first prototype with cardboard, a DVD or grating and a webcam.

**2 Month**: Design the body, sample holder and light path in Fusion 360 or Tinkercad.

**3-4 Month**: Connect the AS7341 sensor, white LED, push button and OLED screen to an ESP32-S3. Write the code and design my own PCB in KiCad.

**5 Month**: 3D print and laser cut the case, mill the PCB and put everything together with a battery.

**6 Month**: Calibrate with samples of known concentration, compare the readings with a commercial test kit and fix the errors.

----

## System Architecture

SpringSense changes the color of a water sample into a number that we can read:

[Push Button]

![](https://drive.google.com/thumbnail?id=1apegTth8vtw8BP57cwU-K_ssSI5OePR0&sz=w400)

->

[ESP32-S3 Microcontroller turns on the white LED]

![](https://drive.google.com/thumbnail?id=1EGn5GrpdxuC4TMH0QRRmUewWsc_4mJqR&sz=w400)

->

[Light passes through the water sample]

![](https://drive.google.com/thumbnail?id=1FNs1ZTmyXJlXjGuASS7XZysGYPCkqlfZ&sz=w400)

->

[AS7341 Sensor measures the light in different colors]

![](https://drive.google.com/thumbnail?id=1f_JFgqhudX-3pgbRXyfAGPl4O7TAk2x9&sz=w400)

->

[OLED Screen shows the readings]

## Things needed

### 1. 3D Printer

* **To print the body, sample holder and sensor mount.**

### 2. Laser Cutter

* **To cut the front panel and engrave the name of the project.**

### 3. PCB Milling Machine

* **To make my own circuit board.**

### 4. Vinyl Cutter

* **To make labels and stickers so it looks beautiful and is easy to use.**

## Safety Measures

Because SpringSense uses water, electricity and chemicals, these safety measures are needed:

* **Separate sample area:** The water is kept away from the electronics, so a spill does not cause a short circuit.
* **Protected battery:** I will use a LiPo battery with a protection circuit and a fuse.
* **Chemical safety:** Wear gloves and goggles with reagents, and dispose of them as the label says.
* **No drinking:** Never drink a sample after testing it.
* **Honest results:** The device does not detect bacteria or many other contaminants. Drinking water should be tested in a proper laboratory.

## Sketches

### My  sketch

![](https://drive.google.com/thumbnail?id=1TeDTBS2MznuHfQaGHs9jONITfwoNOkk_&sz=w400)


## 3D Design Prototype V1

## **First Phase**

---

![](https://drive.google.com/thumbnail?id=1Fftxs3bKhNAs-13FkoWSJVqn11h_CRl1&sz=w400)


**This is the main body, where I will put the ESP32-S3, PCB and battery.**

## **Second Phase**

![](https://drive.google.com/thumbnail?id=1LRW4XOVzsJmiYXglUoSjoMEeot1XXi-C&sz=w400)


---

**This is the sample holder. It keeps the cuvette (a small clear container) in the same position every time and blocks outside light.**

## **Third Phase**

![](https://drive.google.com/thumbnail?id=1NTeuJ391Ib_cnTMjKeItfP8cHoOmMmVb&sz=w400)



---

**This is the light path. The white LED is on one side of the sample and the sensor is on the other side.**

## **Final Phase**

![](https://drive.google.com/thumbnail?id=1HwDgVsItM2xX6eoeeFg8egUt4Edehs6Y&sz=w400)

---

**This is the final design of my prototype v1.**

**Modified**


![](https://drive.google.com/thumbnail?id=1-aPaEgBmvgYvU9F-Td-JqtYHiNQORFuE&sz=w400)



![](https://drive.google.com/thumbnail?id=1eOatPPmKZbBuNAw8xVkrsl3XEgECCm1F&sz=w400)


[View my project on Tinkercad](https://www.tinkercad.com/things/dpduYAw7t4P-spectrometer)



# Circuit Design

**This is my simple circuit**

![](https://drive.google.com/thumbnail?id=1Y0REpMtQTccyd7b1dVHySiXNhTAb9p9c&sz=w400)


## Components Used

* **ESP32-S3**: The brain of the device. It controls the LED, reads the sensor and sends the readings to the screen.
* **AS7341 Sensor**: It measures light in 8 visible color bands from about 415 nm to 680 nm, plus clear and near-infrared.
* **White LED**: It gives the light that passes through the sample.
* **OLED Display (128x64, I2C)**: It shows the readings.
* **Push Button**: Press it to take a reading.
* **3.7V LiPo Battery**: It supplies power to the device.
* **Charging Module (USB-C)**: It safely recharges the battery.
* **On/Off Switch**: It turns the device off when we are not using it.

## Demo Video

[Watch the SpringSensor Demo Video on Google Drive](https://drive.google.com/file/d/19HpWmoqAmG-zHlDzjMz51imH4W4GaPkB/view)


## My Code

This is my first version of the code. **I have not tested it on the device yet.** It shows raw readings, which still need correction.


```
#include <Wire.h>
#include <Adafruit_AS7341.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

const int SDA_PIN    = 8;
const int SCL_PIN    = 9;
const int BUTTON_PIN = 4;
const int LED_PIN    = 5;

Adafruit_AS7341 sensor;
Adafruit_SSD1306 display(128, 64, &Wire, -1);

void showMessage(const char *msg) {
  display.clearDisplay();
  display.setCursor(0, 0);
  display.println(msg);
  display.display();
}

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Wire.begin(SDA_PIN, SCL_PIN);

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    while (true) delay(100);
  }
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  if (!sensor.begin()) {
    showMessage("Sensor not found");
    while (true) delay(100);
  }
  sensor.setATIME(100);
  sensor.setASTEP(999);
  sensor.setGain(AS7341_GAIN_16X);

  showMessage("SpringSense\nPress to measure");
}

void loop() {
  if (digitalRead(BUTTON_PIN) != LOW) return;

  showMessage("Measuring...");
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  bool ok = sensor.readAllChannels();
  digitalWrite(LED_PIN, LOW);

  if (!ok) {
    showMessage("Reading failed");
  } else {
    const as7341_color_channel_t channels[] = {
      AS7341_CHANNEL_415nm_F1, AS7341_CHANNEL_445nm_F2,
      AS7341_CHANNEL_480nm_F3, AS7341_CHANNEL_515nm_F4,
      AS7341_CHANNEL_555nm_F5, AS7341_CHANNEL_590nm_F6,
      AS7341_CHANNEL_630nm_F7, AS7341_CHANNEL_680nm_F8
    };
    const int nm[] = {415, 445, 480, 515, 555, 590, 630, 680};

    display.clearDisplay();
    for (int i = 0; i < 8; i++) {
      display.setCursor(0, i * 8);
      display.printf("%d nm: %u", nm[i], sensor.getChannel(channels[i]));
    }
    display.display();
  }

  while (digitalRead(BUTTON_PIN) == LOW) delay(10);
  delay(200);
}
```