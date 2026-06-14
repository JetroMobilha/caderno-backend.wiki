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
  "email": "estudante@email.com",
  "password": "senha_segura"
}
```
* **Resposta Esperada:** Guarda o `token` devolvido para usar nas outras rotas!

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

### Apagar Caderno (Mover para a Lixeira)
* **Método:** `DELETE`
* **Endpoint:** `/subjects/{subject_id}/notebooks/{notebook_id}` *(Requer Token)*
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

### Gerar Referência Multicaixa
* **Método:** `POST`
* **Endpoint:** `/pay/multicaixa` *(Requer Token)*
* **Resposta Esperada:**
```json
{
  "message": "Referência gerada com sucesso.",
  "payment_details": {
    "entidade": "12345",
    "referencia": "123456789",
    "montante": "2500.00"
  }
}
```

### Webhook de Confirmação (Uso da Proxypay/Agregador)
* **Método:** `POST`
* **Endpoint:** `/webhooks/payment-confirmation` *(Público)*
* **Corpo recebido:**
```json
{
  "reference": "123456789"
}
```