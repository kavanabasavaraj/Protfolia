#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "OPPO F31 5G d5b6";
const char* password = "20076600";

WebServer server(80);

#define RELAY_PIN 26

bool doorOpen = false;
unsigned long unlockTime = 0;
const unsigned long unlockDuration = 5000;

void handleRoot()
{
  String html = R"rawliteral(
  <html>
  <head>
    <title>Face Recognition Door Lock</title>
  </head>
  <body>
    <h2>Face Recognition Door Lock System</h2>

    <a href="/unlock">
      <button style="width:200px;height:60px;">
        Unlock Door
      </button>
    </a>

    <br><br>

    <a href="/status">
      <button style="width:200px;height:60px;">
        Door Status
      </button>
    </a>

  </body>
  </html>
  )rawliteral";

  server.send(200, "text/html", html);
}

void handleUnlock()
{
  Serial.println("Door Unlock Request Received");

  // ACTIVE HIGH RELAY
  digitalWrite(RELAY_PIN, HIGH);

  doorOpen = true;
  unlockTime = millis();

  server.send(200, "text/plain", "Door Unlocked");
}

void handleStatus()
{
  String statusText;

  if (doorOpen)
    statusText = "OPEN";
  else
    statusText = "LOCKED";

  server.send(200, "text/plain", statusText);
}

void handleRelayOn()
{
  digitalWrite(RELAY_PIN, HIGH);
  server.send(200, "text/plain", "Relay ON");
}

void handleRelayOff()
{
  digitalWrite(RELAY_PIN, LOW);
  server.send(200, "text/plain", "Relay OFF");
}

void handleNotFound()
{
  server.send(404, "text/plain", "Page Not Found");
}

void setup()
{
  Serial.begin(115200);

  pinMode(RELAY_PIN, OUTPUT);

  // ACTIVE HIGH RELAY
  // LOW = Locked
  digitalWrite(RELAY_PIN, LOW);

  Serial.println();
  Serial.println("Connecting to WiFi...");

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi Connected");

  Serial.print("ESP32 IP Address: ");
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.on("/unlock", handleUnlock);
  server.on("/status", handleStatus);

  // Manual Testing URLs
  server.on("/on", handleRelayOn);
  server.on("/off", handleRelayOff);

  server.onNotFound(handleNotFound);

  server.begin();

  Serial.println("HTTP Server Started");
}

void loop()
{
  server.handleClient();

  if (doorOpen)
  {
    if (millis() - unlockTime >= unlockDuration)
    {
      // Lock Again
      digitalWrite(RELAY_PIN, LOW);

      doorOpen = false;

      Serial.println("Door Locked Again");
    }
  }
}
