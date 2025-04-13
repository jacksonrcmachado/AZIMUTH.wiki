> [Voltar para página anterior](https://github.com/jacksonrcmachado/AZIMUTH/wiki)

## Informações da Placa

Esta documentação descreve as ligações entre o ESP32, o módulo GPS Neo-6M e o display LCD 16x2 I2C. Inclui os pinos utilizados, a configuração correta e um link para um scanner I2C para identificar o endereço do display.

### Ligações do Módulo GPS com ESP32

| Módulo GPS Neo-6M | ESP32        |
|  ---------------- | ------------ |
| VCC               | 3.3V ou 5V   |
| GND               | GND          |
| TX                | GPIO 16 (RX) |
| RX                | GPIO 17 (TX) |

### Ligações do Display LCD com ESP32

| Display LCD 16x2 I2C | ESP32         |
|  ------------------- | ------------- |
| VCC                  | 5V            | 
| GND                  | GND           |
| SDA                  | GPIO 21 (SDA) |
| SCL                  | GPIO 22 (SCL) |

## Scanner I2C para Encontrar o Endereço do LCD

Para identificar o endereço do display LCD no barramento I2C, utilize o seguinte link: 

[https://randomnerdtutorials.com/esp32-i2c-scanner-arduino/](https://randomnerdtutorials.com/esp32-i2c-scanner-arduino/)

## Código

```cpp

#include <TinyGPS.h>
#include <HardwareSerial.h>

// Configuração do GPS
static const int RXPin = 16, TXPin = 17;
static const uint32_t GPSBaud = 9600;
TinyGPS gps;
HardwareSerial gpsSerial(2);

void setup() {
    Serial.begin(115200);  // Inicializa a comunicação serial com o monitor
    Serial.println("Iniciando GPS...");  // Mensagem para verificar se o monitor serial está funcionando
    gpsSerial.begin(GPSBaud, SERIAL_8N1, RXPin, TXPin);  // Configura a comunicação serial com o GPS
}

void loop() {
    Serial.println("Teste");  // Mensagem de teste para verificar a comunicação serial

    // Verifica se há dados disponíveis do GPS
    while (gpsSerial.available()) {
        char c = gpsSerial.read();
        if (gps.encode(c)) {  // Processa os dados do GPS
            float latitude, longitude;
            gps.f_get_position(&latitude, &longitude);  // Obtém a posição

            // Imprime a latitude e longitude no monitor serial
            Serial.print("Latitude: ");
            Serial.print(latitude, 6);
            Serial.print(" | Longitude: ");
            Serial.println(longitude, 6);
        }
    }
    delay(2000);  // Atraso de 1 segundo antes da próxima leitura
}

```

<br>

> [Voltar para página anterior](https://github.com/jacksonrcmachado/AZIMUTH/wiki)

