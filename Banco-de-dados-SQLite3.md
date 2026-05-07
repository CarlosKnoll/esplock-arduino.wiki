Esta página documenta o uso de SQLite3 no ESPLock Arduino.

O código responsável está em [sqliteSetup.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/sqliteSetup.cpp) e [sqliteSetup.h](https://github.com/CarlosKnoll/esplock-arduino/blob/main/include/sqliteSetup.h). O banco usado pelo firmware fica em:

```text
/spiffs/users.db
```

No projeto local, o arquivo inicial está em:

```text
data/users.db
```
O módulo SQLite performa três responsabilidades:

* Acesso ao banco de dados;
* Formatação de dados para WebSocket/CSV;
* Enforce das regras de credenciamento para acessos e acionamento pós-acesso.


***

# Esquema do banco

O banco atual possui duas tabelas:

```sql
CREATE TABLE IF NOT EXISTS "users" (
    "id" INTEGER,
    "name" TEXT,
    "tag" TEXT,
    PRIMARY KEY("id")
);

CREATE TABLE IF NOT EXISTS "access" (
    "id" INTEGER,
    "name" TEXT,
    "tag" TEXT,
    "date" TEXT,
    "act" VARCHAR,
    PRIMARY KEY("id")
);
```

***

# Funções principais

<div align="center">

| Função | Papel |
| ------ | ----- |
| `beginDB()` | Inicializa SQLite com `sqlite3_initialize()` |
| `db_open()` | Abre o arquivo do banco |
| `db_exec()` | Executa SQL e usa callback para montar `message` |
| `dbCheck()` | Verifica se uma TAG pertence a algum usuário |
| `checkTag()` | Verifica se uma TAG já está cadastrada |
| `addUser()` | Insere novo usuário |
| `removeUser()` | Remove usuário por ID |
| `getData()` | Busca usuários ou acessos paginados |
| `dbAccessCheck()` | Valida acesso, registra histórico e aciona saída |
| `clearDB()` | Apaga histórico de acessos |
| `getDB()` | Gera CSV do histórico |
| `getDBAsync()` | Cria task para gerar CSV sem travar o handler |

</div>

***

# Callback e variável `message`

As queries usam `sqlite3_exec()` com um callback.

O callback percorre as colunas retornadas e concatena os valores na variável global `message`, separando campos por vírgula e linhas por ponto e vírgula.

Exemplo conceitual:

```text
1,Carlos,BD5777F0;2,Cartão,C489122B
```

Depois, `removeLastChar()` remove o último separador.

Essa string é utilizada em diversas funções para montar respostas WebSocket e CSV.

***

# Cadastro de usuário

Fluxo:

1. Cliente envia `addUser:User=NOME;ID=TAG`.
2. Firmware chama `checkTag(TAG)`.
3. Se já existir, envia `unavailable`.
4. Se não existir, chama `addUser(NOME, TAG)`.
5. `addUser()` consulta `MAX(id)` em `users`.
6. Insere o novo registro com ID incremental.
7. Envia `success#add`.

***

# Remoção de usuário

Fluxo:

1. Cliente envia `removeUser=ID;numPage=n`.
2. Firmware chama `removeUser(ID)`.
3. SQL executado:

```sql
DELETE FROM users WHERE id = ID;
```

4. Firmware envia `updateUsers#add` para atualizar clientes.

***

# Paginação

`getData(numPage, type)` atende tanto usuários quanto acessos.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
String getData(String numPage, String type){
    String returnMessage = "";
    String sql = "";
    String olderID = "";
    int offset = ((numPage.toInt()) - 1) * 10;

    message = "";
    db_open("/spiffs/users.db", &db1);

    if(type == "users"){
        sql = "SELECT * FROM users ORDER BY id ASC LIMIT 1;";
        rc = db_exec(db1, sql.c_str());
        olderID = message.substring(0, message.indexOf(","));

        message = "";
        sql = "SELECT * FROM users ORDER BY id DESC LIMIT 10 OFFSET " + String(offset) + ";";
        rc = db_exec(db1, sql.c_str());
    }
    else if(type == "access"){
        sql = "SELECT * FROM access ORDER BY id ASC LIMIT 1;";
        rc = db_exec(db1, sql.c_str());
        olderID = message.substring(0, message.indexOf(","));

        message = "";
        sql = "SELECT * FROM access ORDER BY id DESC LIMIT 10 OFFSET " + String(offset) + ";";
        rc = db_exec(db1, sql.c_str());
    }

    sqlite3_close(db1);
    removeLastChar();
    returnMessage = "oldestID=" + olderID + ";data=" + message;
    return returnMessage;
}
  ```

</details>
<br>

O offset é calculado por:

```cpp
int offset = ((numPage.toInt()) - 1) * 10;
```

Para cada tipo, o código:

1. busca o ID mais antigo com `ORDER BY id ASC LIMIT 1`;
2. busca até 10 registros da página atual com `ORDER BY id DESC LIMIT 10 OFFSET ...`;
3. retorna:

```text
oldestID=n;data=...
```

O cliente usa `oldestID` para saber quando desabilitar o botão de próxima página.

***

# Validação de acesso

A função central é:

```cpp
String dbAccessCheck(String tag)
```

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
String dbAccessCheck(String tag){
    dbCheck(tag);
    String user = message;
    if (message.equals("FALSE")){
        sqlite3_close(db1);
        postAccess();
        return message;
    }
    else{
        String date = returnTime();
        db_open("/spiffs/users.db", &db1);

        message = "";
        String sql = "SELECT name FROM users WHERE name == '" + user + "';";
        rc = db_exec(db1, sql.c_str());
        removeLastChar();
        String usuario = message;

        message = "";
        sql = "SELECT tag FROM users WHERE name == '" + user + "';";
        rc = db_exec(db1, sql.c_str());
        removeLastChar();
        String tag = message;

        message = "";
        rc = db_exec(db1, "SELECT MAX(id) FROM access;");
        removeLastChar();
        int id = message.toInt() + 1;

        message = "";
        sql = "SELECT act FROM access WHERE name == '" + user + "' ORDER BY date DESC LIMIT 1;";
        rc = db_exec(db1, sql.c_str());
        removeLastChar();
        String lastAct = message;

        //entry or exit?
        String newAct;
        if (lastAct == "Entrada"){
            newAct = "Saída";
        }
        else{
            newAct = "Entrada";
        }
        String returnMessage = usuario + ";" + tag;

        sql = "INSERT INTO access VALUES(" + String(id) + ", '" + String(usuario) + "', '" + String(tag) + "', '" + String(date) + "', '" + String(newAct) + "');";
        rc = db_exec(db1, sql.c_str());
        removeLastChar();

        sqlite3_close(db1);

        // Actuate relays
        digitalWrite(relay1, HIGH);
        delay(2500); //temp delay simulating step-up actuation
        digitalWrite(relay2, HIGH);
        delay(500); //temp delay simulating lock actuation
        digitalWrite(relay1, LOW);
        digitalWrite(relay2, LOW);

        postAccess();
        return returnMessage;
    }
}
  ```

</details>
<br>

Ela:

1. Chama `dbCheck(tag)` para verificar o usuário;
2. Se `message == "FALSE"`, retorna `FALSE`;
3. Se a TAG existe, busca nome e TAG;
4. Busca o maior ID da tabela `access`;
5. Busca a última ação (`act`) daquele usuário;
6. Alterna a nova ação;
7. Insere novo acesso;
8. Aciona os relés;
9. Chama `postAccess()`;
10. Retorna `NOME;TAG`.

***

# Alternância entre Entrada e Saída

O código consulta:

```sql
SELECT act FROM access WHERE name == 'USUARIO' ORDER BY date DESC LIMIT 1;
```

Se a última ação foi:

```text
Entrada
```

a nova ação será:

```text
Saída
```

Caso contrário, será:

```text
Entrada
```

Essa regra permite registrar entrada e saída sem exigir botões separados para cada ação.

***

# CSV

`getDB()` consulta:

```sql
SELECT name, tag, date, act FROM access;
```

Depois monta um CSV com BOM UTF-8:

```text
Usuário,TAG,Data,Ação
```

O BOM ajuda programas como Excel a reconhecer acentos corretamente.

A data armazenada como `MM/DD/YY HH:mm:ss` é convertida para `DD/MM/20YY HH:mm:ss` no CSV.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
String getDB(){
    message = "";
    sqlite3_close(db1);
    db_open("/spiffs/users.db", &db1);
    rc = db_exec(db1, "SELECT name, tag, date, act FROM access;");
    sqlite3_close(db1);

    // Start with UTF-8 BOM
    String csv = "\xEF\xBB\xBF";  // BOM
    csv += "Usuário,TAG,Data,Ação\n";

    // Format message content into CSV
    int col = 0;
    String field = "";
    for (int i = 0; i < message.length(); ) {
        field = "";
        // Extract each field until comma or semicolon
        while (i < message.length() && message.charAt(i) != ',' && message.charAt(i) != ';') {
            field += message.charAt(i++);
        }
    
        // Reformat date if it's the third column
        if (col == 2 && field.length() >= 17) {  // MM/DD/YY HH:mm:ss
            String mm = field.substring(0, 2);
            String dd = field.substring(3, 5);
            String yy = field.substring(6, 8);
            String time = field.substring(9);
            field = dd + "/" + mm + "/20" + yy + " " + time;
        }
    
        csv += field;
        yield(); // Allow other tasks to run
    
        if (message.charAt(i) == ';') {
            csv += '\n';
            col = 0;
        } else {
            csv += ',';
            col++;
        }
    
        i++; // skip the comma or semicolon
    }

    return csv;
}
  ```

</details>
<br>

O WebSocket chama `getDBAsync(client)`, que cria:

```cpp
xTaskCreatePinnedToCore(buildCSVTask, ...)
```

Como gerar CSV pode ser custoso dependendo do tamanho do histórico, ao usar uma task separada, o handler do WebSocket não fica responsável por todo o trabalho pesado diretamente.

