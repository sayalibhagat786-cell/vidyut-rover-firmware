# vidyut-rover-firmware
Arduino firmware, sensor calibration matrices, and telemetry system code for Vidyut Rover (Smart Mining Safety Vanguard). Includes real-time gas monitoring (MQ-2, MQ-4, MQ-7), environmental climate compensation routines, and ESP8266 Wi-Fi telemetry integration.
```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <DHT.h>
#include <SoftwareSerial.h>

// ================= PIN DEFINITIONS =================

#define DHTPIN 7
#define DHTTYPE DHT11

#define MQ2 A0          // Smoke
#define MQ4 A1          // Methane Gas
#define MQ7 A2          // Carbon Monoxide

#define TRIG 9
#define ECHO 10

#define ALERT_LED 5     // Red LED
#define BUZZER 6
#define POWER_LED 4     // Green LED

// Bluetooth: Arduino D2 = RX <- HC-05 TX, Arduino D3 = TX -> HC-05 RX
SoftwareSerial BT(2, 3);

// LCD Initialization
LiquidCrystal_I2C lcd(0x27, 16, 2);
DHT dht(DHTPIN, DHTTYPE);

// ================= THRESHOLDS =================

int smokeLimit = 600;
int methaneLimit = 500;
int coLimit = 690;

float tempLimit = 40.0;
float humLimit = 80.0;

// ================= GLOBAL VARIABLES =================

bool alertTriggered = false;
bool lastAlertState = false;
unsigned long alertStartTime = 0;

// Added missing variable declarations for Ultrasonic Sensor
long duration = 0;
int distance = 0;

// ================= SETUP =================

void setup()
{
  Serial.begin(9600);
  BT.begin(9600);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  pinMode(ALERT_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(POWER_LED, OUTPUT);

  // Initial states
  digitalWrite(POWER_LED, HIGH);
  digitalWrite(ALERT_LED, LOW);
  digitalWrite(BUZZER, LOW);

  dht.begin();

  lcd.init();
  lcd.backlight();

  // Welcome Screen
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Welcome to");
  lcd.setCursor(0, 1);
  lcd.print("Vidyut Rover");
  delay(2500);
  lcd.clear();
}

// ================= MAIN LOOP =================

void loop()
{
  // Bluetooth Command Check
  if (BT.available())
  {
    String data = BT.readString();
    data.trim();
    data.toUpperCase();

    if (data.indexOf("START") != -1)
    {
      BT.println();
      BT.println("================================");
      BT.println("   Welcome to Vidyut Rover");
      BT.println("   Connection Successful");
      BT.println("================================");
      BT.println();
    }
  }

  // Sensor Readings
  int mq2 = analogRead(MQ2);
  int mq4 = analogRead(MQ4);
  int mq7 = analogRead(MQ7);

  float temp = dht.readTemperature();
  float hum = dht.readHumidity();

  // Ultrasonic Distance Calculation
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duration = pulseIn(ECHO, HIGH, 30000);

  if (duration == 0)
  {
    distance = 0;
  }
  else
  {
    distance = duration * 0.034 / 2;
  }

  // Alert Threshold Evaluation
  bool smokeAlert = mq2 > smokeLimit;
  bool methaneAlert = mq4 > methaneLimit;
  bool coAlert = mq7 > coLimit;

  bool tempAlert = false;
  bool humAlert = false;

  if (!isnan(temp))
  {
    tempAlert = temp > tempLimit;
  }

  if (!isnan(hum))
  {
    humAlert = hum > humLimit;
  }

  bool alert = smokeAlert || methaneAlert || coAlert || tempAlert || humAlert;

  // Build Alert Telemetry Message
  String alertMsg = "";

  if (smokeAlert)
  {
    alertMsg += "Smoke Level: ";
    alertMsg += mq2;
    alertMsg += "\n";
  }

  if (methaneAlert)
  {
    alertMsg += "Methane Gas: ";
    alertMsg += mq4;
    alertMsg += "\n";
  }

  if (coAlert)
  {
    alertMsg += "Carbon Monoxide: ";
    alertMsg += mq7;
    alertMsg += "\n";
  }

  if (tempAlert)
  {
    alertMsg += "Temperature: ";
    alertMsg += temp;
    alertMsg += " C\n";
  }

  if (humAlert)
  {
    alertMsg += "Humidity: ";
    alertMsg += hum;
    alertMsg += " %\n";
  }

  // Hardware Alert Actuation (5-second latch)
  if (alert && !lastAlertState)
  {
    alertTriggered = true;
    alertStartTime = millis();

    digitalWrite(ALERT_LED, HIGH);
    digitalWrite(BUZZER, HIGH);
  }

  if (alertTriggered && (millis() - alertStartTime >= 5000))
  {
    digitalWrite(ALERT_LED, LOW);
    digitalWrite(BUZZER, LOW);
    alertTriggered = false;
  }

  lastAlertState = alert;

  // LCD Sequential Output Screen 1
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("T:");
  if (isnan(temp)) lcd.print("--");
  else lcd.print(temp, 1);
  lcd.print("C ");

  lcd.print("H:");
  if (isnan(hum)) lcd.print("--");
  else lcd.print(hum, 1);
  lcd.print("%");

  lcd.setCursor(0, 1);
  if (alert) lcd.print("ALERT DETECTED");
  else lcd.print("System OK");
  delay(1200);

  // LCD Sequential Output Screen 2
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Meth:");
  lcd.print(mq4);
  lcd.setCursor(0, 1);
  lcd.print("CO:");
  lcd.print(mq7);
  delay(1200);

  // LCD Sequential Output Screen 3
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Smoke:");
  lcd.print(mq2);
  lcd.setCursor(0, 1);
  lcd.print("Dist:");
  lcd.print(distance);
  lcd.print("cm");
  delay(1200);

  // Serial Monitor Stream
  Serial.println("\n================================");
  Serial.println("     VIDYUT ROVER DATA");
  Serial.println("================================");

  if (!isnan(temp))
  {
    Serial.print("Temperature: ");
    Serial.print(temp, 1);
    Serial.println(" C");
  }
  else
  {
    Serial.println("Temperature: Sensor Error");
  }

  if (!isnan(hum))
  {
    Serial.print("Humidity: ");
    Serial.print(hum, 1);
    Serial.println(" %");
  }
  else
  {
    Serial.println("Humidity: Sensor Error");
  }

  Serial.print("Methane Gas: ");
  Serial.println(mq4);
  Serial.print("Carbon Monoxide: ");
  Serial.println(mq7);
  Serial.print("Smoke Level: ");
  Serial.println(mq2);
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  if (alert)
  {
    Serial.println("\n!!! WARNING !!!");
    Serial.println("Hazardous Parameter Detected:");
    Serial.print(alertMsg);
  }
  else
  {
    Serial.println("\nStatus: NORMAL");
  }
  Serial.println("================================");

  // Bluetooth Telemetry Stream
  BT.println("\n================================");
  BT.println("       VIDYUT ROVER");
  BT.println("   REAL-TIME MONITORING");
  BT.println("================================");

  if (!isnan(temp))
  {
    BT.print("Temperature: ");
    BT.print(temp, 1);
    BT.println(" C");
  }
  else
  {
    BT.println("Temperature: Sensor Error");
  }

  if (!isnan(hum))
  {
    BT.print("Humidity: ");
    BT.print(hum, 1);
    BT.println(" %");
  }
  else
  {
    BT.println("Humidity: Sensor Error");
  }

  BT.print("Methane Gas: ");
  BT.println(mq4);
  BT.print("Carbon Monoxide: ");
  BT.println(mq7);
  BT.print("Smoke Level: ");
  BT.println(mq2);
  BT.print("Distance: ");
  BT.print(distance);
  BT.println(" cm");

  if (alert)
  {
    BT.println("\n!!! WARNING !!!");
    BT.println("HIGH VALUE DETECTED:");
    BT.print(alertMsg);
  }
  else
  {
    BT.println("\nStatus: NORMAL");
  }
  BT.println("================================");

  delay(500);
}
```
