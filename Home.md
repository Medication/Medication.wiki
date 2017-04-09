// Medication
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

#define LIGHT_SENSOR A0
#define BUTTON 4
const int REED_PIN = 2; // Pin connected to reed switch
const int LED_PIN = 16; // LED pin - active-high

WiFiClient WIFI_CLIENT;
PubSubClient MQTT_CLIENT;

// Connect
void setup() {
// Initialize the serial port
  Serial.begin(9600);
  pinMode(REED_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  //Serial.println("IP address: ");

  // Configure light sensor pin as an input
  //pinMode(LIGHT_SENSOR, INPUT);

  // Configure LED pin as an output
  //pinMode(LED, OUTPUT);

  // Configure BUTTON pin as an input with a pullup
  //pinMode(BUTTON, INPUT_PULLUP);

  // Attempt to connect to a specific access point
  WiFi.begin("Columbia University", "");

  // Keep checking the connection status until it is connected
  while (WiFi.status() != WL_CONNECTED) {
      delay(500);
      Serial.println("trying......." + WiFi.status());
  }

  // Print the IP address of your module
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

// This function runs over and over again in a continuous loop
void loop() {
  // Check if we're connected to the MQTT broker
  if (!MQTT_CLIENT.connected()) {
    // If we're not, attempt to reconnect
    reconnect();
  }
  int proximity = digitalRead(REED_PIN); // Read the state of the switch
  boolean send = false;
  if (proximity == LOW) { // If the pin reads low, the switch is  closed.
    digitalWrite(LED_PIN, HIGH); // Turn the LED on
    MQTT_CLIENT.publish("iot_tut_555/iot_tutorial/from_esp8266", "Closed!");
  }  else  {
    Serial.println("Door open");
    MQTT_CLIENT.publish("iot_tut_555/iot_tutorial/from_esp8266", "Opened!");
    digitalWrite(LED_PIN, LOW); // Turn the LED off
    send = true;
  }

  // Publish a message to a topic
  if (send) {
    //MQTT_CLIENT.publish("iot_tut_555/iot_tutorial/from_esp8266", "Hodor!");
    send = false;
  }

  // Wait five seconds
  //delay(5000);
}

boolean tripped() {
  Serial.println("entered tripped");
  int proximity = digitalRead(REED_PIN); // Read the state of the switch
  while (true) {
    if (proximity == LOW) { // If the pin reads low, the switch is  closed.
      Serial.println("Switch closed");
      digitalWrite(LED_PIN, HIGH); // Turn the LED on
      return true;
    }  else  {
      digitalWrite(LED_PIN, LOW); // Turn the LED off
    }
  }
  
}

void reconnect() {
  // Set our MQTT broker address and port
  MQTT_CLIENT.setServer("iot.eclipse.org", 1883);
  MQTT_CLIENT.setClient(WIFI_CLIENT);

  // Loop until we're reconnected
  while (!MQTT_CLIENT.connected()) {
    // Attempt to connect
    Serial.println("Attempt to connect to MQTT broker");
    MQTT_CLIENT.connect("pb_esp8266");

    // Wait some time to space out connection requests
    delay(3000);
  }

  Serial.println("MQTT connected");
}
