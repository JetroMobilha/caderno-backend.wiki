# 📚 Documentação da API - Caderno Digital

Bem-vindo à documentação oficial do backend. Esta API foi construída em Laravel 10 e utiliza o **Laravel Sanctum** para autenticação.

## 🛠️ Configuração Inicial (Atenção, Flutter!)
O URL base local para todos os pedidos é: `http://127.0.0.1:8000/api`

**Regra de Ouro:**
Em TODOS os pedidos (exceto Registo, Login e Webhooks), o Flutter deve enviar estes dois cabeçalhos (Headers) para o Laravel aceitar a comunicação:
* `Accept: application/json`
* `Authorization: Bearer {TEU_TOKEN_AQUI}`

<br>

## 🔐 1. Autenticação

### Registar Utilizador
* **Método:** `POST`
* **Endpoint:** `/register`
* **Corpo (JSON):**
```json
{
  "name": "Nome Completo",
  "email": "estudante@email.com",
  "password": "senha_segura"
}
```

### Iniciar Sessão (Login)
* **Método:** `POST`
* **Endpoint:** `/login`
* **⚠️ Segurança (Anti-Ataques):** Existe um limite de 5 tentativas de login por minuto para o mesmo dispositivo. Se exceder, a API devolve um **Erro 429**.
* **Corpo (JSON):**
```json
{
  "login_id": "estudante@email.com",
  "password": "senha_segura"
}
```

*(Nota: O campo `login_id` pode receber um e-mail ex: `jetro@email.com` ou um número de telemóvel).*

* **Resposta Esperada:** Guarda o `token` devolvido para usar nas outras rotas!

### 🔑 Esqueci a Palavra-passe (Pedir Código)
O utilizador insere o e-mail no ecrã de login.
* **Método:** `POST`
* **Endpoint:** `/forgot-password`
* **Corpo (JSON):**
```json
{
  "email": "jetro@email.com"
}
```

### 🔓 Redefinir a Palavra-passe (Submeter Código)
O Flutter deve mostrar um ecrã para inserir os 6 dígitos e a nova senha.
* **Método:** `POST`
* **Endpoint:** `/reset-password`
* **Corpo (JSON):**
```json
{
  "email": "jetro@email.com",
  "code": "482019",
  "password": "nova_senha_secreta",
  "password_confirmation": "nova_senha_secreta"
}
```

### Terminar Sessão (Logout)
* **Método:** `POST`
* **Endpoint:** `/logout` *(Requer Token)*

<br>

## 📚 2. Disciplinas (Subjects)

### Listar Disciplinas
* **Método:** `GET`
* **Endpoint:** `/subjects` *(Requer Token)*

### Criar Disciplina
* **Endpoint:** `/subjects`
* **Corpo (JSON):**
```json
{
  "name": "Física",
  "color": "#0000FF",
  "icon": "science_icon" 
}
```
*(Nota: O campo `icon` é opcional).*

<br>

## 📓 3. Cadernos (Notebooks)

### Listar Cadernos de uma Disciplina
* **Método:** `GET`
* **Endpoint:** `/subjects/{subject_id}/notebooks` *(Requer Token)*

### Criar Caderno
* **Endpoint:** `/subjects/{subject_id}/notebooks`
* **Corpo (JSON):**
```json
{
  "title": "Mecânica",
  "cover_type": "premium",
  "color": "#111111",
  "cover_image": "[https://meusite.com/imagem-fisica.png](https://meusite.com/imagem-fisica.png)",
"line_type": "grid"
}
```
*(Nota: Os campos `color` e `cover_image` são opcionais).*

### 🗑️ Apagar Caderno (Soft Delete)
Remove o caderno da listagem principal (vai para a lixeira virtual).
* **Método:** `DELETE`
* **Endpoint:** `/notebooks/{notebook_id}`
* **Headers:** `Authorization: Bearer {token}`
* **Resposta de Sucesso (200 OK):**
```json
{
  "message": "Caderno movido para a lixeira."
}
```
*(Nota: Já não é necessário enviar o subject_id no URL).*
* **Nota:** O sistema utiliza `Soft Deletes`. O caderno desaparece das listagens, mas pode ser recuperado mais tarde.

<br>

## ✍️ 4. Páginas e Motor de Desenho

### Listar Páginas de um Caderno (Paginado)
* **Método:** `GET`
* **Endpoint:** `/notebooks/{notebook_id}/pages` *(Requer Token)*
* **Resposta Esperada:** Para poupar dados móveis, a API devolve o JSON estruturado com **paginação** (20 páginas por pedido). O Flutter deve procurar a lista de páginas dentro da propriedade `"data"`.

