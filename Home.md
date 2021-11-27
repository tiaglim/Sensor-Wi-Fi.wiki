### Código MQTT

#include <ESP8266WiFi.h> // Placa do Microcontrolador ESP8266
#include <PubSubClient.h>  // Biblioteca do Publicador / Subscrito 
#include <Adafruit_Sensor.h> // Biblioteca do Sensor 
#include <DHT.h>
#include <DHT_U.h>
#include <Servo.h>

// Sensor de Temperatura e Umidade 

#define DHTPIN 5 
#define DHTTYPE DHT11 
DHT_Unified dht(DHTPIN, DHTTYPE);
uint32_t delayMS;


// Atuador ServoMotor SG92R 
#define SERVO 0

Servo myservo;
  
// Mensagem do Buffer
#define MSG_BUFFER_SIZE  (50)

const char* ssid = "Familia_Lima";
const char* password = "Deusefiel2021";
const char* mqtt_server = "broker.mqtt-dashboard.com";

WiFiClient espClient;
PubSubClient client(espClient);
unsigned long lastMsg = 0;
char msg[MSG_BUFFER_SIZE];
int value = 0;
 

void setup() {


  dht.begin();
  Serial.println(F("Sensor DHT11"));
  sensor_t sensor;
  

  dht.temperature().getSensor(&sensor);
  Serial.println(F("Temperatura"));
  Serial.print  (F("Sensor: ")); Serial.println(sensor.name);
  Serial.print  (F("Valor máximo: ")); Serial.print(sensor.max_value); Serial.println(F("°C")); 
  Serial.print  (F("Valor mínimo: ")); Serial.print(sensor.min_value); Serial.println(F("°C")); 
  Serial.print  (F("Resolução: ")); Serial.print(sensor.resolution); Serial.println(F("°C"));    
  Serial.println(F("------------------------------------"));

 
// -----------------Sensor de Umidade ---------------------------
  dht.humidity().getSensor(&sensor);

  Serial.println(F("Umidade")); 
  Serial.print  (F("Sensor: ")); Serial.println(sensor.name); 
  Serial.print  (F("Valor máximo: ")); Serial.print(sensor.max_value); Serial.println(F("%")); 
  Serial.print  (F("Valor mínimo: ")); Serial.print(sensor.min_value); Serial.println(F("%"));
  Serial.print  (F("Resolução: ")); Serial.print(sensor.resolution); Serial.println(F("%"));
  Serial.println(F("------------------------------------"));
  
  delayMS = sensor.min_delay / 1000;        

  myservo.attach(SERVO); 
  
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}


void setup_wifi() {

  delay(10);
  Serial.println("");
  Serial.print("Conectando com: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  randomSeed(micros());

  Serial.println("");
  Serial.println("WI-FI CONECTADO! ");
  Serial.println("Endereço IP: ");
  Serial.println(WiFi.localIP());
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Mensagem Recebida!  [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();

  Serial.println("");
  if ((char)payload[0] == 'A') {
    myservo.write(0);
    snprintf (msg, MSG_BUFFER_SIZE, "Porta Fechada!"); 
    Serial.print("Publica mensagem: ");
    Serial.println(msg);
    client.publish("Sala/publish", msg);   
  }
  Serial.println("");
  if ((char)payload[0] == 'a') {
    myservo.write(180);
    snprintf (msg, MSG_BUFFER_SIZE, " Aberta!"); 
    Serial.print("Publica mensagem: ");
    Serial.println(msg);
    client.publish("Sala/publish", msg); 
  }

}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Aguardando Coenxão MQTT...");
    String clientId = "ESP8266Client-";
    clientId += String(random(0xffff), HEX);
    if (client.connect(clientId.c_str())) {
      Serial.println("Conectado");
      client.subscribe("Sala/subscribe");
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" Tente novamente em 5 segundos");
      delay(5000);
    }
  }
}

void loop() {
  
  delay(delayMS); 
  sensors_event_t event;
  dht.temperature().getEvent(&event);
  if (isnan(event.temperature)) {
    Serial.println(F("Erro na leitura da temperatura!"));
  }
  else {
    Serial.print(F("Temperatura: "));
    Serial.print(event.temperature);
    Serial.println(F("°C"));
    sprintf(msg,"%f",event.temperature);
    client.publish("Sala/publish", msg);
  }
  dht.humidity().getEvent(&event);
  if (isnan(event.relative_humidity)) {
    Serial.println(F("Erro na leitura da umidade!"));
  }
  else {
    Serial.print(F("Umidade: "));
    Serial.print(event.relative_humidity);
    Serial.println(F("%"));
    sprintf(msg,"%f",event.relative_humidity);
    client.publish("Sala/publish", msg);
  }

  
  if (!client.connected()) {
    reconnect();
  }
  client.loop(); 

  if (!client.connected()) {
    reconnect();
  }
  client.loop();

}

### Código Via Display-OLED

#include <SSD1306.h>
#include "DHT.h"

 
SSD1306 display(0x3c,5, 4);
DHT dht(D5, DHT11);
 
float t; //Temperatura
float h; // Umidade
 
void setup() {
 dht.begin();
 
 display.init();
 display.clear();
}
 
void loop() {
 h = dht.readHumidity();
 t = dht.readTemperature();
 
 display.clear();
 display.drawRect(8, 8, 119, 53);
 display.setFont(ArialMT_Plain_16);
 display.drawString(12, 14, (String)t+" °C /Temp");
 display.drawString(12, 35, (String)h+" % /Umid");
 display.flipScreenVertically();
 display.display();
 
 delay(50);
}

