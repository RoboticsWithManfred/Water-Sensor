# Water-Sensor
How to use a water sensor

// ============================================
//   ESP32 Water Sensor + LED Monitor
// ============================================

#define WATER_SENSOR_PIN 34   // Analog pin for water sensor (VP)
#define LED_PIN          14    // Built-in LED or external LED pin

const int WATER_THRESHOLD = 500; // Adjust based on your sensor (0–4095)

bool lastWaterState = false;

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  Serial.println("==============================");
  Serial.println("  ESP32 Water Sensor Monitor  ");
  Serial.println("==============================");
  Serial.println("System ready. Monitoring...\n");
}

void loop() {
  int sensorValue = analogRead(WATER_SENSOR_PIN);
  bool waterDetected = sensorValue > WATER_THRESHOLD;

  // Only print when state changes
  if (waterDetected != lastWaterState) {
    if (waterDetected) {
      digitalWrite(LED_PIN, HIGH);
      Serial.println("💧 Water detected! LED ON");
      Serial.print("   Sensor value: ");
      Serial.println(sensorValue);
    } else {
      digitalWrite(LED_PIN, LOW);
      Serial.println("❌ No water. LED OFF");
      Serial.print("   Sensor value: ");
      Serial.println(sensorValue);
    }
    Serial.println("------------------------------");
    lastWaterState = waterDetected;
  }

  delay(300); // Check every 300ms
}

