Esta página documenta o WebServer embarcado do ESPLock.

O código principal está em [webappSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/webappSetup.cpp) e sua inicialização em  [serverSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/serverSetup.cpp).

`initializeModules()`, em [main.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/main.cpp), com o ordenamento da chamada das funções de inicialização, garante que quando `server.begin()` for chamado, rotas, OTA e WebSocket já estarão registrados.


***

# Servidor HTTP

É criado globalmente, assim como o Websocket, e escuta na porta HTTP padrão `80` :

```cpp
AsyncWebServer server(80);
AsyncWebSocket ws("/ws");
```

***

# Rotas HTTP

<div align="center">

| Rota | Método | Resposta/Função |
| ---- | ------ | --------------- |
| `/` | GET | Redireciona para `/main` |
| `/main` | GET | Serve `esplockMain.html` |
| `/usuarios` | GET | Serve `esplockUsers.html` |
| `/novouser` | GET | Serve `esplockAddUser.html` |
| `/acessos` | GET | Serve `esplockAccess.html` |
| `/entrada` | GET | Serve `esplockNewAccess.html` |
| `/esplockstyle.css` | GET | Serve CSS compartilhado |
| `/esplockMain.js` | GET | JS da página inicial |
| `/esplockUsers.js` | GET | JS da lista de usuários |
| `/esplockAddUser.js` | GET | JS de cadastro |
| `/esplockAccess.js` | GET | JS do histórico |
| `/esplockNewAccess.js` | GET | JS de novo acesso |
| `/access.csv` | GET | Serve um CSV de acesso, se existir |
| `/api/check-access` | POST | API JSON para checar acesso |
| `/api/check-access` | OPTIONS | Preflight CORS |

</div>

A função `setupWebPages()` concentra o registro das rotas. 

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
void setupWebPages(){
    // General files
    server.on("/esplockstyle.css", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send(SPIFFS, "/esplockstyle.css", "text/css"); //css for html elements
    });
    server.on("/access.csv", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/access.csv", "text/plain", true); //csv for downloading the database
    }); 

    // Main webpage
    server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send(200, "text/html", "<meta http-equiv=\"refresh\" content=\"0; URL='./main'\"/>"); // Redirect of root to /main
    });
    server.on("/main", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockMain.html", "text/html"); //webpage HTML
    }); 
    server.on("/esplockMain.js", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockMain.js", "text/javascript"); //webpage HTML
    }); 

    // Users webpage
    server.on("/usuarios", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockUsers.html" ,"text/html"); //webpage HTML
    }); 
    server.on("/esplockUsers.js", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send(SPIFFS, "/esplockUsers.js", "text/javascript"); //webpage javascript
    });

    // Add new users webpage
    server.on("/novouser", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockAddUser.html", "text/html"); //webpage HTML
    }); 
    server.on("/esplockAddUser.js", HTTP_GET, [](AsyncWebServerRequest *request) {
        request->send(SPIFFS, "/esplockAddUser.js", "text/javascript"); //webpage javascript
    });

    // Access history webpage
    server.on("/acessos", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockAccess.html", "text/html");
    }); 
    server.on("/esplockAccess.js", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockAccess.js", "text/javascript");
    }); 

    // Access webpage
    server.on("/entrada", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockNewAccess.html", "text/html");
    }); 
    server.on("/esplockNewAccess.js", HTTP_GET, [](AsyncWebServerRequest *request){
        request->send(SPIFFS, "/esplockNewAccess.js", "text/javascript");
    }); 

    // Mobile API endpoint for access check
    server.on("/api/check-access", HTTP_POST, [](AsyncWebServerRequest *request){}, NULL, [](AsyncWebServerRequest *request, uint8_t *data, size_t len, size_t index, size_t total) {
        
        // Parse JSON body
        StaticJsonDocument<1024> doc;
        DeserializationError error = deserializeJson(doc, (const char*)data);
        
        if (error) {
            request->send(400, "application/json", "{\"error\":\"Invalid JSON\"}");
            return;
        }
        
        String uid = doc["uid"].as<String>();
        
        // Check access using existing function
        String result = dbAccessCheck(uid);
        
        // Build response
        StaticJsonDocument<1024> response;
        if (result == "FALSE") {
            response["granted"] = false;
        } else {
            response["granted"] = true;
            String userName = result.substring(0, result.indexOf(";"));
            response["name"] = userName;
        }
        
        // Serialize to string
        String responseStr;
        serializeJson(response, responseStr);
        
        // Send response with CORS header
        AsyncWebServerResponse *resp = request->beginResponse(200, "application/json", responseStr);
        resp->addHeader("Access-Control-Allow-Origin", "*");
        request->send(resp);
    });

    // Add CORS preflight handler for the endpoint
    server.on("/api/check-access", HTTP_OPTIONS, [](AsyncWebServerRequest *request){
        AsyncWebServerResponse *response = request->beginResponse(200);
        response->addHeader("Access-Control-Allow-Origin", "*");
        response->addHeader("Access-Control-Allow-Methods", "POST, OPTIONS");
        response->addHeader("Access-Control-Allow-Headers", "Content-Type");
        request->send(response);
    });
}
  ```

</details>
<br>

A rota `/` responde com:

```html
<meta http-equiv="refresh" content="0; URL='./main'"/>
```

Assim, ao abrir o IP do ESP sem caminho, o usuário é levado para a página inicial.

***

# Arquivos servidos por SPIFFS

As páginas e assets ficam na pasta `data` durante o desenvolvimento. Após upload do filesystem, ficam disponíveis no SPIFFS do ESP.

O servidor usa chamadas como:

```cpp
request->send(SPIFFS, "/esplockMain.html", "text/html");
```

Essa escolha permite que a interface web seja atualizada sem colocar todo o HTML/JS diretamente em strings C++.

***

# OTA

Em [serverSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/serverSetup.cpp), `setupOTAasync()` executa:

```cpp
AsyncElegantOTA.begin(&server);
```

Isso registra a funcionalidade de atualização OTA no servidor assíncrono. O OTA depende do servidor estar ativo, portanto só aparece no caminho de inicialização completa.

***

# API mobile

A rota:

```text
POST /api/check-access
```

recebe JSON com `uid`, chama `dbAccessCheck(uid)` e responde se o acesso foi concedido.

Essa API é documentada em detalhes em [API Mobile](API-Mobile).