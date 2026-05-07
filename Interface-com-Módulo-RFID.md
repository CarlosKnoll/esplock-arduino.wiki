Esta página documenta a interface com o módulo RFID RC522/MFRC522 na versão Arduino do ESPLock.

<p align="center">
  <img width="490" height="270" alt="RC522-RFID-CARD-READERS-Pinout" src="https://github.com/user-attachments/assets/9ab00947-3e40-4a70-90d1-8414c671de77" />
</p>

O código responsável está em [rfidSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/rfidSetup.cpp) e [rfidSetup.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/rfidSetup.h).

O módulo RFID não decide se um acesso é permitido. Ele apenas:

* Inicializa o hardware;
* Detecta cartões;
* Transforma UID em string;
* Chama funções do banco para validar e/ou registrar.

A regra de credenciamento fica em [sqliteSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/sqliteSetup.cpp), especialmente em `dbCheck()` e `dbAccessCheck()`.

Essa divisão mantém o módulo RFID focado no hardware, embora ainda exista acoplamento direto com banco, OLED e WebSocket.

***

# Conexão física

<div align="center">

| Kit Heltec WiFi LoRa 32 V2 | GPIO 5 | GPIO 18 | GPIO 23 | GPIO 19 | GPIO 22 | GND | 3.3V |
| -------------------------- | ------ | ------- | ------- | ------- | ------- | --- | ---- |
| Módulo RC522/MFRC522 | SDA | SCK | MOSI | MISO | RST | GND | 3.3V |

</div>

<p align="center">
  <img width="480" height="270" alt="diagrama-arduino" src="https://github.com/user-attachments/assets/e900f377-61c2-495b-a308-4216ade94669" />
</p>

***

# Constantes de pino

As constantes ficam em `rfidSetup.h`:

```cpp
#define RFID_SDA 5
#define RFID_SCK 18
#define RFID_MOSI 23
#define RFID_MISO 19
#define RFID_RST 22
```

O objeto global do leitor é:

```cpp
MFRC522 mfrc522(RFID_SDA, RFID_RST);
```

***

# Inicialização

`setupRFID()` executa:

```cpp
SPI.begin(RFID_SCK, RFID_MISO, RFID_MOSI);
mfrc522.PCD_Init();
mfrc522.PCD_DumpVersionToSerial();
```

O SPI é inicializado com os pinos definidos pelo projeto. Em seguida, o MFRC522 é inicializado e sua versão é impressa na serial, o que serve como feedback sobre a conexão e reconhecimento do leitor físico.

***

# Leitura e formato da TAG

A função `printHex()` percorre os bytes do UID e monta uma string hexadecimal em maiúsculas.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
void printHex(byte *buffer, byte bufferSize) {
    for (byte i = 0; i < bufferSize; i++) {
        id.concat(String(buffer[i] < 0x10 ? " 0" : ""));
        id.concat(String(buffer[i], HEX));
        id.toUpperCase();
    }
}
  ```

</details>
<br>

O formato final é semelhante a:

```text
BD5777F0
```

Essa string é o identificador usado pelo restante do sistema nas funcionalidades de:

* Cadastro de usuário;
* Verificação no banco;
* Histórico de acesso;
* Mensagens WebSocket.

***

# Funções principais

<div align="center">

| Função | Papel |
| ------ | ----- |
| `setupRFID()` | Inicializa SPI e MFRC522 |
| `checkForCard()` | Verifica rapidamente se há cartão no boot/wake |
| `newCard()` | Tenta ler uma TAG e retorna o UID ou string vazia |
| `access()` | Lê TAG, valida horário e consulta o banco |
| `updateStatus()` | Alterna modo de leitura para cadastro |
| `checkCard()` | Fluxo antigo/auxiliar de leitura e validação |

</div>

***

# Fluxo de novo usuário

1. A página de cadastro envia `readRFID`.
2. O firmware chama `updateStatus()`, alternando `newUserTag`.
3. No `loop()`, como `newUserTag == 1`, o código chama `newCard()`.
4. Quando uma TAG é lida, o firmware envia `newUserId=TAG`.
5. O JavaScript preenche o campo de TAG no formulário.
6. O usuário envia `addUser:User=NOME;ID=TAG`.

Essa separação permite que o usuário cancele a leitura antes de uma TAG aparecer, de tal modo que o firmware não fica estagnado esperando a conclusão da operação.

***

# Fluxo de acesso

No modo normal, o loop chama `access()`.

`access()`:

1. Lê a data atual do RTC;
2. Recusa operação se a data ainda estiver em `01/01/70`;
3. Tenta ler uma TAG com `newCard()`;
4. Chama `dbAccessCheck(tag)`;
5. Retorna `FALSE`, `NOME;TAG` ou string vazia.

Se o acesso for válido, o banco registra o evento e os relés são acionados.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
String access(){
    String date = rtc.getTime("%m/%d/%y");
    String tag = newCard();
    if (date == "01/01/70"){
        printMessage("ESPLOCK\n Atualize o horario.");
        return "";
    }
    else{
        if (tag != ""){
            return dbAccessCheck(tag);
        }
        else {
            printMessage("ESPLOCK");
            return "";
        }
    }
}
  ```

</details>
<br>

***

# Código de interrupção desabilitado

Existe um bloco comentado em `setupRFID()` para habilitar IRQ do MFRC522:

```cpp
// mfrc522.PCD_WriteRegister(...)
// pinMode(RFID_IRQ, INPUT_PULLUP);
// attachInterrupt(...)
// esp_sleep_enable_ext0_wakeup(...)
```

Também existe `#define RFID_IRQ 2` comentado no cabeçalho.

Este bloco permanece apenas para documentação. Não utiliza-se sinais de  interrupção IRQ, pois o módulo RFID utilizado necessita de uma comunicação SPI ativa para poder gerar os sinais de interrupção, o que não é possível em estado de Deep Sleep, tornando o wake por IRQ inviável na implementação atual.


