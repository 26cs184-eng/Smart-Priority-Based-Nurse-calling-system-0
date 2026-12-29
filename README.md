# Smart-Priority-Based-Nurse-calling-system-0
The Smart Priority-Based Nurse Calling System is an innovative smart healthcare project designed to improve patient safety and provide faster assistance in hospitals. The system uses an ESP32 microcontroller to identify patient requests based on different priority levels, helping nurses recognize and respond to urgent situations efficiently.
Nurse side
#include <WiFi.h>
#include <esp_now.h>
#include <LiquidCrystal.h>

// LCD connections
LiquidCrystal lcd(21, 22, 23, 18, 19, 25);

// LEDs
#define GREEN_LED 26
#define YELLOW_LED 27
#define RED_LED 14

// Buzzer
#define BUZZER 13

// Buttons
#define ACK_BUTTON 32
#define RESET_BUTTON 33

typedef struct {
  int room;
  int priority;
} Message;

Message receivedData;

volatile bool newCall = false;
bool callActive = false;
bool acknowledged = false;

void receiveCallback(
  const esp_now_recv_info_t *info,
  const uint8_t *data,
  int len
) {
  if (len == sizeof(Message)) {
    memcpy(&receivedData, data, sizeof(Message));
    newCall = true;
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  pinMode(ACK_BUTTON, INPUT_PULLUP);
  pinMode(RESET_BUTTON, INPUT_PULLUP);

  lcd.begin(16, 2);
  lcd.print("Nurse Station");
  lcd.setCursor(0, 1);
  lcd.print("System Ready");

  WiFi.mode(WIFI_STA);

  if (esp_now_init() != ESP_OK) {
    lcd.clear();
    lcd.print("Wireless Error");
    return;
  }

  esp_now_register_recv_cb(receiveCallback);
}

void loop() {

  if (newCall) {
    noInterrupts();
    Message temp = receivedData;
    newCall = false;
    interrupts();

    receivedData = temp;
    callActive = true;
    acknowledged = false;

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, LOW);
    digitalWrite(BUZZER, HIGH);

    lcd.clear();
    lcd.print("ROOM:");
    lcd.print(receivedData.room);
    lcd.setCursor(0, 1);

    if (receivedData.priority == 1) {
      lcd.print("NORMAL");
      digitalWrite(GREEN_LED, HIGH);
    }
    else if (receivedData.priority == 2) {
      lcd.print("URGENT");
      digitalWrite(YELLOW_LED, HIGH);
    }
    else if (receivedData.priority == 3) {
      lcd.print("EMERGENCY");
      digitalWrite(RED_LED, HIGH);
    }
  }

  if (callActive && !acknowledged &&
      digitalRead(ACK_BUTTON) == LOW) {

    acknowledged = true;
    digitalWrite(BUZZER, LOW);

    lcd.clear();
    lcd.print("Call Received");
    delay(300);
  }

  if (callActive &&
      digitalRead(RESET_BUTTON) == LOW) {

    callActive = false;
    acknowledged = false;

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, LOW);
    digitalWrite(BUZZER, LOW);

    lcd.clear();
    lcd.print("System Ready");
    delay(300);
  }
}

PATIENT SIDE 

#include <WiFi.h>
#include <esp_now.h>

#define GREEN_BUTTON 25
#define YELLOW_BUTTON 26
#define RED_BUTTON 27

// Replace with nurse ESP32 MAC address
uint8_t nurseMAC[] = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00
};

typedef struct {
  int room;
  int priority;
} Message;

Message data;

void setup() {
  Serial.begin(115200);

  pinMode(GREEN_BUTTON, INPUT_PULLUP);
  pinMode(YELLOW_BUTTON, INPUT_PULLUP);
  pinMode(RED_BUTTON, INPUT_PULLUP);

  WiFi.mode(WIFI_STA);

  if (esp_now_init() != ESP_OK) {
    Serial.println("ESP-NOW error");
    return;
  }

  esp_now_peer_info_t peer = {};
  memcpy(peer.peer_addr, nurseMAC, 6);
  peer.channel = 0;
  peer.encrypt = false;

  esp_now_add_peer(&peer);

  Serial.println("Patient Unit Ready");
}

void sendRequest(int priority) {
  data.room = 101;
  data.priority = priority;

  esp_now_send(nurseMAC, (uint8_t *)&data, sizeof(data));

  Serial.println("Request Sent");
}

void loop() {
  if (digitalRead(GREEN_BUTTON) == LOW) {
    sendRequest(1);
    delay(500);
  }

  if (digitalRead(YELLOW_BUTTON) == LOW) {
    sendRequest(2);
    delay(500);
  }

  if (digitalRead(RED_BUTTON) == LOW) {
    sendRequest(3);
    delay(500);
  }
}