### Guardar Página (Sincronização)
* **Endpoint:** `/notebooks/{notebook_id}/pages`
* **Corpo (JSON):**
```json
{
  "page_number": 1,
  "header_data": {"title": "Resumo de Cinemática", "date": "14-06-2026"},
  "stroke_data": [
    {"color": "#FF0000", "thickness": 4.5, "points": [{"x": 10.5, "y": 20.1}]}
  ],
  "footer_data": {"page_text": "Página 1"}
}
```

<br>

## 🤝 5. Colaboração e Partilha

### Partilhar um Caderno
* **Método:** `POST`
* **Endpoint:** `/notebooks/{notebook_id}/share` *(Requer Token)*
* **Corpo (JSON):**
```json
{
  "email": "colega@email.com",
  "role": "viewer" 
}
```
*Nota: O `role` pode ser `viewer` (só lê) ou `editor` (pode desenhar).*

<br>

## 💰 6. Pagamentos (Plano Pro via Multicaixa)
Como o pagamento por Multicaixa não é instantâneo, o fluxo funciona em duas fases. Primeiro, o Flutter pede a referência. Segundo, quando o utilizador paga no Multicaixa, a Proxypay avisa o nosso servidor de forma invisível.

**Fase 1: Gerar a Referência (O que o Flutter faz)**
* **Método:** `POST`
* **Endpoint:** `/pay/multicaixa`
* **Headers:** `Authorization: Bearer {token}`
* **Resposta Esperada (200 OK):**
```json
{
  "message": "Referência gerada com sucesso.",
  "payment_details": {
    "entidade": "12345",
    "referencia": "123456789",
    "montante": "2500.00",
    "expira_em": "19/06/2026 07:00"
  }
}
```
*(Nota para o Frontend: Exibir estes dados no ecrã e avisar o utilizador que, após o pagamento, a conta será atualizada automaticamente).*

**Fase 2: Confirmação de Pagamento (O que a Proxypay faz)**
* **Método:** `POST`
* **Endpoint:** `/webhooks/payment-confirmation`
* **Headers:** `X-Signature` (Assinatura de segurança HMAC-SHA256)
* **Corpo recebido da Proxypay (Exemplo):**
```json
{
  "reference": {
    "number": "123456789",
    "custom_fields": {
      "payment_id": "1",
      "user_email": "estudante@email.com"
    }
  }
}
```
**O que acontece no Servidor:** 1. O Laravel valida a assinatura digital para evitar fraudes.
2. Marca o pagamento como `completed`.
3. Adiciona automaticamente **30 dias** de acesso ao Plano Pro (`pro_expires_at`) na conta do utilizador. O Flutter pode verificar se o utilizador é Pro lendo o objeto do utilizador no login ou na rota `/user`.

## 📞 7. Áudio e Tempo Real (WebRTC)

O nosso sistema suporta duas infraestruturas de WebSockets através do protocolo Pusher. A lógica de código no Flutter é exatamente a mesma, mudando apenas as credenciais de ligação.

### 🔌 Configuração do Cliente Flutter (Laravel Echo / Pusher Client)

#### 🏠 Ambiente de Teste Atual (Via Nuvem do Pusher)
Para testar agora com o Jetro, configura o teu plugin do Pusher no Flutter com estes dados:
* **App Key:** `COPIA_A_KEY_DO_PUSHER_QUE_O_JETRO_TE_PASSAR`
* **Cluster:** `eu`
* **Encrypted:** `true`

#### 🚀 Ambiente de Produção Futuro (Via Nosso Servidor - Laravel Reverb)
No dia do lançamento, quando o servidor estiver online, mudaremos para o nosso próprio servidor ilimitado. Só precisarás de alterar o teu cliente para apontar para o nosso domínio:
* **App Key:** `chave_secreta_reverb_producao`
* **Custom Host:** `api.teusite.com`
* **Port:** `443`
* **TLS (HTTPS/WSS):** `true`

### 📡 Canais de Escuta (Tempo Real)
1. Subscreve o Canal de Presença Privado: `presence-notebook.{notebook_id}`
2. Escuta o evento: `webrtc.signal` (Para receber chaves WebRTC)
3. Pedido de envio de sinal via API REST: `POST /api/notebooks/{notebook_id}/webrtc/signal`

### Webhook de Confirmação (Uso da Proxypay/Agregador)
* **Método:** `POST`
* **Endpoint:** `/webhooks/payment-confirmation` *(Público)*
* **Corpo recebido:**
```json
{
  "reference": "123456789"
}
```