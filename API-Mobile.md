Esta página documenta a API HTTP adicionada para integração com uma aplicação mobile ou cliente externo.

O endpoint reaproveita a lógica existente, reduzindo duplicação:

1. Cliente externo envia UID;
2. Firmware parseia JSON;
3. `dbAccessCheck()` executa a checagem de credenciais e regras de acesso;
4. Firmware monta JSON de resposta;
5. Resposta é enviada com CORS.

Isso mantém a API coerente com o fluxo RFID físico, herdando também seus efeitos colaterais como o acionamento da fechadura em caso de credenciais validadas.

A existência dessa API se dá por conta do projeto-protótipo [esplock-apps](https://github.com/CarlosKnoll/esplock-apps): Uma interface [Tauri v2](https://v2.tauri.app/) simplificada direcionada como um port Android, para utilização de leitores NFC (quando disponíveis) nativos dos dispositivos para leitura das tag RFID, disparando o processo de autenticação de acesso. Este endpoint cria uma ponte mais simples para esse tipo de cliente: Em vez de reproduzir o protocolo WebSocket inteiro, a aplicação pode enviar um UID e receber uma resposta JSON.

<p align="center">
  <img width="360" height="800" alt="esplock-apps" src="https://github.com/user-attachments/assets/3b43447f-7b3d-44e6-8649-86ee917f7ae1" />
</p>


***

# Endpoint
O endpoint é registrado em [webappSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/webappSetup.cpp).

```text
POST /api/check-access
```

O objetivo é verificar uma TAG/UID sem passar pela interface WebSocket tradicional.

***

# Requisição

O corpo esperado é JSON:

```json
{
  "uid": "BD5777F0"
}
```

O firmware usa `ArduinoJson`:

```cpp
StaticJsonDocument<1024> doc;
DeserializationError error = deserializeJson(doc, (const char*)data);
```

Se o JSON for inválido, responde:

```json
{
  "error": "Invalid JSON"
}
```

com status HTTP `400`.

***

# Processamento

Quando o JSON é válido:

```cpp
String uid = doc["uid"].as<String>();
String result = dbAccessCheck(uid);
```

Ou seja, a API usa a mesma regra de acesso do RFID físico:

* Consulta usuário;
* Registra acesso se válido;
* Aciona relés se válido, acionando a fechadura;
* Chama `postAccess()`.

***

# Resposta

Se `dbAccessCheck(uid)` retorna `FALSE`:

```json
{
  "granted": false
}
```

Se retorna `NOME;TAG`:

```json
{
  "granted": true,
  "name": "NOME"
}
```

O nome é extraído da parte anterior ao `;`.

***

# CORS

A resposta inclui:

```text
Access-Control-Allow-Origin: *
```

Também existe handler para:

```text
OPTIONS /api/check-access
```

com:

```text
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

Isso permite que aplicações web/mobile façam chamadas HTTP ao ESP sem serem bloqueadas por política de [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).

