## 2020 17 Sept 

Usamos discord para communicar

ELEGIMOS PROYECTO INVESTIGACIÓN BLOCKCHAIN
Profesor: Gaston Maron

Viejo video
Supply Chain Provenance with Sawtooth
 
Sawtooth Lake is a modular platform for building, deploying, and running distributed ledgers. Distributed ledgers provide a digital record (such as asset ownership) that is maintained without a central authority or implementation. For more information, visit 01.org/Sawtooth
 
Descubrimos el nuevo video actualizado
Introduction to Hyperledger Sawtooth
 
Designed for versatility and scalability, Hyperledger Sawtooth is a modular blockchain suite. Hyperledger Sawtooth supports both permissioned and permissionless deployments. It includes a novel consensus algorithm, Proof of Elapsed Time (PoET). PoET targets large distributed validator populations with minimal resource consumption. Transaction business logic is decoupled from the consensus layer into Transaction Families that allow for restricted or unfettered semantics.
De Hyperledger

![materialInicio](https://cdn.discordapp.com/attachments/768981442751234058/768981943932944404/unknown.png)

Compra de componentes
![CompraDeComponentes](https://cdn.discordapp.com/attachments/768981442751234058/768982683757314078/unknown.png)

![Sawtooth](https://cdn.discordapp.com/attachments/768981442751234058/768982924175343646/unknown.png)

Investigacion sawtooth:  https://www.hyperledger.org/use/sawtooth
Hyperledger Sawtooth supports a variety of consensus algorithms, including Practical Byzantine Fault Tolerance (PBFT) and Proof of Elapsed Time (PoET)

Github: https://github.com/hyperledger/sawtooth-core

Demo: https://demo.bitwise.io/fish/

## 21 sept
Empezamos a hacer:

Informe
https://docs.google.com/document/d/1GZxxLkdeoFyAm5Cbtg3AKFoYKyLJCC_U166YeKdXXEs/edit?usp=sharing

Slide
https://docs.google.com/presentation/d/11Vt8AZPkzVtdEfQqgPgpsU43SAxtujf45PDh3IVwlro/edit?usp=sharing

Investigación sobre el circuito, compra de cables
Tutoriales visto
esp8266
https://www.youtube.com/watch?v=2cjufbgOBYo
Rfid placa
https://www.youtube.com/watch?v=FeLB6cAN_wI
Placa a sitio
https://www.instructables.com/id/Arduino-Esp8266-Post-Data-to-Website/

CREACIÓN DEL SITIO
Sitio django heroku
https://devcenter.heroku.com/articles/getting-started-with-python
Django
https://www.youtube.com/watch?v=e1IyzVyrLSU
Sawtooth ejemplo
https://www.youtube.com/watch?v=wleTLCHW2lk


circuito con proteus?

Librerias proteus
https://sirboatengonline.com/2019/12/arduino-sensor-libraries-for-proteus-simulation/#Download_and_Install_Arduino_Proteus_Libraries




## 22 sept
Finalmente usamos fritzing
https://www.filehorse.com/download-fritzing-64/
https://github.com/miguelbalboa/rfid/tree/master/doc/fritzing
Nodemcu video
https://www.youtube.com/watch?v=SiU-QZwik8w
https://www.youtube.com/watch?v=WW0l3b2fbzM
https://www.youtube.com/watch?v=uLkpILpQKuY
https://www.youtube.com/watch?v=BfUtpScdQ9Y

https://www.youtube.com/watch?v=6hpIjx8d15s

Rfid circuito preliminar
![ConexionInicial1](https://cdn.discordapp.com/attachments/768981442751234058/768982974897061908/unknown.png)
Nodemcu circuito preliminar
![ConexionInicial2](https://cdn.discordapp.com/attachments/768981442751234058/768983013055791154/unknown.png)
CUIDADO son esquemas inicales!

Esquemático preliminar hecho
Hice estructura informe
Draw io para esquema del proyecto
Curso sobre blockchain (week 1)
https://www.coursera.org/learn/cryptocurrency/home/week/1

GRUPO SLACK 
24 sept
Blockchain


![HashPointer](https://cdn.discordapp.com/attachments/768981442751234058/768983060929708072/unknown.png)

Rfid lib
https://github.com/miguelbalboa/rfid


![LibArduino](https://cdn.discordapp.com/attachments/768981442751234058/768983120628154368/unknown.png)



Arduino ide

![ArduinoUnoCOM7](https://cdn.discordapp.com/attachments/768981442751234058/768983178979049492/unknown.png)
![ArduinoUnoCOM3](https://cdn.discordapp.com/attachments/768981442751234058/768983218074419211/unknown.png)

COM3 aca

Se logró hacer un test del rfid
Tarjeta 02
Tag 37

```
#include "MFRC522.h"
#include <avr/power.h>

#define SS_PIN 10
#define RST_PIN 9
#define SP_PIN 8
MFRC522 rfid(SS_PIN, RST_PIN);
MFRC522::MIFARE_Key key;
void setup()
{
  Serial.begin(9600); //for status and debug
  delay(2000);//delay before kicking things off
  rfid.PCD_Init();
}
void loop() 
{
  //////////////////
  ///////// RFID START
  if (!rfid.PICC_IsNewCardPresent() || !rfid.PICC_ReadCardSerial())
    return;

  // Serial.print(F("PICC type: "));
  MFRC522::PICC_Type piccType = rfid.PICC_GetType(rfid.uid.sak);
  // Serial.println(rfid.PICC_GetTypeName(piccType));

  // Check is the PICC of Classic MIFARE type
  if (piccType != MFRC522::PICC_TYPE_MIFARE_MINI &&
    piccType != MFRC522::PICC_TYPE_MIFARE_1K &&
    piccType != MFRC522::PICC_TYPE_MIFARE_4K) {
    Serial.println(F("Your tag is not of type MIFARE Classic."));
    return;
  }

  String strID = "";
  for (byte i = 0; i < 4; i++) {
    strID +=
    (rfid.uid.uidByte[i] < 0x10 ? "0" : "") +
    String(rfid.uid.uidByte[i], HEX) +
    (i!=3 ? ":" : "");
  }
  strID.toUpperCase();

  Serial.print("Tap card key: ");
  Serial.println(strID);

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
  //////////////////
  ///////// RFID END
}
```

Consulta
https://recursospython.com/guias-y-manuales/aplicacion-blockchain-desde-cero/

## 26 sept


![EsquemaArduinoUno1](https://cdn.discordapp.com/attachments/768981442751234058/768983276093177856/unknown.png)
![EsquemaArduinoUno2](https://cdn.discordapp.com/attachments/768981442751234058/768983315809960016/unknown.png)
![EsquemaNodeMcu](https://cdn.discordapp.com/attachments/768981442751234058/768983379134906368/unknown.png)
![EsquemaInicial2](https://cdn.discordapp.com/attachments/768981442751234058/768983447065722920/unknown.png)
(CUIDADO es una version inical)

![Esquemav1](https://cdn.discordapp.com/attachments/768981442751234058/768983830253666314/unknown.png)
(CUIDADO no usar rx/tx usar D2/D3)

![ATcmd](https://cdn.discordapp.com/attachments/768981442751234058/768983997480697917/unknown.png)





https://store.arduino.cc/usa/arduino-uno-rev3
https://www.arduino.cc/en/Guide/ArduinoUno
https://create.arduino.cc/projecthub/products/arduino-uno-genuino-uno

https://create.arduino.cc/projecthub/electropeak/getting-started-w-nodemcu-esp8266-on-arduino-ide-28184f



Correccion circuito



ESP8266 AT COMMANDS
https://www.espressif.com/sites/default/files/documentation/4a-esp8266_at_instruction_set_en.pdf


https://www.instructables.com/id/Get-Started-with-ESP8266-Using-AT-Commands-NodeMCU/

Error avr
https://arduino.stackexchange.com/questions/17/avrdude-stk500-getsync-not-in-sync-resp-0x00-aka-some-dude-named-avr-won

Check connections again
https://forum.arduino.cc/index.php?topic=481405.0

Blockchain que es
https://www.welivesecurity.com/la-es/2018/09/04/blockchain-que-es-como-funciona-y-como-se-esta-usando-en-el-mercado/

## 27 sept
Informe y slide terminados
## 28 sept
Entrega
Investigacion coursera btc course
## 5 oct
https://recursospython.com/guias-y-manuales/aplicacion-blockchain-desde-cero/
## 19 oct
Sitio hecho 
Github repo hecho
## 20 oct
Prueba del nodemcu
Nodemcu tuto
https://www.youtube.com/watch?v=p06NNRq5NTU

https://www.youtube.com/watch?v=SiU-QZwik8w

Lib
https://github.com/esp8266/Arduino
https://github.com/esp8266/Arduino/tree/master/libraries/ESP8266WiFi/src
Poner en preferences, additional board manager
http://arduino.esp8266.com/stable/package_esp8266com_index.json

instalar


![BoardMan](https://cdn.discordapp.com/attachments/768981442751234058/768984037355683850/unknown.png)

![COM4](https://cdn.discordapp.com/attachments/768981442751234058/768984094867718144/unknown.png)


Driver
https://www.arduined.eu/tag/ch340g/
CH341SER>SETUP
Conectar usbmini al esp8266 solo con la compu
```
//TEST 1 LED
void setup()
{
  pinMode(LED_BUILTIN,OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```


```
//TEST 2 LED port
char data;
String SerialData="";

void setup() 
{
  Serial.begin(9600);
  pinMode(LED_BUILTIN,OUTPUT);     // corresponds to the internal LED
}

void loop() 
{
  // read the string from the serial monitor (the console)
  while(Serial.available()) {
    delay(15);
    data=Serial.read();
    SerialData+=data;
  }

  // turn LED on or off (and send message back to console)
  if(SerialData=="on") {
    digitalWrite(LED_BUILTIN,LOW);
    Serial.println("LED ON");
  }
  if(SerialData=="off") {
    Serial.println("LED OFF");
    digitalWrite(LED_BUILTIN,HIGH);
  }
  SerialData="";
}
```




```
//WIFI y communicacion gpio con arduino
#include <ESP8266WiFi.h>
#include <Wire.h>

//settings._______________________
const char* ssid     = "MovistarFibra-1806E0"; //wifi 2.4ghz config
const char* password = "ic3ksvsr5mDrYaJhRAPo";    
const int relayPin1 = 0; //D3 GPIO config
const int relayPin2 = 4; //D2
//________________________________

//variable._____________________________
boolean wifiConnected = false;
//________________________________

//functions.________________________________
// connect to wifi – returns true if successful or false if not
boolean connectWifi(){
  boolean state = true;
  int i = 0;
  
  WiFi.mode(WIFI_STA); //para conectarla a una red Wi-Fi a través de un AP
  WiFi.begin(ssid, password); //se conecta
  Serial.println("");
  Serial.println("Connecting to WiFi");

  // Wait for connection
  Serial.print("Connecting ...");
  while (WiFi.status() != WL_CONNECTED) { //si estado no conectado reintentar
    delay(500);
    Serial.print(".");
    if (i > 10){
      state = false;
      break;
    }
    i++;
  }
  
  if (state){
    Serial.println("");
    Serial.print("Connected to ");
    Serial.println(ssid);
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP()); //muestra ip asignada del nodemcu
  }
  else {
    Serial.println("");
    Serial.println("Connection failed.");
  }
  
  return state;
}
//________________________________

void setup() 
{
  Serial.begin(9600);
  //configure pins
  pinMode(relayPin1, OUTPUT);
  pinMode(relayPin2, OUTPUT);
  //configure wifi
  wifiConnected = connectWifi();
  //configure connection arduino to nodemcu
  Wire.begin(D2,D2); //i2c D2 arduino to D2 nodemcu
}

void loop() 
{
 
}
```




INFO FUNCION connectWifi
WIFI.mode
https://www.esploradores.com/wp-content/uploads/2018/06/Modos-de-conexi%C3%B3n-WiFi-3.pdf
WIFI.status
https://www.arduino.cc/en/Reference/WiFiStatus


## 22 oct
Reordenar bitacora en la wiki.

Investigación sobre blockchain. Algunos proyectos a investigar:
xx network, algorand, ripple, flare, reserve, usdc, dai, paxg, polkadot, stellar lumen, brave attention token, energy web token, ocean, quant, iota, monero,bitcoin, ethereum,kleros

## 24 oct
spi vs i2c
https://aticleworld.com/difference-between-i2c-and-spi/#:~:text=I2C%20supports%20multiple%20devices%20on,better%20for%20a%20short%20distance.

el RFID scanner usa SPI

usando arduino wire, protocolo i2c, para communicar. con pines SDA y SCL
NodeMCU master wire a Arduino slave
https://arduwiki.perut.org/index.php/Wire
ver ej3
revisar conneciones arduino->nodemcu      A4/SDA->SDA/D1/4       A5/SCL->SCL/D2/5
https://www.esp8266.com/viewtopic.php?p=49060



maybe use only nodemcu?
https://www.quora.com/Should-I-buy-the-Arduino-Uno-or-NodeMCU#:~:text=use%20Arduino%20Uno.-,But%20you%20want%20to%20monitor%20or%20control%20something%20remotely%20via,programmed%20directly%20using%20Arduino%20IDE.&text=one%20analog%20pin.-,While%20Arduino%20Uno%20has%2014%20digital%20pins%20and%206%20analog,of%20power%20than%20Arduino%20Uno.

lib arduino JSON para formato d datos nodemcu a sitio despues 
https://github.com/bblanchon/ArduinoJson
actualizar a v6 el codigo de ref tiene v5
https://arduinojson.org/v6/doc/upgrade/
poner en C:\Users\%USERNAME%\Documents\Arduino\libraries

string to c string (char*)
https://stackoverflow.com/questions/7352099/stdstring-to-char

Separar codigo del arduino y esp8266 en distintas carpetas. se tiene que subir el codigo a cada una de las 2 placas

arduino.ino
```
#include <Wire.h>
#include <SPI.h>
#include <MFRC522.h>
#include <avr/power.h>
#include <ArduinoJson.h>

#define SS_PIN 10
#define RST_PIN 9
#define SP_PIN 8

//settings._______________________
MFRC522 rfid(SS_PIN, RST_PIN); //rfid scanner
MFRC522::MIFARE_Key key;
const int ARDUINO_SLAVEID = 8;
enum {
   WIRE_REQUEST_SLAVEID = 1,
   WIRE_REQUEST_CARDKEY = 2
};
//________________________________

//variables._______________________
char masterWireCommand = 0;
String cardKey = "PLEASE SCAN A CARD";
//________________________________


//functions.________________________________
char* writeJson(String keydata)
{
      char* jsonData = "";
      StaticJsonDocument<JSON_OBJECT_SIZE(1)> doc; //json lib v6
      doc["CardKey"] = keydata;
      serializeJson(doc,jsonData,128);
      return jsonData;
}
// function that executes when data is received from master
void readMasterData()
{
  masterWireCommand = Wire.read();
}
//executes when master request data
void sendDataToMaster()
{
  switch(masterWireCommand){
    case WIRE_REQUEST_SLAVEID:
      Wire.write(ARDUINO_SLAVEID);
      break;
    case WIRE_REQUEST_CARDKEY:
      Wire.write(writeJson(cardKey));
      break;
  }
}
//________________________________

void setup() 
{
 //Wire i2c for arduino/nodemcu
 Wire.begin(ARDUINO_SLAVEID);                //slave, join i2c bus with address 8
 Wire.onReceive(readMasterData); // ejecuta la funcion receiveEvent cuando recibe datos en D2 input
 Wire.onRequest(sendDataToMaster);
 //pin
 pinMode(3, OUTPUT);  //D3 output
 //RFID and SPI for RFID/arduino
 SPI.begin();
 delay(2000);//delay before kicking things off
 rfid.PCD_Init();
 //serial console
 Serial.begin(9600);  
}

void loop() 
{
   delay(100);
  ///////// RFID START
  if (!rfid.PICC_IsNewCardPresent() || !rfid.PICC_ReadCardSerial()) //wait for card scan
    return;

  // Serial.print(F("PICC type: "));
  MFRC522::PICC_Type piccType = rfid.PICC_GetType(rfid.uid.sak);
  // Serial.println(rfid.PICC_GetTypeName(piccType));

  // Check is the PICC of Classic MIFARE type
  if (piccType != MFRC522::PICC_TYPE_MIFARE_MINI &&
    piccType != MFRC522::PICC_TYPE_MIFARE_1K &&
    piccType != MFRC522::PICC_TYPE_MIFARE_4K) {
    Serial.println(F("Your tag is not of type MIFARE Classic."));
    return;
  }

  String cardKeyScanning = "";
  for (byte i = 0; i < 4; i++) { //read card key
    cardKeyScanning +=
    (rfid.uid.uidByte[i] < 0x10 ? "0" : "") +
    String(rfid.uid.uidByte[i], HEX) +
    (i!=3 ? ":" : "");
  }
  cardKeyScanning.toUpperCase();
  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
  cardKey = cardKeyScanning;
  ///////// RFID END

  Serial.print("Tap card key: ");
  Serial.println(cardKey);
}
```

nodemcu.ino
```
#include <ESP8266WiFi.h>
#include <Wire.h>

//settings._______________________
const char* ssid     = "MovistarFibra-1806E0"; //wifi 2.4ghz config
const char* password = "ic3ksvsr5mDrYaJhRAPo"; 
//I2C
const uint8_t ARDUINO_SLAVEID = 8;
const uint8_t WIRE_REQUEST_SLAVEID = 1;
const uint8_t WIRE_REQUEST_CARDKEY = 2;
//________________________________

//variable._____________________________
boolean wifiConnected = false;
boolean arduinoConnected = false;
//________________________________

//functions.________________________________
// connect to wifi – returns true if successful or false if not
boolean connectArduino()
{
  boolean state;
  sendWireCommandToSlave(WIRE_REQUEST_SLAVEID, 1);
  Serial.println ("Pidiendo ID del Arduino...");
  if (Wire.available()) {
      Serial.print("Id del esclavo: ");
      Serial.println(Wire.read(), DEC);
      state=true;
 }else{
      Serial.println ("No responde el Arduino!");
      state=false;
      }
 return state;
}
// connect to wifi – returns true if successful or false if not
boolean connectWifi()
{
  boolean state = true;
  int i = 0;
  
  WiFi.mode(WIFI_STA); //para conectarla a una red Wi-Fi a través de un AP
  WiFi.begin(ssid, password); //se conecta
  Serial.println("");
  Serial.println("Connecting to WiFi");

  // Wait for connection
  Serial.print("Connecting ...");
  while (WiFi.status() != WL_CONNECTED) { //si estado no conectado reintentar
    delay(500);
    Serial.print(".");
    if (i > 10){
      state = false;
      break;
    }
    i++;
  }
  
  if (state){
    Serial.println("");
    Serial.print("Connected to ");
    Serial.println(ssid);
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP()); //muestra ip asignada del nodemcu
  }
  else {
    Serial.println("");
    Serial.println("Connection failed.");
  }
  
  return state;
}

//i2c. master envia commando al slave
void sendWireCommandToSlave(const uint8_t cmd, const uint8_t slaveDataSize) //sendWireCommandToSlave byte byte
{
   Wire.beginTransmission(ARDUINO_SLAVEID);
   Wire.write(cmd);
   Wire.endTransmission();
   Wire.requestFrom(ARDUINO_SLAVEID, slaveDataSize);  //espera datos
}
void sendToWebsite(String jsonData)
{
  Serial.println("Send To Website:"); 
  Serial.println(jsonData); 
}
// function that executes when data is received from master
void receiveCardKeyFromSlave() {
 String slaveData="";
 while (Wire.available() > 0) {
    char c = Wire.read();      /* receive byte as a character */
    slaveData += c;
  }
    Serial.println(slaveData);           /* print the request data */
    sendToWebsite(slaveData);
}
//________________________________

void setup() 
{
  Serial.begin(9600);
  
  //configure wifi
  wifiConnected = connectWifi();
  
  //configure connection arduino to nodemcu
  Wire.begin(D1,D2); // SDA D1 SCL D2
  arduinoConnected = connectArduino();
}

void loop() 
{
  if(wifiConnected == false) wifiConnected = connectWifi();
  if(arduinoConnected == false) arduinoConnected = connectArduino();
  
  if(arduinoConnected == true){
    sendWireCommandToSlave(WIRE_REQUEST_CARDKEY, 128); //wait for slave jsondata cardkey;
    receiveCardKeyFromSlave();
  }
  
  delay(2000);
}
```
## 25 oct
https://www.youtube.com/watch?v=dWM4p_KaTHY

Rfid para nodemcu
https://www.instructables.com/MFRC522-RFID-Reader-Interfaced-With-NodeMCU/

Solo vamos a usar el nodemcu solo al final. 3.3v vs 5v
https://www.reddit.com/r/arduino/comments/8elsur/arduino_uno_vs_nodemcu/

Build a webserver with nodemcu
https://randomnerdtutorials.com/esp8266-web-server/

Input form
https://randomnerdtutorials.com/esp32-esp8266-input-data-html-form/
POST Requests With JSON
https://www.youtube.com/watch?v=Edbxyl2BhyU

Post http data to other server
https://www.youtube.com/watch?v=6XPJZIGZ2gw

![nodemcuBoard](https://media.discordapp.net/attachments/768981442751234058/769933796827987988/unknown.png)
![nodemcuBoard2](https://media.discordapp.net/attachments/768981442751234058/769937910500950056/unknown.png?width=616&height=889)

```
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <ESP8266HTTPClient.h>
#include <ArduinoJson.h>
//RFID
#include <SPI.h>
#include <MFRC522.h>

//RFID
#define SS_PIN 2  //D4
#define RST_PIN 0 //D3

//settings._______________________
//WIFI
String ssid     = "MovistarFibra-1806E0"; //wifi 2.4ghz config
String password = "ic3ksvsr5mDrYaJhRAPo"; 
int serverport = 80;
//SERVER
WiFiServer server(serverport);
String heroku_url = "https://peaceful-earth-53515.herokuapp.com";
String heroku_post_card = "post?";
HTTPClient http;
String header;
String clientCharTemp;
//RFID
MFRC522 rfid(SS_PIN, RST_PIN);
MFRC522::MIFARE_Key key;
//________________________________

//variable._____________________________
boolean wifiConnected = false;
int serverConnected = false;
String cardKey = "PLEASE SCAN A CARD";
//serial
char tempchar;
String menuCmd="";
String userInput="";
String jsonCardKey = "";
String httpCardKey = "";
// Current time
unsigned long currentTime = millis();
// Previous time
unsigned long previousTime = 0; 
// Define timeout time in milliseconds (example: 2000ms = 2s)
const long timeoutTime = 2000;
//________________________________

//functions.________________________________
void webserver()
{
  if(serverConnected) {
 //server.handleClient();
 WiFiClient client = server.available();   // Listen for incoming clients

  if (client) {                             // If a new client connects,
      Serial.println("New Client.");          // print a message out in the serial port
      String currentLine = "";                // make a String to hold incoming data from the client
      currentTime = millis();
      previousTime = currentTime;
      while (client.connected() && currentTime - previousTime <= timeoutTime) { // loop while the client's connected
        currentTime = millis();         
        if (client.available()) {             // if there's bytes to read from the client,
          char c = client.read();             // read a byte, then
          Serial.write(c);                    // print it out the serial monitor
          header += c;
          if (c == '\n') {                    // if the byte is a newline character
            // if the current line is blank, you got two newline characters in a row.
            // that's the end of the client HTTP request, so send a response:
            if (currentLine.length() == 0) {
              // HTTP headers always start with a response code (e.g. HTTP/1.1 200 OK)
              // and a content-type so the client knows what's coming, then a blank line:
              client.println("HTTP/1.1 200 OK");
              client.println("Content-type:text/html");
              client.println("Connection: close");
              client.println();

              if (header.indexOf("GET /get?console=menu") >= 0) {
                  clientCharTemp="";
                  clientCharTemp+= "<br>_______________________________________"
                  "<br>COMMAND MENU"
                  "<br>type a command to execute. command list:"
                  "<br>menu : show menu"
                  "<br>wifiinfo : show connected wifi info"
                  "<br>scan : scan rfid card"
                  "<br>upload : send cardkey to server"
                  "<br>_______________________________________";
              } else if (header.indexOf("GET /get?console=wifiinfo") >= 0) {
                  clientCharTemp="";
                  clientCharTemp+= "<br>Connected to "+ ssid;
              } else if (header.indexOf("GET /get?console=scan") >= 0) {
                  scanRfidCard();
              } else if (header.indexOf("GET /get?console=upload") >= 0) {
                  writeCardkeyInHttp();
                  sendToWebsite();
              }
              
              // Display the HTML web page
              client.println("<!DOCTYPE html><html>");
              client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
              client.println("<link rel=\"icon\" href=\"data:,\"></head>");
              
              // Web Page Heading
              client.println("<body><h1>ESP8266 Web Server</h1>");
              
              // content
              client.println("<p>Last scan: "+cardKey+"</p>");
              client.println("<form action=\"/get\"><input type=\"text\" name=\"console\"><br><br>");
              client.println("<input type=\"submit\" value=\"Submit\"></form>");  
              client.println("<br>___________________________________________________<br>");
              client.println("<p>"+clientCharTemp+"</p>");
              client.println("<br>___________________________________________________<br></body></html>");
              
              // The HTTP response ends with another blank line
              client.println();
              // Break out of the while loop
              break;
            } else { // if you got a newline, then clear currentLine
              currentLine = "";
            }
          } else if (c != '\r') {  // if you got anything else but a carriage return character,
            currentLine += c;      // add it to the end of the currentLine
          }
        }
      }
      // Clear the header variable
      header = "";
      // Close the connection
      client.stop();
      Serial.println("Client disconnected.");
      Serial.println("");
    }
  }
}

// read the string from the serial monitor (the console)
void readUserInput()
{
  userInput="";
  while(!Serial.available()); //wait for input
  while(Serial.available()) {
    delay(15);
    tempchar=Serial.read();
    userInput+=tempchar;
  }
}
void readMenuCmd()
{
  while(Serial.available()) {
    delay(15);
    tempchar=Serial.read();
    menuCmd+=tempchar;
  }
}

void showMenuCmd()
{
  Serial.println("\n______________________________________________________");
  Serial.println("COMMAND MENU");
  Serial.println("type a command to execute. command list:");
  Serial.println("menu : show menu");
  Serial.println("wifi : connect to wifi");
  Serial.println("wifiinfo : show connected wifi info");
  Serial.println("server : start server");
  Serial.println("scan : scan a card");
  Serial.println("upload : upload card rfid to website");
  Serial.println("debug : show debug info");
  Serial.println("______________________________________________________");
}
void writeCardkeyInJson()
{
      //char* cardKeyJ = "";
      Serial.println("\nWriting JSON...");
      //StaticJsonDocument<JSON_OBJECT_SIZE(1)> doc; //json lib v6
      //doc["CardKey"] = cardKeyJ;
      //serializeJson(doc,jsonCardKey,112);
      jsonCardKey = "{\"Cardkey\":\"" + cardKey + "\"}";
      Serial.println("JSON DONE");
}
void writeCardkeyInHttp()
{
      Serial.println("\nWriting HTTP...");
      httpCardKey = "CARDKEY=" + cardKey;
      Serial.println("HTTP DONE");
}
void infoWifi()
{
    Serial.println("");
    Serial.print("Connected to ");
    Serial.println(ssid);
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP()); //muestra ip asignada del nodemcu
}
// connect to wifi – returns true if successful or false if not
boolean connectWifi()
{
  boolean state = true;
  int i = 0;
  
  WiFi.mode(WIFI_STA); //para conectarla a una red Wi-Fi a través de un AP
  Serial.println("\nWiFi Config, type !retry to reconnect or enter new SSID");
  Serial.println("TYPE SSID ");
  readUserInput();
  if(userInput != "!retry")
  {
    ssid=userInput;
    Serial.println("TYPE PASSWORD ");
    readUserInput();
    password=userInput;
  }
    Serial.print("SSID: ");
    Serial.println(ssid);
    Serial.print("PASSWORD: ");
    Serial.println(password);
    WiFi.begin(ssid, password); //se conecta
    Serial.println("");
    Serial.println("Connecting to WiFi");

  // Wait for connection
  Serial.print("Connecting ...");
  while (WiFi.status() != WL_CONNECTED) { //si estado no conectado reintentar
    delay(500);
    Serial.print(".");
    if (i > 10){
      state = false;
      break;
    }
    i++;
  }
  
  if (state){
    infoWifi();
  }
  else {
    Serial.println("");
    Serial.println("Connection failed.");
  }
  return state;
}

boolean connectWifiSetup()
{
  boolean state = true;
  int i = 0;
  
  WiFi.mode(WIFI_STA); //para conectarla a una red Wi-Fi a través de un AP
    WiFi.begin(ssid, password); //se conecta
    Serial.println("");
    Serial.println("Connecting to WiFi");

  // Wait for connection
  Serial.print("Connecting ...");
  while (WiFi.status() != WL_CONNECTED) { //si estado no conectado reintentar
    delay(500);
    Serial.print(".");
    if (i > 10){
      state = false;
      break;
    }
    i++;
  }
  
  if (state){
    infoWifi();
  }
  else {
    Serial.println("");
    Serial.println("Connection failed.");
  }
  return state;
}

void sendToWebsite()
{
  String httpTempData;
  httpTempData="";
  Serial.println("DATA TO SEND: "); 
  Serial.println(httpCardKey); 
  Serial.print("Sending To Website: "); 
  Serial.println(heroku_url);
  httpTempData= httpCardKey;
  http.begin(heroku_url);
  http.addHeader("content-type","application/x-www-form-urlencoded");
  http.POST(httpTempData);
  //http.writeToStream(&Serial);
  http.end();
}

void scanRfidCard()
{
  Serial.println("\nPlace card in front of the RFID SCANNER");
  Serial.println("type exit to go back to menu");
  menuCmd="";
  //wait for card scan or select
  while ( (!rfid.PICC_IsNewCardPresent() || !rfid.PICC_ReadCardSerial() ) && menuCmd != "exit") {
    readMenuCmd(); 
  }
  if(menuCmd != "exit")
  {
    //CHECK TYPE MIFARE type
    // Serial.print(F("PICC type: "));
    MFRC522::PICC_Type piccType = rfid.PICC_GetType(rfid.uid.sak);
    // Serial.println(rfid.PICC_GetTypeName(piccType));
    if (piccType != MFRC522::PICC_TYPE_MIFARE_MINI &&
      piccType != MFRC522::PICC_TYPE_MIFARE_1K &&
      piccType != MFRC522::PICC_TYPE_MIFARE_4K) {
      Serial.println(F("Your tag is not of type MIFARE Classic."));
      return;
    }
    //SCAN
    Serial.print("\nUID tag :");
    String cardKeyScanning= "";
    byte letter;
    for (byte i = 0; i < rfid.uid.size; i++) 
    {
       Serial.print(rfid.uid.uidByte[i] < 0x10 ? " 0" : " ");
       Serial.print(rfid.uid.uidByte[i], HEX);
       cardKeyScanning.concat(String(rfid.uid.uidByte[i] < 0x10 ? " 0" : " "));
       cardKeyScanning.concat(String(rfid.uid.uidByte[i], HEX));
    }
    cardKeyScanning.toUpperCase();
    Serial.println();
    rfid.PICC_HaltA();
    rfid.PCD_StopCrypto1();
    cardKey = cardKeyScanning;
  }
 }

void showDebug()
{
  Serial.println("WIFI VAR:");
  Serial.println(ssid);
  Serial.println(password);
  Serial.println("KEYCARD VAR:");
  Serial.println(cardKey);
  Serial.println(httpCardKey);
}


//________________________________

void setup() 
{
  Serial.begin(9600);
  
  //RFID
  SPI.begin();
  rfid.PCD_Init();
  wifiConnected = connectWifiSetup();
  if(wifiConnected)
  {
    Serial.println("Starting server...");
    server.begin();
    serverConnected=1;
  }
  delay(2000);//delay before kicking things off
  showMenuCmd();
}

void loop() 
{
  webserver();
  readMenuCmd();
  if(menuCmd=="menu") {
      showMenuCmd();
    }
  if(menuCmd=="wifi") {
      wifiConnected = connectWifi();
      showMenuCmd();
    }
  if(menuCmd=="wifiinfo") {
      infoWifi();
      showMenuCmd();
    }
  if(menuCmd=="server") {
      if(wifiConnected)
      {
        Serial.println("Starting server...");
        server.begin();
        serverConnected = 1;
        Serial.println("Server address: ");
        Serial.print(WiFi.localIP());
        Serial.print(":");
        Serial.println(serverport);
      } else {
        Serial.println("Wifi not connected!");
      }
      showMenuCmd();
    }
  if(menuCmd=="scan") {
      scanRfidCard();
      showMenuCmd();
    }
  if(menuCmd=="upload") {
      writeCardkeyInHttp();
      sendToWebsite();
      showMenuCmd();
    }
  if(menuCmd=="debug") {
      showDebug();
      showMenuCmd();
    }
  menuCmd="";
  delay(1000);
}
```
git commit behind fix
https://stackoverflow.com/questions/14365736/warning-you-are-leaving-1-commit-behind-not-connected-to-any-of-your-branches

## 29 OCT
haciendo el sitio web heroku para recibir el cardkey del nodemcu
https://stackoverflow.com/questions/42212122/why-django-urls-end-with-a-slash

no funcionaba el http get del nodemcu retornaba error -1

http get request
https://arduino.stackexchange.com/questions/45625/simple-get-request-with-esp8266httpclient

https://arduinogetstarted.com/tutorials/arduino-http-request

https://stackoverflow.com/questions/41371156/esp8266-and-post-request
from heroku
https://stackoverflow.com/questions/61116318/fetching-data-with-arduino-esp82266-from-heroku-python-app
https://iandrosov.github.io/IoT-NodeMCU-Heroku-Part3/

wifi multi
https://tttapa.github.io/ESP8266/Chap07%20-%20Wi-Fi%20Connections.html

funciona finalmente el http get del nodemcu, habia que remplazar el https como http. ahora http devuele codigo 200 (OK)

![httpget](https://media.discordapp.net/attachments/768981442751234058/771540769382465567/unknown.png?width=1708&height=231)

## 12 nov
semanas de parciales terminadas, seguimos el taller
hicimos algunos fix en el sitio heroku
cambie el nombre del sitio ahora es:
https://ps6blockchain.herokuapp.com/
pc de trabajo cambio de OS a ubuntu
se puede manejar libs de arduino directamente en el IDE con tools/manage libraries

## 14-15 nov
blockchain tutorial
https://hackernoon.com/learn-blockchains-by-building-one-117428612f46

## 16 nov
la blockchain y nodos funcionan localmente
falta integrar base de datos

## 23 nov
la blockchain y nodos funcionan por internet
el nodo principal se reconstruyo en flask en vez de django, es mas comodo
nodo principal
https://ps6blockchain.herokuapp.com/
nodo 2
https://ps6node.herokuapp.com/

## 29 nov
documentado el archivo nodemcu.ino
limpiando el codigo y poniendo mas commandos para el nodemcu webserver
se puede limpiar el codigo de la funcion nodemcuwebserver usando SPIFFS
en vez de pasar el html por strings podemos abrir>enviar>cerrar un archivo html,css,ico,js ...  al cliente. limpia mucho codigo
https://tttapa.github.io/ESP8266/Chap11%20-%20SPIFFS.html

string splitter
https://stackoverflow.com/questions/9210528/split-string-with-delimiters-in-c

## 2 dec

ejemplo para generar addresses
```
import secrets
import sha3
import eth_keys
from eth_keys import keys

private_key = str(hex(secrets.randbits(256))[2:])
private_key_bytes = bytes.fromhex(private_key)
public_key_hex = keys.PrivateKey(private_key_bytes).public_key
public_key_bytes = bytes.fromhex(str(public_key_hex)[2:])
Keccak256_of_public_key_bytes = sha3.keccak_256(public_key_bytes).hexdigest()
public_address = keys.PublicKey(public_key_bytes).to_address()


print('\n Private_key:',private_key,
      '\n Private_key_bytes:',private_key_bytes,
      '\n Public_key_hex:',public_key_hex,
      '\n Public_key_bytes:',public_key_bytes,
      '\n Full_Keccak_digest:',Keccak256_of_public_key_bytes,
      '\n Ethereum address:',public_address)
```
## 3 dec
Fue agregado un diagrama en la pagina de chain mostrando la blockchain entera
![httpget](https://cdn.discordapp.com/attachments/748586263833083914/784200300164284416/unknown.png?width=1708&height=231)
## 4 dec
Fue agregado un modal mostrando el bloque agregado en la pagina
![httpget](https://cdn.discordapp.com/attachments/748586263833083914/784513904147038208/unknown.png?width=1708&height=231)
## 6 dec
Fue agregado una form para agregar transacciones a la blockchain
![httpget](https://cdn.discordapp.com/attachments/748586263833083914/785272997652987904/unknown.png?width=1708&height=231)

video SQLAlchemy
https://www.youtube.com/watch?v=w25ea_I89iM