### Código VIA WI-FI (IP)

#include<ESP8266WiFi.h> //Biblioteca para funcionamento do WiFi do ESPESP8266 
#include<ESP8266WebServer.h> //Biblioteca para o ESP8266 funcionar como servidor
#include <DHT.h> //Biblioteca para funcionamento do sensor de temperatura e umidade DHT11

const char* ssid = "Familia_Lima";  // Rede Wi-Fi
const char* password = "Deusefiel2021";  //Senha da Rede Wi-Fi

ESP8266WebServer server(80); 

#define DHTPIN D5 
#define DHTTYPE DHT11 

DHT dht(DHTPIN, DHTTYPE); //Inicializando o objeto dht do tipo DHT passando como parâmetro o pino (DHTPIN) e o tipo do sensor (DHTTYPE)

float temperatura; //variável para armazenar a temperatura
float umidade; //Variável para armazenar a umidade

void setup() {
  Serial.begin(115200); //Inicializa a comunicação serial
  delay(50); // ?Intervalo para aguardar a estabilização do sistema
  dht.begin(); //Inicializa o sensor DHT11

  Serial.println("Conectando a Rede: "); //Imprime na serial a mensagem
  Serial.println(ssid); //Imprime na serial o nome da Rede Wi-Fi

  WiFi.begin(ssid, password); //Inicialização da comunicação Wi-Fi

  //Verificação da conexão
  while (WiFi.status() != WL_CONNECTED) { //Enquanto estiver aguardando status da conexão
    delay(1000);
    Serial.print("."); //Imprime pontos
  }
  Serial.println("");
  Serial.println("WiFi Conectado");
  Serial.print("IP: ");
  Serial.println(WiFi.localIP()); //Função para exibir o IP da ESP

  server.on("/", handle_OnConnect); //Servidor recebe uma solicitação HTTP - chama a função handle_OnConnect
  server.onNotFound(handle_NotFound); //Servidor recebe uma solicitação HTTP não especificada - chama a função handle_NotFound

  server.begin(); //Inicializa o servidor
  Serial.println("Servidor HTTP inicializado");

}

void loop() {
  server.handleClient(); //Chama o método handleClient()
}

void handle_OnConnect() {
  temperatura = dht.readTemperature();  //Realiza a leitura da temperatura
  umidade = dht.readHumidity(); //Realiza a leitura da umidade
  Serial.print("Temperatura: ");
  Serial.print(temperatura); //Imprime no monitor serial o valor da temperatura lida
  Serial.println(" ºC");
  Serial.print("Umidade: ");
  Serial.print(umidade); //Imprime no monitor serial o valor da umidade lida
  Serial.println(" %");
  server.send(200, "text/html", EnvioHTML(temperatura, umidade)); //Envia as informações usando o código 200, especifica o conteúdo como "text/html" e chama a função EnvioHTML

}

void handle_NotFound() { //Função para lidar com o erro 404
  server.send(404, "text/plain", "Não encontrado"); //Envia o código 404, especifica o conteúdo como "text/pain" e envia a mensagem "Não encontrado"

}

String EnvioHTML(float Temperaturastat, float Umidadestat) { //Exibindo a página da web em HTML
  String ptr = "<!DOCTYPE html> <html>\n"; //Indica o envio do código HTML
  ptr += "<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0, user-scalable=no\">\n"; //Torna a página da Web responsiva em qualquer navegador Web
  ptr += "<meta http-equiv='refresh' content='2'>";//Atualizar browser a cada 2 segundos
  ptr += "<link href=\"https://fonts.googleapis.com/css?family=Open+Sans:300,400,600\" rel=\"stylesheet\">\n";
  ptr += "<title>Monitor de Temperatura e Umidade</title>\n"; //Define o título da página

  //Configurações de fonte do título e do corpo do texto da página web
  ptr += "<style>html { font-family: 'Open Sans', sans-serif; display: block; margin: 0px auto; text-align: center;color: #000000;}\n";
  ptr += "body{margin-top: 50px;}\n";
  ptr += "h1 {margin: 50px auto 30px;}\n";
  ptr += "h2 {margin: 40px auto 20px;}\n";
  ptr += "p {font-size: 24px;color = 'Red' ;margin-bottom: 10px;}\n";
  ptr += "</style>\n";
  ptr += "</head>\n";
  ptr += "<body>\n";
  ptr += "<h1>Monitor de Temperatura e Umidade</h1>\n";
  ptr += "<h2>Objetos Inteligentes Conectados - Placa Esp8266</h2>\n";
  ptr += "<p><b>Temperatura Local: </b>";
  ptr += (float)Temperaturastat;
  ptr += " Graus </p>";
  ptr += "<p><b>Umidade do Ar: </b>";
  ptr += (float)Umidadestat;
  ptr += " %</p>";
  ptr += " <img src = 'https://http2.mlstatic.com/D_NQ_NP_603686-MLB31190498659_062019-O.jpg'></img>";
  ptr += " </br>";;
  ptr += "<p><b>Desenvolvido por Tiago Lima</b>";
  ptr += "</div>\n";
  ptr += "</body>\n";
  ptr += "</html>\n";
  return ptr;

}


#Projeto de Autoria Própria

