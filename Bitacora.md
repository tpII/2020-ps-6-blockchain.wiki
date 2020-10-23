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
#include "SPI.h"
#include "MFRC522.h"
MFRC522 rfid(SS_PIN, RST_PIN);
MFRC522::MIFARE_Key key;
void setup()
{
  Serial.begin(9600); //for status and debug
  //SPI.begin();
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
