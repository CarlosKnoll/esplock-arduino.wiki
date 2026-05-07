Esta página documenta as saídas físicas e feedbacks locais do ESPLock.

As principais definições estão em [main.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/main.h), [webappSetup.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/webappSetup.h), [heltecSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/heltecSetup.cpp) e [sqliteSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/sqliteSetup.cpp).

O acionamento da porta está ligado à regra de banco, não diretamente à leitura RFID.

Fluxo:

1. RFID lê TAG.
2. `dbAccessCheck(tag)` verifica se existe usuário.
3. Se existir, registra o acesso.
4. Relés são acionados.
5. `postAccess()` decide se volta para Deep Sleep ou mostra `ESPLOCK`.

Essa decisão é para que a porta  seja liberada apenas depois da validação das credenciais no banco.

***

# Pinos

<div align="center">

| Sinal | GPIO | Definição | Função |
| ----- | ---- | --------- | ------ |
| LED | 25 | `#define led 25` | Indica leitura/estado durante RFID |
| Relé 1 | 14 | `#define relay1 14` | Primeira etapa de acionamento |
| Relé 2 | 27 | `#define relay2 27` | Segunda etapa de acionamento |
| Wake monitor | 12 | `#define wakeMonitor 12` | Sinal auxiliar ligado/desligado no wake/sleep |
| Botão Wake | 13 | `#define BUTTON_PIN GPIO_NUM_13` | Pino para interação manual com o sistema |

</div>

***

# Configuração

Em `initializeModules()`, o firmware configura:

```cpp
pinMode(led, OUTPUT);
pinMode(relay1, OUTPUT);
pinMode(relay2, OUTPUT);
```

Em `setup()`, configura:

```cpp
pinMode(wakeMonitor, OUTPUT);
digitalWrite(wakeMonitor, HIGH);
```

Em `sleepSetup()`, antes de dormir:

```cpp
digitalWrite(wakeMonitor, LOW);
```

***

# LED

Durante a leitura RFID:

* quando não há cartão, o LED é desligado;
* quando há cartão, o LED é ligado.

Isso é determinado em `checkCard()` e `newCard()`.

O LED funciona como feedback local simples de presença/leitura de TAG.

***

# Relés

O acionamento acontece em `dbAccessCheck()`, apenas quando a TAG é reconhecida.

Sequência atual:

```cpp
digitalWrite(relay1, HIGH);
delay(2500);
digitalWrite(relay2, HIGH);
delay(500);
digitalWrite(relay1, LOW);
digitalWrite(relay2, LOW);
```

Os delays são arbitrários e simulam:

* Tempo de atuação de step-up;
* Tempo de atuação da fechadura.

***

# OLED

O OLED é usado por `printMessage()` para exibir:

* `ESPLOCK`;
* IP do Access Point;
* Usuário reconhecido;
* Usuário não cadastrado;
* Aviso para atualizar horário;
* Mensagens de inicialização.

As mensagens são chamadas por vários módulos, especialmente RFID, SQLite, servidor e inicialização.
