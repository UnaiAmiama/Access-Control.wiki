# ACCESS CONTROL  
**Unai Garmendia, Nawal Chacha, Unai Amiama**

This document will provide a detailed explanation of the technical aspects of our final course project. It will focus on an attendance control system in which we will use an RFID reader and cards with a unique UID.

## Table of Contents
1. [Basic Operation](#1-basic-operation)  
   1.1. [Card Reading](#11-card-reading)  
   1.2. [Card Registration and Deletion](#12-card-registration-and-deletion)  
2. [Materials](#2-materials)  
3. [Arduino Uno](#3-arduino-uno)  
4. [LEDs and Buzzer](#4-leds-and-buzzer)  
5. [RFID-RC522](#5-rfid-rc522)  
6. [Display](#6-display)  
7. [RFID NFC Card](#7-rfid-nfc-card)  
8. [Micro Servo Motor](#8-micro-servo-motor)  
9. [ESP32-WROOM-32](#9-esp32-wroom-32)  
   9.2. [Connectivity](#92-connectivity)  
   9.3. [Peripheral Interfaces](#93-peripheral-interfaces)  
10. [Code](#10-code)

## 1. Basic Operation 
### 1.1. Card Reading  
The system initializes the RFID reader and the microcontroller.

#### Card Reading  
When a card is placed near the reader, its unique ID is read.

#### Card Validation  
- If the card's ID is registered in the system's internal list:  
  - The green LED lights up.  
  - The buzzer emits an acceptance sound (short tone).  
- If the ID is not registered:  
  - The red LED lights up.  
  - The buzzer emits a rejection sound (double tone).



### 1.2. Card Registration and Deletion  

**Start:** The system initializes.  
Pass the card through the reader.  

- If the card is not saved in storage, it is saved. The display will light up and show "Card Registered."  
- If the card is already saved in storage, it is deleted. The display will light up and show "Card Deleted."


## 2. Materials  

- 2x Arduino Uno  
- 2x RFID-RC522  
- 2x Red LED  
- 2x Green LED  
- Buzzer  
- Display  
- 1K Read Only Cards


## 3. Arduino Uno  

The Arduino Uno board will serve two functions:

- Powering the components
- Implementing the code

This board is programmed in the Arduino IDE using a language based on C/C++. It will be used to program the activation of the LEDs and the buzzer, the reading of the UID of the cards, and the display where the user information will be shown.

![Image](https://drive.google.com/uc?id=1O-5tRx86XRwFqRsf1gyFzt_0Z5hwFj-o)

We will use the 3.3V pin to power the board where the LEDs and the RFID controller will be connected.

Any pin from D2 to D13 can be used to connect the program.

**The display should be connected to the 3.3V pin, but the Arduino does not have enough power to run both the RFID and the OLED at the same time, so we will connect it to the 5V. (If your controller provides enough power, you can use the 3.3V supply.)**

## 4. LEDs and Buzzer  

### LEDs

The LEDs and the buzzer will be responsible for indicating whether access is correct or incorrect. We will use a green LED and a red one for this purpose, in addition to a buzzer.

As explained in the Basic Operation section, if the card's UID is registered and correct, the green LED will light up for 1,5 seconds and the buzzer will sound once. Otherwise, the red LED will light up for 1,5 seconds and the buzzer will sound twice.

The LED diode has two polarized legs. The negative part, usually represented by a shorter leg or a flat side (or both), is connected to ground or GND. The positive part, represented by a longer leg or the rounded side (or both), is connected to 5V. Programming this LED is quite simple. It only has two states: on or off, which is equivalent to 1 or 0.

![LED Pinout](https://www.electronics2000.co.uk/images/data/LED1.png)

### Arduino Code Example

```cpp
// Define the pins
const int ledPin = 13;     // Pin where the LED is connected
const int buttonPin = 7;   // Pin where the button is connected

// Variables for the button and LED states
int buttonState = 0;       // Current button state
int lastButtonState = 0;   // Last button state
bool ledState = false;     // LED state (true = on, false = off)

void setup() {
  pinMode(ledPin, OUTPUT);      // Set the LED pin as output
  pinMode(buttonPin, INPUT);    // Set the button pin as input
  digitalWrite(ledPin, LOW);    // Initialize the LED as off
}

void loop() {
  buttonState = digitalRead(buttonPin); // Read the button state

  // Detect if there was a state change in the button (rising edge)
  if (buttonState == HIGH && lastButtonState == LOW) {
    ledState = !ledState; // Toggle the LED state
    digitalWrite(ledPin, ledState ? HIGH : LOW); // Update the LED
  }

  // Save the current button state
  lastButtonState = buttonState;

  delay(50); // Small delay to avoid button bouncing
}

```

### Buzzer

The buzzer is a component that emits sounds, commonly used for sound alerts, musical tones, or audible indications. In our case, it will serve as an audible indication.

We will use an active buzzer, as it is simpler to use. Similar to the LED diode, it only has two states: on and off (0 or 1). The code described earlier can be used for the buzzer.

![Buzzer Pinout](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgBfJCZ4y2c9HJT1hxWqVczmlBVlohgF9A3gxAWV0pWWk3v2onGeHC-IK_PchqgF2ldIQ9QsmxU4VANZeKlA5nm0ToS27SCBlz4ftkytbgNUrBN59Vo2CAPbM2IDbSbBPO-V3xZn2THWDze21YeS4WkDBapf0koXt-jkt-snmklGNQe5gAcB5nf7l_CHA/w720-h720-rw/Pinout-of-ky-006-passive-buzzer-module_Electrothinks.webp)

The buzzer has 3 pins. As shown in the image, the GND pin goes to ground, the VCC pin connects to the power supply (from 3V to 12V), and the I/O pin is where we will connect our Arduino.

## 5. RFID-RC522  

The RFID-RC522 is a board used for Radio Frequency Identification (RFID) applications. It will allow us to read and identify the cards. Specifically, the RFID-RC522 operates at a frequency of 13.56MHz. It will be connected to the Arduino via SPI communication.

It is commonly used for access control systems, contactless payments, inventory tracking, and more.

![RC522 RFID Card Reader Pinout](https://microcontrollerslab.com/wp-content/uploads/2020/01/RC522-RFID-CARD-READERS-Pinout.png)

In the SS pin, we will connect the digital input.
The SCK pin will be connected to the Arduino Clock.
In MOSI, we connect the SPI Master Out Slave In from the Arduino.
In MISO, we connect the SPI Master In Slave Out from the Arduino.
The IRQ pin will remain empty.
GND will be connected to ground.
The RST pin, as its name implies, is a reset. It will be connected to any digital input on the Arduino.
Finally, VCC will be connected to the power supply.

**IMPORTANT:** Do not connect 5V, only the 3.3V signal from the Arduino. Otherwise, you could damage the module.

We will need to add the MFRC522 library, available in the Arduino Library Manager.

The board contains the following components:

- **MFRC522**: Main chip, the brain.
- **RFID Antenna**: Integrated into the board. It is a printed coil responsible for generating the electromagnetic field that interacts with the RFID cards.
- **Female Pins**: A strip of 8 pins as described above.
- **Oscillator Crystal (13.56MHz)**: Provides the exact operating frequency for RFID communication. The cards must match this frequency.
- **Capacitors**: Stabilize the power supply, reduce electrical noise, and ensure stable module operation.
- **Resistors**: Limit the operation of various circuits.
- **Diodes**: Protect the circuit from possible overvoltage or incorrect polarity.
- **PCB**: Base for the components.
- **Crystal**: Ensures precise system synchronization.


## 6. Display  

The 2.42" screen will serve the function of displaying information. The screen will be connected to the Arduino. It has a resolution of 128x64 pixels.

This screen has a total of 7 pins:
- **VCC** → Input signal: 3.3V
- **GND** → Ground (GND)
- **RES** → Reset
- **DC** → Data/command selection
- **CS** → Chip selection
- **CLK** → Clock input
- **DIN** → Data input

We will need to install the SSD1306 library, which can be found in the Arduino Library Manager.

Example code:

```cpp
#include <SPI.h>
#include <MFRC522.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define RST_PIN 9
#define SS_PIN_MFRC522 10
#define CS_PIN_OLED 8
#define DC_PIN_OLED 7
#define RST_OLED 6

// Initialize modules
MFRC522 rfid(SS_PIN_MFRC522, RST_PIN);
Adafruit_SSD1306 display(128, 64, &SPI, DC_PIN_OLED, RST_OLED, CS_PIN_OLED);

void setup() {
  Serial.begin(9600);

  // Initialize MFRC522
  SPI.begin();
  rfid.PCD_Init();
  Serial.println("MFRC522 ready...");

  // Initialize OLED
  if (!display.begin(SSD1306_SPI_MODE, CS_PIN_OLED)) {
    Serial.println("Error initializing OLED!");
    for (;;);
  }
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.println("OLED ready...");
  display.display();
  delay(2000);
}

void loop() {
  // Detect RFID card
  if (rfid.PICC_IsNewCardPresent() && rfid.PICC_ReadCardSerial()) {
    display.clearDisplay();
    display.setCursor(0, 0);
    display.println("Card detected:");
    for (byte i = 0; i < rfid.uid.size; i++) {
      display.print(rfid.uid.uidByte[i], HEX);
      display.print(" ");
    }
    display.display();
    rfid.PICC_HaltA();
    delay(2000);
  }
}
```

## 7. RFID NFC Card  

### Cards

The cards we will use are the RFID NFC model at 13.56MHz. This frequency matches the one used by the RFID-RC522 board described in section 5.

These devices enable short-range wireless communication to exchange data (around 10cm).

As mentioned earlier, they operate at a frequency of 13.56MHz. This is one of the standard high-frequency bands according to ISO/IEC 14443 and ISO/IEC 15693 standards.

They are commonly used for door opening, contactless payments, information storage, or tracking systems.

They are usually compatible with readers and devices that also operate at 13.56MHz, such as our board or most smartphones with NFC.

![Descripción de la imagen](https://m.media-amazon.com/images/I/51WvNB2yS-L._AC_UF894,1000_QL80_.jpg)

### UID

The UID (Unique Identifier) is a unique number or string permanently stored on the card. The size can vary depending on the type of card: 4 bytes, 7 bytes, 10 bytes, etc. This cannot be modified as the manufacturer makes them "Read Only," meaning their use is exclusively for reading the UID.

Its operation is divided into 3 parts:
1. You bring the card near the electromagnetic field of the reader, and the card is activated by induction.
2. The reader requests the UID of the card, which is sent wirelessly.
3. Finally, the receiver's system verifies the UID with its database to authorize or deny the action programmed.

They are not the most secure, as they are often not protected and can be easily read by any standard NFC device.

**We will use the Arduino's EEPROM memory to store the cards. This way, when the Arduino is restarted, the cards will still be saved, and we won’t have to register them again.**

## 8. Micro Servo Motor  

To simulate the opening and closing of a door, we will use a micro servomotor. This is controlled through pulse width modulation signals and has a typical range of 0° to 180°.

![Servo Motor Pinout](https://components101.com/sites/default/files/component_pin/Servo-Motor-Wires.png)

The PWM signal connects to a digital pin on the Arduino (e.g., pin 9 or 10).  
VCC → Connect to 5V.  
GND → Connect to ground.

We will install the **Servo.h** library in our Arduino program.

```cpp
#include <Servo.h>

Servo myServo; // Create a servo object

void setup() {
  myServo.attach(9); // Connect the servo to pin 9
}

void loop() {
  int potValue = analogRead(A0);      // Read the potentiometer value (0-1023)
  int angle = map(potValue, 0, 1023, 0, 180); // Scale 0-1023 to 0-180 degrees
  myServo.write(angle);              // Set the servo to that angle
  delay(10);                         // Short delay for stability
}
```

## 9. ESP32-WROOM-32  

El **ESP32-WROOM-32** es un módulo basado en el microcontrolador ESP32 de Espressif Systems. Es altamente utilizado para proyectos IoT. Es un chip versátil con capacidades integradas de Wi-Fi y Bluetooth, lo que lo hace ideal para una variedad de aplicaciones conectadas.

- **Voltaje**: 3.3V
- **GPIOs**: 34 pines de I/O digital, 15 canales PWM, ADC de 12 bits
- **Memoria**: 4MB de memoria flash
- **Comunicación**: Wi-Fi, Bluetooth, SPI, I2C, UART, y más.

### 9.2. Connectivity  

- **Procesador**: CPU dual-core Xtensa LX6 de 32 bits.
- **Velocidad de reloj**: Hasta 240 MHz.
- **RAM**: 520 KB SRAM.
- **Memoria flash**: Típicamente 4 MB (aunque hay versiones con 8 MB o más).

### 9.3. Peripheral Interfaces  

![ESP32 Pinout](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/08/ESP32-DOIT-DEVKIT-V1-Board-Pinout-36-GPIOs-updated.jpg?resize=750%2C538&quality=100&strip=all&ssl=1)

- **GPIOs**: Up to 34 programmable pins.
- **ADC/DAC**: 18 ADC channels (12 bits). 2 DAC outputs (8 bits).
- **I2C, SPI, I2S, UART**: Supports multiple buses and communication protocols.
- **PWM**: PWM signal generation to control motors, LEDs, etc.
- **Capacitive Touch**: Up to 10 touch pins.
- **SDIO/SD Card**: For working with external storage.

We will mainly use the **power supply** and the **RX** and **TX** inputs.

## 10. Code  

The code is the most "complicated" and extensive part of the project. After several weeks of trial and error, we have divided the code into two blocks: one for reading the RFID cards and another for registering and deregistering the cards' UIDs, both connected with the previously mentioned ESP32s.

### ADDING AND REMOVING CARDS (Arduino transmitter)

```cpp
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <MFRC522.h>
#include <EEPROM.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define OLED_DC 4
#define OLED_CS 5

#define RST_PIN 9
#define SS_PIN 10

#define LED_REGISTRO 7      // LED for card registration indication
#define LED_ELIMINACION 6   // LED for card removal indication

MFRC522 mfrc522(SS_PIN, RST_PIN);
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &SPI, OLED_DC, OLED_RESET, OLED_CS);

#define MAX_REGISTROS 10
#define EEPROM_START_ADDRESS 0 // Starting address in EEPROM

String registros[MAX_REGISTROS];
int numRegistros = 0;

void setup() {
  Serial.begin(115200);
  SPI.begin();
  mfrc522.PCD_Init();

  pinMode(LED_REGISTRO, OUTPUT);
  pinMode(LED_ELIMINACION, OUTPUT);
  digitalWrite(LED_REGISTRO, LOW);
  digitalWrite(LED_ELIMINACION, LOW);

  if (!display.begin(SSD1306_SWITCHCAPVCC)) {
    Serial.println("Error initializing OLED");
    while (true);
  }

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  displayTextCentered("Waiting for Card", 16);
  display.display();

  // Load data from EEPROM
  loadFromEEPROM();

  // Show registered cards in the Serial Monitor
  Serial.println("Registered Cards:");
  if (numRegistros == 0) {
    Serial.println("No cards registered.");
  } else {
    for (int i = 0; i < numRegistros; i++) {
      Serial.println(registros[i]);
    }
  }
}

void loop() {
  if (mfrc522.PICC_IsNewCardPresent() && mfrc522.PICC_ReadCardSerial()) {
    String uidLeida = "";

    for (byte i = 0; i < mfrc522.uid.size; i++) {
      uidLeida += String(mfrc522.uid.uidByte[i], HEX);
    }
    uidLeida.toUpperCase();

    bool tarjetaRegistrada = false;
    for (int i = 0; i < numRegistros; i++) {
      if (registros[i] == uidLeida) {
        tarjetaRegistrada = true;
        break;
      }
    }

    if (!tarjetaRegistrada && numRegistros < MAX_REGISTROS) {
      registros[numRegistros] = uidLeida;
      numRegistros++;
      saveToEEPROM(); // Save to EEPROM
      digitalWrite(LED_REGISTRO, HIGH);
      mostrarMensajeOLED("Card Registered");
      delay(1000);
      mostrarMensajeOLED(":)");
      delay(600);
      digitalWrite(LED_REGISTRO, LOW);

      Serial.println(uidLeida);
    } else if (tarjetaRegistrada) {
      for (int i = 0; i < numRegistros; i++) {
        if (registros[i] == uidLeida) {
          for (int j = i; j < numRegistros - 1; j++) {
            registros[j] = registros[j + 1];
          }
          numRegistros--;
          saveToEEPROM(); // Save to EEPROM
          break;
        }
      }
      digitalWrite(LED_ELIMINACION, HIGH);
      mostrarMensajeOLED("Card Removed");
      delay(1000);
      mostrarMensajeOLED(":(");
      delay(600);
      digitalWrite(LED_ELIMINACION, LOW);

      Serial.println(uidLeida);
    }

    display.clearDisplay();
    displayTextCentered("Waiting for Card", 16);
    display.display();

    delay(1000);
  }
}

void mostrarMensajeOLED(const char* mensaje) {
  display.clearDisplay();
  displayTextCentered(mensaje, 30);
  display.display();
}

void displayTextCentered(const char* text, int16_t y) {
  int16_t x1, y1;
  uint16_t w, h;
  display.getTextBounds(text, 0, 0, &x1, &y1, &w, &h);
  int16_t x = (SCREEN_WIDTH - w) / 2;
  display.setCursor(x, y);
  display.println(text);
}

void saveToEEPROM() {
  EEPROM.write(EEPROM_START_ADDRESS, numRegistros); // Save the number of records

  for (int i = 0; i < numRegistros; i++) {
    int address = EEPROM_START_ADDRESS + 1 + i * 17; // Calculate the address for each UID (16 bytes + 1 byte for the string length)
    EEPROM.write(address, registros[i].length()); // Save the length of the string
    for (int j = 0; j < registros[i].length(); j++) {
      EEPROM.write(address + 1 + j, registros[i][j]); // Save each character of the string
    }
  }
}

void loadFromEEPROM() {
  numRegistros = EEPROM.read(EEPROM_START_ADDRESS); // Read the number of records

  if (numRegistros > MAX_REGISTROS) {
    numRegistros = 0; // Prevent reading invalid data if the value is incorrect
  }

  for (int i = 0; i < numRegistros; i++) {
    int address = EEPROM_START_ADDRESS + 1 + i * 17;
    int len = EEPROM.read(address); // Read the length of the string
    if (len > 16) len = 16; // Limit the length to avoid problems.

    registros[i] = "";
    for (int j = 0; j < len; j++) {
      registros[i] += (char)EEPROM.read(address + 1 + j); // Read each character
    }
  }
}
```
### CARD READER (Arduino Receiver)

```cpp
#include <SPI.h>
#include <MFRC522.h>
#include <EEPROM.h>
#include <Servo.h>

#define BUZZER        8
#define LV            2
#define LR            4
#define RST_PIN       9
#define SS_PIN        10
#define SERVO_PIN     6
#define EEPROM_SIZE   100
#define MAX_UIDS      10
#define UID_MAX_LEN   12

MFRC522 mfrc522(SS_PIN, RST_PIN);
Servo myServo;

String allowedUIDs[MAX_UIDS];
int uidCount = 0;

void setup() {
  pinMode(LV, OUTPUT);
  pinMode(LR, OUTPUT);
  digitalWrite(LV, LOW);
  digitalWrite(LR, LOW);
  Serial.begin(115200);
  SPI.begin();
  mfrc522.PCD_Init();
  myServo.attach(SERVO_PIN);
  myServo.write(0);

  loadUIDsFromEEPROM();

  Serial.println("\n======= LISTA DE UIDs PERMITIDAS =======");
  if (uidCount == 0) {
    Serial.println("No hay UID's almacenadas.");
  } else {
    for (int i = 0; i < uidCount; i++) {
      Serial.print(i + 1);
      Serial.print(". ");
      Serial.println(allowedUIDs[i]);
    }
  }
  Serial.println("========================================\n");
}

void loop() {
  if (Serial.available()) {
    String receivedUID = Serial.readStringUntil('\n');
    receivedUID.trim();
    receivedUID.toLowerCase();
    if (receivedUID.length() > 0) {
      Serial.print("Recibido del ESP32: ");
      Serial.println(receivedUID);
      toggleUID(receivedUID);
    }
  }

  if (!mfrc522.PICC_IsNewCardPresent() || !mfrc522.PICC_ReadCardSerial()) {
    return;
  }

  String currentUID = uidToString(mfrc522.uid.uidByte, mfrc522.uid.size);
  currentUID.toLowerCase();
  Serial.print("UID de la tarjeta: ");
  Serial.println(currentUID);

  if (isUIDAllowed(currentUID)) {
    Serial.println("Acceso permitido.");
    accesopermitido();
  } else {
    Serial.println("Acceso denegado.");
    accesodenegado();
  }

  delay(500);
  digitalWrite(LV, LOW);
  digitalWrite(LR, LOW);
}

String uidToString(byte *buffer, byte bufferSize) {
  String uidString = "";
  for (byte i = 0; i < bufferSize; i++) {
    uidString += String(buffer[i], HEX);
  }
  uidString.toLowerCase();
  return uidString;
}

void toggleUID(String uid) {
  uid.toLowerCase();
  for (int i = 0; i < uidCount; i++) {
    if (allowedUIDs[i] == uid) {
      removeUID(i);
      return;
    }
  }
  addUID(uid);
}

void addUID(String uid) {
  uid.toLowerCase();
  if (uidCount < MAX_UIDS) {
    allowedUIDs[uidCount] = uid;
    uidCount++;
    saveUIDsToEEPROM();
    Serial.println("UID guardado en EEPROM");
  } else {
    Serial.println("Lista de UIDs llena.");
  }
}

void removeUID(int index) {
  for (int i = index; i < uidCount - 1; i++) {
    allowedUIDs[i] = allowedUIDs[i + 1];
  }
  uidCount--;
  saveUIDsToEEPROM();
  Serial.println("UID eliminado de EEPROM");
}

bool isUIDAllowed(String uid) {
  uid.toLowerCase();
  for (int i = 0; i < uidCount; i++) {
    if (allowedUIDs[i] == uid) {
      return true;
    }
  }
  return false;
}

void saveUIDsToEEPROM() {
  EEPROM.put(0, uidCount);
  int addr = sizeof(uidCount);

  for (int i = 0; i < uidCount; i++) {
    int len = allowedUIDs[i].length();
    EEPROM.write(addr++, len);
    for (int j = 0; j < len; j++) {
      EEPROM.write(addr++, allowedUIDs[i][j]);
    }
  }
}

void loadUIDsFromEEPROM() {
  EEPROM.get(0, uidCount);
  if (uidCount < 0 || uidCount > MAX_UIDS) {
    uidCount = 0;
    return;
  }

  int addr = sizeof(uidCount);
  for (int i = 0; i < uidCount; i++) {
    int len = EEPROM.read(addr++);
    char uidBuffer[UID_MAX_LEN] = "";
    for (int j = 0; j < len; j++) {
      uidBuffer[j] = EEPROM.read(addr++);
    }
    uidBuffer[len] = '\0';
    allowedUIDs[i] = String(uidBuffer);
    allowedUIDs[i].toLowerCase();
  }
}

void accesodenegado() {
  tone(BUZZER, 500, 500);
  digitalWrite(LR, HIGH);
  digitalWrite(LV, LOW);
  delay(1500);
  digitalWrite(LR, LOW);
}

void accesopermitido() {
  tone(BUZZER, 1000, 500);
  digitalWrite(LV, HIGH);
  digitalWrite(LR, LOW);
  myServo.write(90);
  delay(1500);
  myServo.write(0);
  digitalWrite(LV, LOW);
}
```

And finally, we have two other codes that are for the transmission of information between the ESP32 devices:

### ESP32 TRANSMITTER:
```cpp
#include <esp_now.h>
#include <WiFi.h>

// Dirección MAC del receptor (reemplazar con la dirección del ESP32 receptor)
uint8_t receptorDireccion[] = {0x08, 0xD1, 0xF9, 0xAA, 0x28, 0x00};

// Estructura para enviar datos
typedef struct struct_message {
  char uid[20];
} struct_message;

struct_message datos;

void enviarCallback(const uint8_t *macAddr, esp_now_send_status_t status) {
  // Solo mostramos el estado del envío
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Éxito" : "Fallo");
}

void setup() {
  Serial.begin(115200); // Comunicación serial con el Arduino
  WiFi.mode(WIFI_STA);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error inicializando ESP-NOW");
    return;
  }

  esp_now_register_send_cb(enviarCallback);

  esp_now_peer_info_t peerInfo;
  memcpy(peerInfo.peer_addr, receptorDireccion, 6);
  peerInfo.channel = 0;
  peerInfo.encrypt = false;
  if (esp_now_add_peer(&peerInfo) != ESP_OK) {
    Serial.println("Error al agregar receptor");
    return;
  }
}

void loop() {
  if (Serial.available() > 0) {
    String uidLeida = Serial.readStringUntil('\n');
    uidLeida.trim();
    uidLeida.toCharArray(datos.uid, 20);

    esp_err_t resultado = esp_now_send(receptorDireccion, (uint8_t *)&datos, sizeof(datos));
    // Solo mostramos si el envío fue exitoso o no
    if (resultado == ESP_OK) {
      Serial.println("UID enviado correctamente");
    } else {
      Serial.println("Error al enviar el UID");
    }
  }
}
```

### ESP32 RECEIVER
```cpp
#include <esp_now.h>
#include <WiFi.h>

// Estructura para recibir datos
typedef struct struct_message {
  char uid[20]; // UID de la tarjeta
} struct_message;

struct_message datosRecibidos;

// Callback para recibir datos
void recibirCallback(const esp_now_recv_info *info, const uint8_t *data, int len) {
  // Copiar los datos recibidos a la estructura
  memcpy(&datosRecibidos, data, sizeof(datosRecibidos));
 
  // Imprimir solo el UID recibido
  Serial.println(datosRecibidos.uid);

  // Reenviar el UID al Arduino por Serial1
  Serial1.println(datosRecibidos.uid);
}

void setup() {
  Serial.begin(115200); // Para depuración
  Serial1.begin(115200);  // Comunicación con el Arduino

  // Configurar WiFi en modo estación
  WiFi.mode(WIFI_STA);

  // Inicializar ESP-NOW
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error inicializando ESP-NOW");
    return;
  }

  // Registrar el nuevo callback
  esp_now_register_recv_cb(recibirCallback);
}

void loop() {
  // El receptor solo escucha, no es necesario implementar lógica en el loop
}
```