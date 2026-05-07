É utilizado o protocolo WebSocket para a comunicação entre a interface web embarcada e o firmware do ESP.

O WebSocket fica disponível em:

```text
/ws
```

No firmware, a implementação está em [webappSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/webappSetup.cpp). No cliente, cada página JavaScript abre:

```js
var gateway = `ws://${window.location.hostname}/ws`;
```

O handler central é:

```cpp
handleWebSocketMessage(...)
```

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
// Websocket Handler
void handleWebSocketMessage(void *arg, uint8_t *data, size_t len, uint32_t client) {
    AwsFrameInfo *info = (AwsFrameInfo*)arg;
    if (info->final && info->index == 0 && info->len == len && info->opcode == WS_TEXT) {
        data[len] = 0;

        //Test for messages from users webpage
        if (strstr((char*)data, "populateUsers") != NULL) { //If message contains populateUsers
            String message = (char*)data;
            String numPage = message.substring(message.indexOf(";numPage=") + 9);
            String response = getData(numPage, "users");
            notifyUserData("users", response, "individual", client);
        }

        if (strstr((char*)data, "removeUser") != NULL) { //If message contains removeUser
            String message = (char*)data;
            int removalId = message.substring(11, message.indexOf(";numPage=")).toInt();
            removeUser(removalId);
            notifyUserData("updateUsers", "add", "all", client);
        }

        //Test for messages from add new users webpage
        if (strstr((char*)data, "addUser") != NULL) { //If message contains addUser
            String message = (char*)data;
            String newUser = message.substring(message.indexOf("User=") + 5, message.indexOf("ID=") - 1);
            String newID = message.substring(message.indexOf("ID=") + 3);
            int availableTag = checkTag(newID);
            if (availableTag == 0){
                notifyError();
            }
            else{
                addUser(newUser, newID);
                notifyUserData("success", "add", "all", client);
            }
        }

        //Test for messages from access webpage
        if (strstr((char*)data, "populateAccess") != NULL) { //If message contains populateUsers
            String message = (char*)data;
            String numPage = message.substring(message.indexOf(";numPage=") + 9);
            String response = getData(numPage, "access");
            notifyUserData("access", response, "individual", client);
        }

        if (strcmp((char*)data, "clear") == 0) { //If message equals clear
            clearDB();
            notifyUserData("access", "empty", "all", client);
        }

        if (strcmp((char*)data, "get") == 0) { //If message equals get
            getDBAsync(client);
        }

        //Test for messages regarding RFID readings
        if (strcmp((char*)data, "readRFID") == 0) { //If message = readRFID  
            String message = (char*)data;
            updateStatus("");
        }
        if (strcmp((char*)data, "cancelRFID") == 0) { //If message = cancelRFID
            String message = (char*)data;
            String uid = "";
            updateStatus(uid);
            notifyRFID("cancel", uid);
        }

        //Test for time update
        if (strstr((char*)data, "epoch") != NULL) { //If message contains epoch
            if (flagTime == false){
                timeUpdate(data);
                flagTime = true;
                printMessage("ESPLOCK");
            } 
        }

        //Test for deep sleep request
        if (strcmp((char*)data, "deepSleep") == 0) { //If message = deepSleep
            sleepSetup();
        }
    }
}
  ```

</details>
<br>

Ele compara o texto recebido usando `strstr()` ou `strcmp()` e chama funções de banco, RFID, RTC ou sleep.

As respostas usam duas funções:

```cpp
notifyUserData(info, response, type, client)
notifyRFID(info, uid)
```

`notifyUserData()` monta mensagens com `#`. 

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
  // Users webpage
void notifyUserData (String info, String response, String type, uint32_t client){ //Sends back raw db data
    String message = String (info) + "#" + String (response);
    if (type == "individual"){
        ws.text(client,message);
    }
    else{
        ws.textAll(message);
    }
}
  ```

</details>
<br>

`notifyRFID()` monta mensagens com `=`.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
// New user webpage
void notifyRFID(String info, String uid){
    ws.textAll(String (info) + "=" + String (uid));
}
  ```

