# -Smart-Car-Steering-Servo-based-
Designed and simulated a real-time embedded steering control system using ESP32 and servo motor in Wokwi. The system implements sensor-driven decision logic for autonomous direction control based on ultrasonic distance measurements.
#include <ESP32Servo.h>

// =====================
// HC-SR04
// =====================
#define TRIG_PIN 5
#define ECHO_PIN 18

// =====================
// LEDs
// =====================
#define GREEN_LED 12
#define YELLOW_LED 13
#define RED_LED 14

// =====================
// Servo Pins
// =====================
#define SERVO1_PIN 25
#define SERVO2_PIN 26

Servo servo1;
Servo servo2;

// =====================
// Function to Read Distance
// =====================
float getDistance() {

  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(5);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0)
    return 400;

  float distance = duration * 0.0343 / 2;

  return distance;
}

// =====================
// Setup
// =====================
void setup() {

  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  servo1.attach(SERVO1_PIN);
  servo2.attach(SERVO2_PIN);

  servo1.write(90);
  servo2.write(90);

  Serial.println("Smart Car Steering Started");
}

// =====================
// Loop
// =====================
void loop() {

  float distance = getDistance();

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // -------------------------
  // Safe Zone
  // -------------------------
  if (distance > 30) {

    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, LOW);

    servo1.write(25);
    servo2.write(45);
  }

  // -------------------------
  // Warning Zone
  // -------------------------
  else if (distance > 15 && distance <= 30) {

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, HIGH);
    digitalWrite(RED_LED, LOW);

    servo1.write(60);
    servo2.write(120);
  }

  // -------------------------
  // Danger Zone
  // -------------------------
  else {

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, HIGH);

    servo1.write(30);
    servo2.write(150);
  }

  delay(200);
}
