Esta página documenta a interface web embarcada do ESPLock.

Os arquivos ficam em `data` durante o desenvolvimento e são enviados para o SPIFFS do ESP.

A interface web é uma camada fina sobre o WebSocket. Ela não acessa banco, RFID ou relés diretamente. Em vez disso:

1. Usuário interage com a página;
2. JavaScript monta uma string de comando;
3. WebSocket envia ao firmware;
4. Firmware executa a ação;
5. Firmware envia uma string de resposta;
6. JavaScript interpreta e atualiza a DOM.

Esse modelo combina bem com o ESP operando como AP: Qualquer navegador conectado à rede local consegue usar o sistema.
A decisão de desenvolver as componentes da interface web com HTML, JS e CSS apenas, sem utilização de frameworks de desenvolvimento se deu visando a redução de footprint e a operabilidade autônoma: Como o ESP serve tudo localmente pelo SPIFFS, a interface não depende de CDN ou internet para carregar seus arquivos e estilos.
***

# Arquivos

<div align="center">

| Página | HTML | JavaScript | Rota |
| ------ | ---- | ---------- | ---- |
| Inicial | `esplockMain.html` | `esplockMain.js` | `/main` |
| Usuários | `esplockUsers.html` | `esplockUsers.js` | `/usuarios` |
| Novo usuário | `esplockAddUser.html` | `esplockAddUser.js` | `/novouser` |
| Histórico | `esplockAccess.html` | `esplockAccess.js` | `/acessos` |
| Novo acesso | `esplockNewAccess.html` | `esplockNewAccess.js` | `/entrada` |
| Estilos | - | - | `/esplockstyle.css` |

</div>

***

# Página inicial

`esplockMain.js` abre o WebSocket e, ao conectar, envia o horário atual:

```text
epoch=ss,mm,hh,DD,MM,YYYY
```

Também possui a função:

```js
deepSleep()
```

que envia:

```text
deepSleep
```

A página inicial, portanto, tem duas responsabilidades principais:

* Sincronizar o relógio interno do ESP com o horário do navegador;
* Permitir colocar o ESP em Deep Sleep manualmente.

<p align="center">
  <img width="540" height="399" alt="WhatsApp Image 2026-05-07 at 17 37 24" src="https://github.com/user-attachments/assets/a2a2f5a1-6e05-431e-ad9c-1909f03b92d9" />
</p>




***

# Página de usuários

`esplockUsers.js`:

* Abre WebSocket;
* Solicita usuários com `populateUsers;numPage=n`;
* Recebe `users#oldestID=...;data=...`;
* Popula a tabela;
* Cria botões `X` para remoção;
* Envia `removeUser=ID;numPage=n`;
* Controla paginação.

O cliente usa o `oldestID` enviado pelo servidor para saber quando chegou ao fim da lista.

<p align="center">
  <img width="540" height="458" alt="usuarios" src="https://github.com/user-attachments/assets/9a24441b-0db1-4025-badd-d66b1b8e3ed3" />
</p>

***

# Página de novo usuário

`esplockAddUser.js`:

* Abre WebSocket;
* Alterna botão de leitura RFID;
* Envia `readRFID`;
* Envia `cancelRFID`;
* Recebe `newUserId=TAG`;
* Preenche o campo TAG;
* Envia `addUser:User=NOME;ID=TAG`;
* Trata `unavailable` e `success#add`.

O fluxo de leitura não é bloqueante. O botão muda para `Aguardando TAG...`, e o usuário pode cancelar.

<p align="center">
  <img width="540" height="408" alt="add" src="https://github.com/user-attachments/assets/b4bafea1-dfe4-4217-b935-af002b69930a" />
</p>

***

# Página de histórico de acessos

`esplockAccess.js`:

* Solicita histórico com `populateAccess;numPage=n`;
* Recebe `access#oldestID=...;data=...`;
* Popula tabela de acessos;
* Converte data para formato brasileiro na exibição;
* Solicita CSV com `get`;
* Recebe `csv#...`;
* Gera download com `Blob`;
* Limpa histórico com `clear`;
* Recarrega página ao receber `access#empty`.

O nome do arquivo CSV é gerado no navegador com timestamp:

```text
access_DD-MM-YYYY_HH-mm-ss.csv
```

<p align="center">
  <img width="360" height="473" alt="lista" src="https://github.com/user-attachments/assets/d1547803-3c37-4ccd-97a5-322d5b250eec" />
</p>

***

# Página de novo acesso

`esplockNewAccess.js`:

* Abre WebSocket;
* Envia `accessRFID`;
* Envia `cancelRFID`;
* Recebe `NewAccess=FALSE` ou `NewAccess=NOME;TAG`;
* Exibe feedback ao usuário.

<p align="center">
  <img width="540" height="443" alt="acesso" src="https://github.com/user-attachments/assets/29161757-7542-433a-ae89-1c632d865df1" />
</p>