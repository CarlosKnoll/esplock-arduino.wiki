Esta página explica a organização do código. O projeto usa uma separação simples por responsabilidade: Cada módulo possui um arquivo `.cpp` em `src` e, um cabeçalho `.h` correspondente em `include`.

***

# Estrutura geral

<div align="center">

| Diretório | Conteúdo | Função |
| --------- | -------- | ------ |
| `src` | Arquivos C++ do firmware | Implementação dos módulos |
| `include` | Cabeçalhos do firmware | Constantes, globais e protótipos |
| `data` | HTML, CSS, JS e `users.db` | Conteúdo enviado para SPIFFS |

</div>

O firmware segue uma sequência de operações:

1. `setup()` prepara o mínimo para decidir o fluxo.
2. `initializeModules()` inicializa o conjunto de módulos adequado.
3. O servidor passa a servir a interface web.
4. A interface web se comunica por WebSocketn acionando funções de RFID, SQLite, RTC e/ou Deep Sleep quando necessário. Leituras RFID feitas no loop também podem gerar mensagens WebSocket para atualizar clientes conectados.

Essa organização é intencional, para que o ESP funcione como um sistema independente: rede, interface, banco e hardware operam localmente, no próprio dispositivo.

***

# Módulos principais

<div align="center">

| Módulo | Arquivos | Responsabilidade |
| ------ | -------- | ---------------- |
| Principal | `main.cpp`, `main.h` | Boot, decisão de fluxo, loop principal e inicialização dos módulos |
| Heltec/OLED/RTC | `heltecSetup.cpp`, `heltecSetup.h` | SPIFFS, display OLED, mensagens e relógio interno |
| Servidor/AP | `serverSetup.cpp`, `serverSetup.h` | Access Point, OTA, mDNS e início do servidor |
| WebApp/WebSocket | `webappSetup.cpp`, `webappSetup.h` | Rotas HTTP, arquivos web, WebSocket e API mobile |
| RFID | `rfidSetup.cpp`, `rfidSetup.h` | MFRC522, leitura de TAGs e integração com banco |
| SQLite | `sqliteSetup.cpp`, `sqliteSetup.h` | Abertura do banco, queries, usuários, acessos e CSV |
| Deep Sleep | `sleepSetup.cpp`, `sleepSetup.h` | Configuração e entrada em sono profundo |

</div>

***

# Principal

[Esta página](inicialização) relata, em maiores detalhes, o processo de inicialização e decisões do software.


O arquivo `main.h` funciona como ponto comum de inclusão:

* Inclui as bibliotecas principais;
* Declara variáveis globais compartilhadas;
* Define pinos globais como `led` e `wakeMonitor`;
* Inclui os cabeçalhos dos módulos internos;
* Declara `initializeModules()`.

Essa centralização é implementada para reduzir repetições.

Já o arquivo `main.cpp` controla o fluxo do software:

* Inicializa Serial e RFID;
* Verifica a causa de wake;
* Decide se o ESP deve inicializar o restante dos módulos, ou retornar ao Deep Sleep;
* Executa o loop de leitura RFID e comunicações WebSocket.

***

# Heltec/OLED/RTC

`heltecSetup.cpp` inicializa e controla recursos do kit:

* Inicializa o SPIFFS com `SPIFFS.begin(true)`;
* Inicializa características do módulo com `Heltec.begin(...)`;
* Inicializa e controla mensagens do Display OLED;
* Implementa a funcionalidade de relógio interno utilizando `ESP32Time`;
* Atualização de horário recebida pela página inicial.

***

# Servidor/AP

`serverSetup.cpp` é responsável por configurar a infraestrutura de rede:

* `setupAP()` configura o ESP32 como ponto de acesso e cria o Access Point;
* `setupOTAasync()` registra o ElegantOTA para atualizações de firmware OTA;
* `beginServer()` inicia o servidor HTTP;
* `setupDNS()` inicia mDNS com nome `esplock`.

***

# WebApp/WebSocket

O módulo com maior interface externa, tratando das rotas web e comunicações por websocket é `webappSetup.cpp`. Este módulo:

* Registra rotas HTTP;
* Serve arquivos do SPIFFS;
* Cria o WebSocket em `/ws`;
* Interpreta mensagens vindas do navegador;
* Envia respostas e notificações;
* Implementa a API `/api/check-access`.


# RFID

A interface com o módulo leitor RC522 é implementada em `rfidSetup.cpp`, que:

* Inicializa SPI e MFRC522;
* Detecta cartões;
* Converte UID para string hexadecimal;
* Chama o banco para validar TAGs;
* Oferece fluxos distintos para cadastro e acesso.


# SQLite


`sqliteSetup.cpp` compõe todas as operações executadas com o banco de dados:

* Abre `/spiffs/users.db`;
* Executa queries SQL;
* Busca usuários e acessos paginados;
* Adiciona e remove usuários;
* Registra acessos;
* Alterna ação entre `Entrada` e `Saída`;
* Gera CSV;
* Chama acionamento/retorno de estado após acesso.

# Deep Sleep

O módulo `sleepSetup.cpp` centraliza e determina a entrada em Deep Sleep:

* Prepara GPIO 13;
* Configura wake por timer;
* Desliga `wakeMonitor`;
* Chama `esp_deep_sleep_start()`.

***

# Arquivos da interface web

Os arquivos em `data` devem ser enviados para o SPIFFS, para serem servidos pelo sistema.

<div align="center">

| Arquivo | Página/Função |
| ------- | ------------- |
| `esplockMain.html/js` | Página inicial e atualização do relógio |
| `esplockUsers.html/js` | Lista e remoção de usuários |
| `esplockAddUser.html/js` | Cadastro de novo usuário |
| `esplockAccess.html/js` | Histórico de acessos e CSV |
| `esplockNewAccess.html/js` | Leitura manual para novo acesso |
| `esplockstyle.css` | Estilo compartilhado |
| `users.db` | Banco SQLite inicial |

</div>