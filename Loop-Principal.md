Esta página explica a função `loop()` em [main.cpp](https://github.com/CarlosKnoll/esplock-arduino/blob/main/src/main.cpp).

No framework Arduino, `loop()` é executada continuamente após o `setup()`. Neste projeto, ela coordena duas operações principais:

* Leitura de TAG para cadastro de novo usuário;
* Leitura de TAG para tentativa de acesso.

O `loop()` funciona como um atuador entre estados globais, RFID e WebSocket, visto que a interface web não acessa o leitor RFID diretamente. Ela envia mensagens por WebSocket para colocar o firmware em um modo de leitura:

* `readRFID`, na página de cadastro;
* `accessRFID`, na página de novo acesso manual.
* `cancelRFID`, em ambas as páginas

O loop continua rodando e, quando uma TAG aparece, responde pela mesma conexão WebSocket.
Este design é intencional, para evitar uma leitura bloqueante dentro das operações em `loop()`. 
Então, a sequência de funcionamento consiste em:

1. Verificar se o modo atual é cadastro ou acesso.
2. Tentar ler uma TAG.
3. Se não houver TAG, continuar sem notificar.
4. Se houver TAG, enviar a mensagem adequada para os clientes.
5. Se for acesso válido, atualizar também as páginas de histórico.

***

# Variáveis de controle

<div align="center">

| Variável | Origem | Função |
| -------- | ------ | ------ |
| `newUserTag` | `rfidSetup.cpp` | Indica se o sistema está no modo de leitura para novo usuário |
| `newUser` | `rfidSetup.cpp` | Guarda a TAG lida para cadastro |
| `user` | `rfidSetup.cpp` | Guarda o resultado da tentativa de acesso |

</div>

***

# Modo novo usuário

Quando `newUserTag == 1`, entende-se modo de adição de usuário no sistema. O loop chama:

```cpp
newUser = newCard();
```

`newCard()` tenta ler uma TAG no RFID. Se nenhuma TAG for encontrada, retorna string vazia. Se uma TAG for lida, retorna o UID em formato hexadecimal.

Quando `newUser != ""`, entende-se que o leitor RFID detectou um cartão/TAG, e então o firmware executa:

```cpp
notifyRFID("newUserId", newUser);
```

Esta função chamada gera uma mensagem WebSocket com o formato:

```text
newUserId=TAG
```

A página de cadastro (`esplockAddUser.js`) recebe e identifica essa mensagem, preenchendo o campo da TAG no formulário de cadastro. 

Na sequência:

```cpp
newUser = "";
updateStatus("");
```

`updateStatus()` alterna o estado de `newUserTag`, encerrando o modo de leitura para novo cadastro e retornando ao modo de leitura para acessos..

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    if (newUserTag == 1){
        newUser = newCard();
    }
    if (newUser != ""){
        notifyRFID("newUserId",newUser);
        newUser = "";
        updateStatus("");
    }
  ```

</details>
<br>

***

# Modo acesso

Quando `newUserTag != 1`, o loop chama:

```cpp
user = access();
```
`access()` lê uma TAG e consulta o banco. O retorno pode ser:

* String vazia, quando não há TAG ou o horário ainda não foi atualizado;
* `FALSE`, quando a TAG não está cadastrada;
* `NOME;TAG`, quando o acesso foi reconhecido.



Quando `user != ""`, o firmware envia:

```cpp
notifyRFID("NewAccess", user);
```

A função chamada pode gerar duas mensagens diferentes, dependendo da checagem das credenciais:

```text
NewAccess=FALSE
```

ou:

```text
NewAccess=NOME;TAG
```

Se as credenciais forem validadas como usuário válido no banco de dados, o firmware também envia:

```cpp
notifyUserData("updateAccess", "add", "all", 0);
```

Esta função envia uma mensagem WebSocket que  informa aos clientes conectados que o histórico de acessos mudou.

<details>
  <summary><strong>Visualizar o código</strong></summary>

  ```cpp
    if (newUserTag != 1){
        user = access();
    }
    if (user != ""){
        notifyRFID("NewAccess",user);
        if (user != "FALSE"){
            notifyUserData("updateAccess", "add", "all", 0);
        }
        user = "";
    }
  ```

</details>
<br>
