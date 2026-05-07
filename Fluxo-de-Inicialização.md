Esta página explica o fluxo de inicialização do firmware, concentrado em [main.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/main.cpp).

O ponto central é a função `setup()`, que ao fazer uma leitura rápida decide se o ESP deve iniciar todo o sistema, ou voltar ao Deep Sleep.

***

# Decisões e detalhes

## Dois níveis de inicialização
Essa escolha se deve ao objetivo de economia de energia: A inicialização completa conta com rede, servidor, páginas, WebSocket, mDNS e OTA. Isso é necessário para operação administrativa e interação via navegador, mas não para processar uma tentativa de acesso por RFID. A inicialização reduzida evita subir serviços desnecessários quando o dispositivo acorda.

***

## Como o código funciona

O boot não é apenas uma sequência fixa. Ele é uma decisão de modo de operação:

<div align="center">

| Situação | Ação |
| -------- | ---- |
| Boot desconhecido | Inicialização completa |
| Wake por timer com GPIO 13 baixo | Inicialização completa |
| Wake por timer sem cartão | Volta para Deep Sleep |
| Wake por timer com cartão | Inicialização reduzida, processa acesso |

</div>

### Variáveis principais

<div align="center">

| Variável | Função |
| -------- | ------ |
| `wakeup_reason` | Guarda a causa do boot/wake retornada por `esp_sleep_get_wakeup_cause()` |
| `moduleControl` | Define se o ESP deve inicializar todos os módulos ou retornar ao Deep Sleep |
| `stayAwake` | Define se o ESP deve permanecer ligado após um acesso |

</div>

***

# Fluxo geral
A função `setup()` foi implementada com a seguinte sequência de operações:

1. Configura `wakeMonitor` como saída e coloca o pino em nível alto.
2. Inicia a serial em `115200`.
3. Inicializa o RFID com `setupRFID()`.
4. Faz uma checagem inicial de cartão com `checkForCard()`.
5. Lê a causa de wake.
6. Decide o caminho de inicialização.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
  void setup(void){
    pinMode(wakeMonitor, OUTPUT);
    digitalWrite(wakeMonitor, HIGH);
    
    Serial.begin(115200);
    
    setupRFID();
    bool cardDetected = checkForCard();

    switch (wakeup_reason) {
        case ESP_SLEEP_WAKEUP_TIMER: {...}
        default: {...}
    }
}
  ```

</details>
<br>

O RFID é inicializado antes dos demais módulos porque a decisão de permanecer acordado pode depender da presença de um cartão.

***

## Wake por timer

Quando `wakeup_reason == ESP_SLEEP_WAKEUP_TIMER`, o código assume que o ESP acordou para verificar se existe alguma interação.

Sua ordem de oprações então se torna:

* `stayAwake` começa como `false`;
* O firmware verifica o GPIO 13;
* Se GPIO 13 estiver em nível baixo, caracteriza-se uma interação manual com o sistema e então inicializa todos os módulos com `initializeModules(0)`;
* Caso contrário, se nenhum cartão foi detectado, chama `sleepSetup()` e volta ao Deep Sleep;
* Se um cartão for detectado, inicializa apenas o necessário para checar credenciais e, possivelmente, registrar o acesso com `initializeModules(1)` e `access()`.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    case ESP_SLEEP_WAKEUP_TIMER:
        stayAwake = false;
        if (digitalRead(GPIO_NUM_13) == LOW) {
            stayAwake = true;
            initializeModules(0);
            delay(10);
            break;
        } else {
            if (!cardDetected) {
                sleepSetup();
                break;
            } else {
                initializeModules(1);
                access();
            break;
        }
  ```

</details>
<br>

***

## Reboot wake desconhecido

No caso `default`, o firmware trata qualquer wake não causado por timer da mesma maneira:

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    default:
        stayAwake = true;
        initializeModules(0);
        printMessage("ESPLOCK reiniciado.\n Atualize o horario.");
        break;
  ```

</details>
<br>

Esta implementação responde a qualquer problema que possa ocorrer com o sistema, causando um reboot, e também a atualizações de firmware cabeadas ou via OTA. É executado o mesmo caminho completo: AP, webserver, WebSocket, DNS, banco, OLED e demais recursos são inicializados.

A mensagem no OLED alerta que o horário deve ser atualizado, visto que o horário é mantido internamente com `ESP32Time`, que é perdido em reboots, e não há sincronização automática por NTP para manter o sistema com escopo local.

***

## Inicialização dos módulos 

A função `initializeModules()` recebe um valor `int` nomeado `moduleControl`, que determina quais módulos serão inicializados e o funcionamento posterior do sistema.

Para `moduleControl == 0`, entende-se que o sistema deve ficar acordado e oferecer a interface web. Portanto, é realizada a inicialização de todos os módulos:

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    if (moduleControl == 0){
        setupHeltec();
        setupAP();
        setupOTAasync();
        setupWebPages();
        initWebSocket();
        beginServer();
        setupDNS();
        beginDB();
    }
  ```

</details>
<br>

Já para `moduleControl != 0`, entende-se que o ESP acordou para verificação de atividade e, possivelmente, verificação de credenciais e registro de acesso. Portanto a inicialização é reduzida a:

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    else {
        setupHeltec();
        beginDB();
    }
  ```

</details>
<br>

*** 

## Configuração de saídas

Após a decisão dos módulos a serem iniciados, `initializeModules()` configura:

* `led` como saída;
* `relay1` como saída;
* `relay2` como saída.

E finalmente chama `msgEspLock1()` para exibir `ESPLOCK` no OLED.