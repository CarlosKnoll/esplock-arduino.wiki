Esta página documenta a operação do ESP32 como Access Point para o projeto. O código referenciado está em [serverSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/serverSetup.cpp) e [serverSetup.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/serverSetup.h).

O projeto foi estruturado e idealizado para funcionar de forma autônoma, sem depender de uma rede externa. Ao criar sua própria rede, o ESP permite que um celular ou computador:

1. Conecte ao WiFi do dispositivo;
2. Acesse a interface web embarcada;
3. Cadastre usuários;
4. Consulte histórico;
5. Faça leitura manual de TAG;
6. Atualize o relógio interno.

`setupAP()` é chamado dentro de `initializeModules(0)`, ou seja, apenas na inicialização completa. Quando o dispositivo acorda apenas para processar um acesso com `initializeModules(1)`, o AP não é inicializado. Essa decisão evita subir rede e servidor em um fluxo que deveria ser rápido e econômico.

A rede local é onde o WebServer e o WebSocket atendem os clientes.


# Configurações principais

Em `serverSetup.h`:

```cpp
#define SSID "ESP32-Access-Point"
#define PASSWORD "12345678"
```

Em `serverSetup.cpp`:

```cpp
IPAddress Ip(192, 168, 4, 1);
IPAddress NMask(255, 255, 255, 0);
```

O ESP cria uma rede própria com IP fixo `192.168.4.1`.

***

# Inicialização do AP

A função `setupAP()` executa:

1. Atualiza no OLED o status do processo de configuração do AP;
2. Coloca o WiFi em modo `WIFI_AP`;
3. Inicia o AP com SSID e senha;
4. Configura IP e máscara;
5. Lê o IP final e exibe a mensagem de sucesso no OLED.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
void setupAP(){  
    String string2print = "Setting AP (Access Point)…";
    printMessage(string2print);
    
    // Remove the password parameter, if you want the AP (Access Point) to be open
    WiFi.mode(WIFI_AP);
    WiFi.softAP(SSID, PASSWORD);
    delay(100);

    WiFi.softAPConfig(Ip, Ip, NMask);

    IPAddress IP = WiFi.softAPIP();

    String ip = IP.toString();
    ipMsg = "Success! " + ip;
    printIP();
}
  ```

</details>
<br>

***

# mDNS

`setupDNS()` inicializa:

```cpp
MDNS.begin("esplock");
MDNS.addService("http", "tcp", 80);
```

Com isso, em ambientes compatíveis, a interface pode ser acessada por:

```text
http://esplock.local
```

Além do IP:

```text
http://192.168.4.1
```

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
void setupDNS(){
    if (!MDNS.begin("esplock")) {
        while (1) {
            delay(500);
        }
    }
    MDNS.addService("http", "tcp", 80);
}
  ```

</details>
<br>