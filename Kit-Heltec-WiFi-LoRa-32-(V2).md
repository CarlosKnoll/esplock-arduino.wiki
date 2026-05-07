Esta página contém características do [kit Heltec WiFi LoRa 32 (V2)](https://heltec.org/project/wifi-lora-32v2/) relevantes para o desenvolvimento deste projeto.

***

# Pinagem

A pinagem geral do kit pode ser consultada na documentação original do fabricante e na wiki do projeto.

<p align="center">
  <img alt="WIFI_LoRa_32_V2Pin-Map_00111" src="https://github.com/user-attachments/assets/41c0117c-f4df-4245-b6ab-074eed3f436a" />
</p>

***

# Características relevantes

<div align="center">

| Característica | Valor usado/considerado |
| -------------- | ----------------------- |
| Microcontrolador | ESP32 |
| Kit | Heltec WiFi LoRa 32 (V2) |
| Flash | 4 MB |
| Cristal | 26 MHz |
| Display | OLED integrado |
| WiFi | Usado em modo Access Point |
| LoRa | Desabilitado no código atual |

</div>

Uma característica relevante para o funcionamento correto do monitoramento serial é a definição correta da freqûencia de monitoramento. Em software, na configuração do arquivo de configurações [platformio.ini](https://github.com/CarlosKnoll/esplock-arduino/blob/main/platformio.ini): `monitor_speed = 115200` deve ser igual ao argumento passado durante a inicialização com `Serial.begin(115200);`

***

# Inicialização em código Arduino

O módulo responsável pela inicialização e manutenção de componentes diretamente atreladas as características físicas do kit é [heltecSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/heltecSetup.cpp).

A inicialização ocorre em:

```cpp
void setupHeltec(){
  SPIFFS.begin(true);
  Heltec.begin(true, false, true);
}
```

Os três parâmetros de `Heltec.begin()` indicam:

<div align="center">

| Parâmetro | Valor | Significado no projeto |
| --------- | ----- | ---------------------- |
| Display | `true` | OLED habilitado |
| LoRa | `false` | LoRa desabilitado |
| Serial | `true` | Serial habilitada |

</div>

O código não usa LoRa, mas aproveita:

* WiFi do ESP32;
* SPI para RFID e SPIFFS;
* OLED integrado para feedback local;
* GPIOs para LED, relés e sinais de wake.

O OLED é importante porque o sistema pode operar sem terminal serial e sem tela externa. Assim, mensagens essenciais aparecem diretamente no dispositivo, como:

* Inicialização do AP;
* IP do Access Point;
* `ESPLOCK`;
* Usuário reconhecido;
* Usuário não cadastrado;
* Aviso para atualizar horário.

A função utilizada para interação com o display OLED é `void printMessage( String string2print )`. Ela limpa o display, ajusta alinhamento e fonte, desenha a string e atualiza a tela. Uma ressalva **importante** é que esta função foi desenvolvida com a biblioteca `Heltec ESP32 Dev-Boards@1.1.2`. A versão explicita é relevante, pois as interações com o display OLED foram reescritas em versões posteriores, tornando esta implementação obsoleta ao utilizar versões mais novas.

<details>
  <summary><strong>Visualizar o código</strong></summary>

```cpp
void printMessage( String string2print ){
  Heltec.display->clear();
  Heltec.display->setTextAlignment(TEXT_ALIGN_LEFT);
  Heltec.display->setFont(ArialMT_Plain_10);
  Heltec.display->drawString(0, 25, string2print);
  Heltec.display->display();
}
```
</details>