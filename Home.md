Esta wiki tem como propósito a documentação do projeto e a experiência com o framework Arduino, relatando problemas e soluções encontradas durante o desenvolvimento, bem como detalhes relevantes.

***

# Sobre o kit de desenvolvimento

Na página a seguir se encontram detalhes sobre o kit utilizado durante o desenvolvimento do projeto.

* [Heltec WiFi LoRa 32 (V2)](Kit-Heltec-WiFi-LoRa-32-(V2))

***

# Sobre a plataforma de desenvolvimento

Esta versão do projeto utiliza o Framework Arduino, através da extensão PlatformIO do software Visual Studio Code.

* [PlatformIO](https://github.com/CarlosKnoll/esplock-arduino/wiki/PlatformIO)
  * [Instalação](https://github.com/CarlosKnoll/esplock-arduino/wiki/PlatformIO#instala%C3%A7%C3%A3o-e-inicializa%C3%A7%C3%A3o-do-projeto)
  * [Configurações (`platformio.ini`)](https://github.com/CarlosKnoll/esplock-arduino/wiki/PlatformIO#arquivo-platformioini)
  * [Utilização](https://github.com/CarlosKnoll/esplock-arduino/wiki/PlatformIO#utilizando-o-ambiente)

***

# Principais funcionalidades do projeto

<div align="center">

| Funcionalidade | Referência na wiki |
| -------------- | ------------------ |
| Operação como Access Point | [ESP como Access Point](ESP-como-Access-Point) |
| Webserver embarcado | [Webserver](Webserver) |
| Comunicação por WebSockets | [Websockets](Websockets) |
| Interface web embarcada | [Interface Web](Interface-Web) |
| Módulo RFID RC522 | [Interface com Módulo RFID](Interface-com-Módulo-RFID) |
| Banco de dados interno SQLite | [Banco de dados SQLite3](Banco-de-dados-SQLite3) |
| Acionamento de LED, relés e OLED | [Acionamento e Saídas](Acionamento-e-Saídas) |
| Deep Sleep e economia de energia | [Deep Sleep](Deep-Sleep) |
| API HTTP para aplicação mobile | [API Mobile](API-Mobile) |

</div>

***
# Organização do código

O firmware foi dividido em módulos por responsabilidade. A página abaixo explica a estrutura de diretórios, os arquivos `.cpp` e `.h`, e como os módulos se conectam.

* [Organização do Código](Organização-do-Código)
* [Fluxo de Inicialização](Fluxo-de-Inicialização)
* [Loop Principal](Loop-Principal)

***

# Componentes do projeto

O arquivo `platformio.ini` declara as principais dependências e suas respectivas versões (se relevante) utilizadas no projeto:

<div align="center">

| Componente | Uso no projeto |
| ---------- | -------------- |
| `ESPAsyncWebServer` | Webserver assíncrono e WebSocket |
| `miguelbalboa/rfid` | Comunicação com o leitor RFID MFRC522/RC522 |
| `esp32_arduino_sqlite3_lib` | Acesso ao banco SQLite no SPIFFS |
| `Heltec ESP32 Dev-Boards@1.1.2` | Inicialização do kit Heltec e display OLED |
| `AsyncElegantOTA` | Atualização OTA pelo servidor web |
| `ESP32Time` | Relógio interno usado nos registros de acesso |
| `ArduinoJson` | Parse e resposta JSON da API mobile |

</div>

***

# [Referências](Referências)
* [Visual Studio Code](https://code.visualstudio.com/Download)
* [PlatformIO](https://platformio.org/)
* [Documentação - platformio.ini](https://docs.platformio.org/en/latest/projectconf/index.html)
