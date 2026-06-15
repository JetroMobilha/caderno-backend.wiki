# Sincronização em Tempo Real (WebSockets & WebRTC)

O sistema utiliza **Laravel Reverb** (Produção) e **Pusher SDK** (Desenvolvimento) para garantir que múltiplos estudantes possam colaborar no mesmo caderno com baixa latência.

## 📡 Canais de Presença
Utilizamos o canal `presence-notebook.{notebookId}` para:
1.  **Sincronização de Traços:** Sempre que uma página é salva, o evento `page.updated` é disparado com o payload dos traços.
2.  **Lista de Utilizadores:** Identificar quem está online no caderno no momento.

## 🤝 Sinalização WebRTC
Para chamadas de áudio/vídeo ou transferências P2P de alta performance, a rota `/api/notebooks/{id}/webrtc/signal` funciona como o servidor de sinalização (Signaling Server), transmitindo Offers, Answers e ICE Candidates.

## Eventos Escutados pelo Flutter:
- `page.updated`: Recebe os dados de `stroke_data`, `header_data` e `footer_data`.
- `webrtc.signal`: Recebe os pacotes de sinalização para estabelecer ligação direta.