</details>
<br>

***

# Mensagens

<div align="center">

| Página | Direção | Mensagem | Referência |
| ------ | ------- | -------- | ---------- |
| Página inicial | CLI → SVR | `epoch=...` | [Atualização de data](#atualização-de-data-clisvr) |
| Página inicial | CLI → SVR | `deepSleep` | [Pedido de Deep Sleep](#pedido-de-deep-sleep-clisvr) |
| Usuários | CLI → SVR | `populateUsers;numPage=n` | [População da tabela de usuários](#população-da-tabela-de-usuários-clisvr) |
| Usuários | SVR → CLI | `users#oldestID=...;data=...` | [Resposta de usuários](#população-da-tabela-de-usuários-svrcli) |
| Usuários | CLI → SVR | `removeUser=ID;numPage=n` | [Remoção de usuário](#remoção-de-usuário-clisvr) |
| Usuários | SVR → CLI | `updateUsers#add` | [Atualização da lista de usuários](#atualização-da-lista-de-usuários-svrcli) |
| Novo usuário | CLI → SVR | `readRFID` | [Leitura RFID para cadastro](#leitura-rfid-para-cadastro-clisvr) |
| Novo usuário | SVR → CLI | `newUserId=TAG` | [Retorno de TAG para cadastro](#retorno-de-tag-para-cadastro-svrcli) |
| Novo usuário | CLI → SVR | `cancelRFID` | [Cancelamento de leitura](#cancelamento-de-leitura-clisvr) |
| Novo usuário | CLI → SVR | `addUser:User=...;ID=...` | [Adicionar usuário](#adicionar-usuário-clisvr) |
| Novo usuário | SVR → CLI | `success#add` / `unavailable` | [Resultado de cadastro](#resultado-de-cadastro-svrcli) |
| Acessos | CLI → SVR | `populateAccess;numPage=n` | [População do histórico](#população-do-histórico-clisvr) |
| Acessos | SVR → CLI | `access#oldestID=...;data=...` | [Resposta do histórico](#resposta-do-histórico-svrcli) |
| Acessos | CLI → SVR | `get` | [Download CSV](#download-csv-clisvr) |
| Acessos | SVR → CLI | `csv#...` | [Retorno CSV](#retorno-csv-svrcli) |
| Acessos | CLI → SVR | `clear` | [Limpeza do histórico](#limpeza-do-histórico-clisvr) |
| Acessos | SVR → CLI | `access#empty` | [Histórico limpo](#histórico-limpo-svrcli) |
| Novo acesso | SVR → CLI | `NewAccess=...` | [Retorno de acesso](#retorno-de-acesso-svrcli) |
| Qualquer leitura | SVR → CLI | `cancel=` | [Cancelamento confirmado](#cancelamento-confirmado-svrcli) |

</div>

***

# Página inicial

## Atualização de data (CLI→SVR)

Ao abrir a página inicial, `esplockMain.js` cria uma mensagem com o horário do navegador:

```text
epoch=ss,mm,hh,DD,MM,YYYY
```

No firmware, `handleWebSocketMessage()` identifica mensagens contendo `epoch`.

Se `flagTime == false`, chama:

```cpp
timeUpdate(data);
flagTime = true;
printMessage("ESPLOCK");
```

Isto é necessário para atualizar o relógio interno do ESP, visto que o sistema atua isoladamente e, portanto, não sincroniza horário automaticamente com a internet.

## Pedido de Deep Sleep (CLI→SVR)

`esplockMain.js` possui:

```js
websocket.send('deepSleep')
```

No firmware, se a mensagem for exatamente `deepSleep`, o código chama:

```cpp
sleepSetup();
```

Isso permite retornar o ESP ao loop em Deep Sleep pela interface, utilizado em casos de reboot por causas desconhecidas, update de firmware ou interação manual com o sistema.

***

# Página de usuários

## População da tabela de usuários (CLI→SVR)

Ao abrir a página, `esplockUsers.js` envia:

```text
populateUsers;numPage=n
```

O número da página é usado para calcular o `OFFSET` da query SQLite.

## População da tabela de usuários (SVR→CLI)

O firmware chama:

```cpp
getData(numPage, "users");
notifyUserData("users", response, "individual", client);
```

Com isso, a resposta tem o seguinte formato:

```text
users#oldestID=n;data=ID,NOME,TAG;ID,NOME,TAG
```

O JavaScript separa a mensagem por `#`, `=`, `;` e `,`, popula a tabela e controla paginação.

## Remoção de usuário (CLI→SVR)

Ao clicar em `X` na interface web, o cliente envia:

```text
removeUser=ID;numPage=n
```

O firmware extrai o ID e chama:

```cpp
removeUser(removalId);
notifyUserData("updateUsers", "add", "all", client);
```

## Atualização da lista de usuários (SVR→CLI)

Formato:

```text
updateUsers#add
```

Clientes recebem o aviso, exibem alerta e solicitam novamente a página 1 da lista.

***

# Página de novo usuário

## Leitura RFID para cadastro (CLI→SVR)

Ao clicar no botão `Ler TAG RFID`, `esplockAddUser.js` envia:

```text
readRFID
```

O firmware chama `updateStatus("")`, alternando `newUserTag`. Isto altera a decisão no loop principal, que  passa a executar `newCard()` no modo de cadastro.

## Retorno de TAG para cadastro (SVR→CLI)

Quando uma TAG é lida, `loop()` chama:

```cpp
notifyRFID("newUserId", newUser);
```

Formato:

```text
newUserId=TAG
```

O JavaScript preenche o campo `tag` e restaura o botão.

## Cancelamento de leitura (CLI→SVR)

Formato:

```text
cancelRFID
```

O firmware alterna o estado e envia:

```text
cancel=
```

## Adicionar usuário (CLI→SVR)

Ao enviar o formulário:

```text
addUser:User=NOME;ID=TAG
```

O firmware extrai `NOME` e `TAG`, chama `checkTag(TAG)` e decide, checando se a tag já existe ou não no banco de dados, se pode inserir o novo usuário.

## Resultado de cadastro (SVR→CLI)

Se a TAG já existe:

```text
unavailable
```

Se o cadastro é feito:

```text
success#add
```

***

# Página de acessos

## População do histórico (CLI→SVR)

Ao abrir a página ou trocar de página:

```text
populateAccess;numPage=n
```

O firmware consulta o banco com:

```cpp
getData(numPage, "access");
```

## Resposta do histórico (SVR→CLI)

Formato:

```text
access#oldestID=n;data=ID,NOME,TAG,DATA,AÇÃO;ID,NOME,TAG,DATA,AÇÃO
```

O JavaScript converte a data de `MM/DD/YY HH:mm:ss` para exibição `DD/MM/YY HH:mm:ss`. Esta discrepância de formatos ocorre devido a implementação nativa da query por data em SQL, que utiliza `MM/DD/YY HH:mm:ss`.

## Download CSV (CLI→SVR)

Ao clicar em download:

```text
get
```

O firmware chama:

```cpp
getDBAsync(client);
```

## Retorno CSV (SVR→CLI)

O firmware gera o CSV em uma task separada e envia:

```text
csv#CONTEÚDO_CSV
```

O JavaScript cria um `Blob`, gera um nome com timestamp e dispara o download no navegador.

## Limpeza do histórico (CLI→SVR)

Ao confirmar limpeza:

```text
clear
```

O firmware executa:

```cpp
clearDB();
notifyUserData("access", "empty", "all", client);
```

## Histórico limpo (SVR→CLI)

Formato:

```text
access#empty
```

O cliente recarrega a página.

***

# Página de novo acesso

## Retorno de acesso (SVR→CLI)

Ao clicar em `Ler TAG RFID`, quando uma tentativa é processada, o firmware envia:

```text
NewAccess=FALSE
```

ou:

```text
NewAccess=NOME;TAG
```

Se o acesso for válido, também envia:

```text
updateAccess#add
```
