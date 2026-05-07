Esta página documenta o uso de Deep Sleep no projeto.

O código responsável está em [sleepSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/sleepSetup.cpp), [sleepSetup.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/sleepSetup.h) e no fluxo de decisão em [main.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/main.cpp).

O Deep Sleep reduz o consumo do ESP32 quando o sistema não precisa permanecer com módulos como WiFi, servidor e interface web ativos.

No projeto atual, o Deep Sleep é usado principalmente para:

* Voltar a dormir quando o wake periódico não encontra cartão;
* Retornar ao sono após um acesso processado em modo reduzido;
* Permitir que a interface web solicite `deepSleep`.


O Deep Sleep está integrado ao fluxo de boot:

1. ESP acorda.
2. Inicializa Serial e RFID.
3. Verifica causa do wake.
4. Se acordou por timer, procura condição para permanecer ligado.
5. Sem cartão e sem sinal de GPIO 13 baixo, volta a dormir.
6. Com cartão, inicializa o mínimo, processa acesso e volta a dormir.
7. Em boot normal, inicializa tudo e fica acordado.

Essa arquitetura tenta equilibrar disponibilidade e consumo: A interface completa só sobe quando necessária.
Além disso, a página inicial pode enviar:

```text
deepSleep
```

O handler WebSocket chama `sleepSetup()`. Esse caminho permite mandar o dispositivo dormir pela interface web. Esta funcionalidade, junto da GPIO 13, permitem controle manual sobre o estado de inicialização do sistema, alternando entre inicialização reduzida e completa e entre estados de wake permanente ou Deep Sleep temporizado.

***

# Função `sleepSetup()`

```cpp
void sleepSetup() {
    rtc_gpio_deinit(BUTTON_PIN);
    rtc_gpio_pullup_en(BUTTON_PIN);
    rtc_gpio_pulldown_dis(BUTTON_PIN);
    esp_sleep_enable_timer_wakeup(1000);
    delay(100);
    digitalWrite(wakeMonitor, LOW);
    esp_deep_sleep_start();
}
```

***

# GPIO 13

Em `sleepSetup.h`:

```cpp
#define BUTTON_PIN GPIO_NUM_13
```

Antes de dormir, o código prepara esse GPIO com pull-up:

```cpp
rtc_gpio_deinit(BUTTON_PIN);
rtc_gpio_pullup_en(BUTTON_PIN);
rtc_gpio_pulldown_dis(BUTTON_PIN);
```

No wake por timer, `setup()` verifica:

```cpp
if (digitalRead(GPIO_NUM_13) == LOW)
```

Se estiver baixo, o firmware permanece acordado e faz inicialização completa.

***

# Wake por timer

O wake é configurado com:

```cpp
esp_sleep_enable_timer_wakeup(1000);
```

O valor é em microssegundos. Portanto, `1000` corresponde a 1 ms.

***

# `wakeMonitor`

`wakeMonitor` é definido em `main.h`:

```cpp
#define wakeMonitor 12
```

No boot:

```cpp
digitalWrite(wakeMonitor, HIGH);
```

Antes do Deep Sleep:

```cpp
digitalWrite(wakeMonitor, LOW);
```

Esse pino funciona como sinal auxiliar para indicar estado acordado/dormindo ou interagir com circuito externo do protótipo.

***

# Relação com `stayAwake`

`stayAwake` controla o comportamento depois de um acesso.

Em wake por timer:

```cpp
stayAwake = false;
```

Se o ESP acordou apenas para processar uma TAG e não deve manter a interface ligada, `dbAccessCheck()` termina chamando `postAccess()`.

`postAccess()` faz:

```cpp
if (stayAwake == false){
    sleepSetup();
}
else{
    msgEspLock1();
}
```

Assim, depois de um acesso em modo reduzido, o ESP volta a dormir.