# AUTOMATIC-INDUSTRIAL-MONITORING-SYSTEM-USING-NODEMCU

#include <ESP8266WiFi.h>
#include <WiFiClient.h>
#include <ThingSpeak.h>
#include <DHT.h>

// ================== USER SETTINGS ===================
const char* WIFI_SSID     = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

// ThingSpeak
unsigned long THINGSPEAK_CHANNEL_ID = 1234567;     // <-- replace with your channel ID
const char*   THINGSPEAK_API_KEY    = "YOUR_API_KEY_WRITE"; // <-- replace with your Write API Key

// Sensors & I/O pins (NodeMCU labels)
#define DHTPIN       D4     // DHT11 data pin
#define DHTTYPE      DHT11
#define FIRE_PIN     D5     // Fire sensor digital output (DO)
#define BUZZER_PIN   D6     // Active buzzer (HIGH = ON)

// Timing
const unsigned long UPLOAD_INTERVAL_MS = 16000; // >= 15s recommended by ThingSpeak
const unsigned long SENSOR_READ_RETRY_DELAY_MS = 2000;

// Alarm thresholds
const float TEMP_ALARM_C      = 50.0;  // trigger buzzer if temperature exceeds this
const int   FIRE_ACTIVE_LEVEL = LOW;   // many flame modules pull DO LOW when flame is detected
// If your module outputs HIGH on fire, set FIRE_ACTIVE_LEVEL to HIGH

// ====================================================

DHT dht(DHTPIN, DHTTYPE);
WiFiClient client;

unsigned long lastUpload = 0;

// ---------- WiFi Helpers ----------
void connectWiFi() {
  if (WiFi.status() == WL_CONNECTED) return;

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.print("Connecting to WiFi");
  unsigned long startAttempt = millis();
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(500);
    if (millis() - startAttempt > 20000) { // 20s timeout
      Serial.println("\nWiFi connect timeout, retrying...");
      WiFi.disconnect();
      delay(1000);
      WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
      startAttempt = millis();
    }
  }
  Serial.print("\nWiFi connected. IP: ");
  Serial.println(WiFi.localIP());
}

// ---------- Buzzer Control ----------
void buzzerOn()  { digitalWrite(BUZZER_PIN, HIGH); }
void buzzerOff() { digitalWrite(BUZZER_PIN, LOW);  }

// ---------- Setup ----------
void setup() {
  Serial.begin(115200);
  delay(100);

  pinMode(FIRE_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  buzzerOff();

  dht.begin();

  connectWiFi();
  ThingSpeak.begin(client);

  Serial.println("System ready.");
}

// Read DHT with a small retry to avoid NaN
bool readDHT(float &tempC, float &hum) {
  for (int i = 0; i < 3; i++) {
    hum = dht.readHumidity();
    tempC = dht.readTemperature(); // Celsius

    if (!isnan(hum) && !isnan(tempC)) {
      return true;
    }
    delay(SENSOR_READ_RETRY_DELAY_MS);
  }
  return false;
}

// ---------- Main Loop ----------
void loop() {
  // Ensure WiFi is up
  if (WiFi.status() != WL_CONNECTED) {
    connectWiFi();
  }

  unsigned long now = millis();
  if (now - lastUpload >= UPLOAD_INTERVAL_MS) {
    lastUpload = now;

    float tempC = NAN, hum = NAN;
    bool dhtOK = readDHT(tempC, hum);

    // Fire sensor reading
    int fireRaw = digitalRead(FIRE_PIN);
    int fireDetected = (fireRaw == FIRE_ACTIVE_LEVEL) ? 1 : 0;

    // Alarm logic: buzzer if fire OR very high temp
    if (fireDetected == 1 || (dhtOK && tempC >= TEMP_ALARM_C)) {
      buzzerOn();
    } else {
      buzzerOff();
    }

    // Debug log
    Serial.print("DHT OK: "); Serial.print(dhtOK ? "YES" : "NO");
    Serial.print("  TempC: "); Serial.print(tempC);
    Serial.print("  Hum%: "); Serial.print(hum);
    Serial.print("  Fire: "); Serial.print(fireDetected);
    Serial.println();

    // Prepare ThingSpeak fields
    if (dhtOK) {
      ThingSpeak.setField(1, tempC);     // Field1: Temperature
      ThingSpeak.setField(2, hum);       // Field2: Humidity
    } else {
      // Send sentinel values if DHT failed (optional)
      ThingSpeak.setField(1, -99);
      ThingSpeak.setField(2, -1);
    }
    ThingSpeak.setField(3, fireDetected); // Field3: Fire status (0/1)

    // Optional: Status message
    if (dhtOK && fireDetected == 0) {
      ThingSpeak.setStatus("OK");
    } else if (!dhtOK) {
      ThingSpeak.setStatus("DHT read error");
    } else if (fireDetected == 1) {
      ThingSpeak.setStatus("FIRE DETECTED");
    }

    // Write to ThingSpeak
    int httpCode = ThingSpeak.writeFields(THINGSPEAK_CHANNEL_ID, THINGSPEAK_API_KEY);

    if (httpCode == 200) {
      Serial.println("ThingSpeak update successful.");
    } else {
      Serial.print("ThingSpeak update failed, HTTP error code: ");
      Serial.println(httpCode);
    }
  }

  // Small idle delay; main timing uses millis
  delay(50);
}
