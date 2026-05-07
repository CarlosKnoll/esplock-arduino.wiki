Esta página documenta detalhes relevantes sobre o ambiente de desenvolvimento [PlatformIO](https://platformio.org/) utilizando o framework Arduino.

O arquivo central é `platformio.ini`, localizado na raiz do projeto `esplock`.

***

# Instalação e inicialização do projeto

As instruções para a instalação correta da extensão são:

1. Instalar o [Visual Studio Code](https://code.visualstudio.com/Download).
2. Procurar e instalar a extensão.

<p align="center">
<img alt="installation1" src="https://github.com/user-attachments/assets/a1d26a3a-569a-494f-8825-9205e5587cd2" />
</p>

3. Configurar novo projeto corretamente:

<p align="center">
<img alt="installation2" src="https://github.com/user-attachments/assets/75d01f52-52a1-44ef-a6ba-cb66c62ca74d" />
</p>

- Alternativamente, apenas selecionar a pasta do projeto (onde o arquivo `platformio.ini` existe)

<p align="center">
<img alt="installation2a" src="https://github.com/user-attachments/assets/0c92cac3-1e72-41ae-af65-0e37703cdfb2" />
</p>

***

# Arquivo platformio.ini
Todo projeto criado utilizando o PlatformIO gera um arquivo de configurações chamado `platformio.ini`. Para o caso deste projeto, em uma inicialização do zero, o arquivo irá conter:

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```ini
; PlatformIO Project Configuration File
;
;   Build options: build flags, source filter
;   Upload options: custom upload port, speed and extra flags
;   Library options: dependencies, extra library storages
;   Advanced options: extra scripting
;
; Please visit documentation for the other options and examples
; https://docs.platformio.org/page/projectconf.html

[env:heltec_wifi_kit_32]
platform = espressif32
board = heltec_wifi_kit_32
framework = arduino
  ```

</details>
<br>

Este bloco padronizado carrega as várias configurações de projeto, informando ao PlatformIO, neste caso: Que o alvo é um ESP32 da família Heltec WiFi LoRa 32, utilizando o framework Arduino sobre a plataforma Espressif 32.

Para este projeto, o arquivo [platformio.ini](https://github.com/CarlosKnoll/esplock-arduino/blob/main/platformio.ini) contém alguns campos a mais. Na sequência serão detalhados estes campos, porém a [documentação completa](https://docs.platformio.org/en/latest/projectconf/index.html) pode ser acessada para mais informações;

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```ini
; PlatformIO Project Configuration File
;
;   Build options: build flags, source filter
;   Upload options: custom upload port, speed and extra flags
;   Library options: dependencies, extra library storages
;   Advanced options: extra scripting
;
; Please visit documentation for the other options and examples
; https://docs.platformio.org/page/projectconf.html

[env:heltec_wifi_lora_32]
platform = espressif32
board = heltec_wifi_lora_32
framework = arduino
monitor_speed = 115200
monitor_rts = 0
monitor_dtr = 0
board_build.filesystem = spiffs
board_build.partitions = huge_app.csv
build_flags = 
	-D CORE_DEBUG_LEVEL=ARDUHAL_LOG_LEVEL_VERBOSE
lib_deps = 
	https://github.com/me-no-dev/ESPAsyncWebServer.git
	https://github.com/miguelbalboa/rfid
	https://github.com/siara-cc/esp32_arduino_sqlite3_lib
	heltecautomation/Heltec ESP32 Dev-Boards@1.1.2
	https://github.com/ayushsharma82/AsyncElegantOTA
	fbiego/ESP32Time@^2.0.6
	bblanchon/ArduinoJson@^7.4.2

  ```

</details>
<br>

***

## Monitor serial

Em `main.cpp` a serial é inicializada com:

```cpp
Serial.begin(115200);
```

Portanto, o monitor serial também deve usar `115200`. 

```ini
monitor_speed = 115200
monitor_rts = 0
monitor_dtr = 0
```

As flags `monitor_rts` e `monitor_dtr` desabilitam o controle automático dessas linhas, evitando resets ou comportamentos inesperados ao abrir o monitor.

***

## SPIFFS

O projeto usa SPIFFS para armazenar:

* páginas HTML;
* arquivos JavaScript;
* CSS;
* banco `users.db`.

No código, o SPIFFS é inicializado em `setupHeltec()`:

```cpp
SPIFFS.begin(true);
```

Portanto, devemos informar ao PlatformIO que o projeto utiliza SPIFFS.

```ini
board_build.filesystem = spiffs
board_build.partitions = huge_app.csv
```

A flag `board_build.partitions` pode ser utilizada para informar a plataforma o arquivo de partição desejado para o SPIFFS. A partição `huge_app.csv` é usada para permitir uma aplicação maior.

***

## Logs de debug

```ini
build_flags =
    -D CORE_DEBUG_LEVEL=ARDUHAL_LOG_LEVEL_VERBOSE
```

Essa flag aumenta o nível de log do core Arduino/ESP32. Ela ajuda a investigar inicialização, WiFi, SPIFFS e bibliotecas.

***

## Bibliotecas externas

A flag `lib_deps` informa as dependências externas ao PlatformIO.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```ini
  lib_deps = 
	https://github.com/me-no-dev/ESPAsyncWebServer.git
	https://github.com/miguelbalboa/rfid
	https://github.com/siara-cc/esp32_arduino_sqlite3_lib
	heltecautomation/Heltec ESP32 Dev-Boards@1.1.2
	https://github.com/ayushsharma82/AsyncElegantOTA
	fbiego/ESP32Time@^2.0.6
	bblanchon/ArduinoJson@^7.4.2
  ```

</details>
<br>

<div align="center">

| Biblioteca | Papel no código | Onde aparece |
| ---------- | --------------- | ------------ |
| `ESPAsyncWebServer` | Servidor HTTP e WebSocket assíncrono | `webappSetup.cpp`, `serverSetup.cpp` |
| `miguelbalboa/rfid` | Driver do leitor RFID MFRC522 | `rfidSetup.cpp` |
| `esp32_arduino_sqlite3_lib` | SQLite no ESP32 | `sqliteSetup.cpp` |
| `Heltec ESP32 Dev-Boards` | Inicialização do kit e OLED | `heltecSetup.cpp` |
| `AsyncElegantOTA` | Atualização OTA pelo servidor web | `serverSetup.cpp` |
| `ESP32Time` | Relógio interno sem NTP | `heltecSetup.cpp`, `sqliteSetup.cpp` |
| `ArduinoJson` | JSON da API mobile | `webappSetup.cpp` |

</div>

***

# Utilizando o ambiente

Após a criação e configuração do projeto, o painel de comandos do PlatformIO deve ser utilizado para realizar as operações de compilação e upload (salvo operações via OTA).

<p align="center">
<img alt="usage" src="https://github.com/user-attachments/assets/8e96a664-5142-43b8-8af6-efc5b873e51a" />
</p>

Em destaque estão as funcionalidades mais utilizadas.
A execução do projeto pode ser definida nas etapas:

1. O firmware é gravado no ESP32.
2. Os arquivos da pasta `data` são enviados para o SPIFFS.
3. Em execução, o ESP monta o SPIFFS e serve esses arquivos pelo WebServer.


Por isso, depois de alterar qualquer arquivo que é gravado no SPIFFS (HTML, JS, CSS ou `users.db`), é necessário fazer upload também do filesystem, não apenas do firmware.