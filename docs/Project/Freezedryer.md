# DryMate

![](https://drive.google.com/thumbnail?id=1TDKz5O_QlEraXQYMVC1QqUUn5f2-dCCS&sz=w400)

DryMate is a small freeze dryer prototype which helps people to preserve food such as apples, chilies and mushrooms. It freezes the food and then lowers the air pressure around it, so the ice turns directly into vapor without becoming water first. This is called sublimation. My part is to build the device which watches the temperature and pressure and shows us what is happening inside.

## Its Benefit

- It helps to keep food for a longer time, so less of it is wasted after harvest.
- It keeps more of the color, shape and nutrients of the food than drying with heat.
- It makes food lighter, so it is easier to store and carry to far places.

**Note:** DryMate is a learning prototype. Food made with it should not be eaten or sold until the process is properly tested for food safety.

## Why I am making this

**I am making this project because many farmers grow fruits and vegetables which get spoiled before they can eat or sell them. Commercial freeze dryers are very expensive. I am hoping that with this project I can understand how freeze drying works and take a step towards a cheaper machine for people in my community.**

## Duration

**1 Month**: Learn about sublimation, vacuum and food preservation. Choose a rated vacuum chamber and pump.

**2 Month**: Design the control box, sample tray and sensor mounts.

**3-4 Month**: Connect the temperature sensor, pressure gauge and OLED screen to an ESP32. Write the code and design my own PCB in KiCad.

**5 Month**: 3D print and laser cut the parts, mill the PCB and put everything together. Get the vacuum connections checked by my instructor.

**6 Month**: Test with small apple slices, record temperature, pressure and weight before and after, and fix the problems.

----

## System Architecture

DryMate follows the drying process step by step:

[Food is frozen in a freezer]

->

[Frozen food goes into the vacuum chamber with a cold trap]

->

[Vacuum pump lowers the pressure below about 6 mbar, and the ice sublimates]

->

[Cold trap catches the vapor before it reaches the pump]

->

[Sensors send temperature and pressure to the ESP32]

->

[OLED Screen shows the readings]

## Things needed

### 1. 3D Printer

* **To print the control box and sensor brackets (outside the vacuum).**

### 2. Laser Cutter

* **To cut the front panel and engrave the labels.**

### 3. PCB Milling Machine

* **To make my own circuit board.**

### 4. Vinyl Cutter

* **To make the logo and warning stickers.**

## Safety Measures

Because DryMate uses vacuum, very cold parts and electricity, these safety measures are needed:

* **Rated chamber only:** The chamber must be made for vacuum. Never use a glass jar, acrylic box or 3D printed chamber, because it can implode.
* **Supervision:** Run it only with an instructor, and wear safety glasses.
* **Cold protection:** Wear insulated gloves. If dry ice is used in the cold trap, work in a ventilated place and never seal it in a closed container.
* **Electrical safety:** The pump is plugged in separately with proper protection. My PCB works on low voltage and does not switch mains power.
* **Food safety:** Freeze drying does not kill all bacteria.

## Components Used

* **ESP32**: The brain of the device. It reads the sensors and sends the readings to the screen.
* **MAX31855 with K-type Thermocouple**: It measures the temperature near the food.
* **Vacuum Gauge (with electrical output)**: It measures the low pressure. A normal BMP280 sensor cannot measure this range.
* **OLED Display (128x64, I2C)**: It shows the temperature and pressure signal.
* **5V USB Power Supply**: It powers the ESP32.

## My Code

This is my first version of the code. **I have not tested it on the device yet.** It shows the temperature and the raw voltage from the gauge. The voltage must be converted to mbar using the datasheet of the gauge, and it must never be more than 3.3V at the ESP32 pin.

```cpp
#include <Wire.h>
#include <Adafruit_MAX31855.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

const int TC_CLK    = 18;
const int TC_CS     = 5;
const int TC_DO     = 19;
const int GAUGE_PIN = 34;

Adafruit_MAX31855 thermocouple(TC_CLK, TC_CS, TC_DO);
Adafruit_SSD1306 display(128, 64, &Wire, -1);

void setup() {
  Wire.begin(21, 22);
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    while (true) delay(100);
  }
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  thermocouple.begin();
}

void loop() {
  double tempC = thermocouple.readCelsius();
  float volts = analogReadMilliVolts(GAUGE_PIN) / 1000.0;

  display.clearDisplay();
  display.setCursor(0, 0);
  display.println("DryMate");
  display.println();

  if (isnan(tempC)) {
    display.println("Temp: sensor error");
  } else {
    display.printf("Temp: %.1f C\n", tempC);
  }
  display.printf("Gauge: %.2f V\n", volts);
  display.display();

  delay(1000);
}
```