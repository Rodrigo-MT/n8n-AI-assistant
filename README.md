# AI para Loja de Bicicletas - Atendente Virtual (Márcia)

Automação no **n8n** que transforma o WhatsApp da sua loja de bicicletas em um atendente 24/7 inteligente chamado **Márcia**.

### O que o workflow faz
- Recebe mensagens dos clientes via WhatsApp (Z-API webhook).
- Márcia (IA com Groq) responde de forma amigável e útil, usando emojis 😊.
- Fornece informações instantâneas:
  - Horário de atendimento: 09:00 às 18:00 (segunda a sábado).
  - Preços aproximados de bicicletas (infantis, adultas, MTB, gravel, speed, marcas Caloi/Specialized).
  - Preços de peças (pneu, freio, quadro, selim, etc.).
  - Política de garantia (90 dias legal + contratual de 1-2 anos para componentes).
- Tenta resolver dúvidas via chat.
- Se não conseguir (após tentativas ou pedido direto), avisa o cliente e pode transferir para atendente humano.

### Tecnologias utilizadas
- n8n (core da automação)
- Z-API (integração WhatsApp)
- Groq + LangChain (IA da Márcia)
- Memória de conversa (mantém contexto)

### Como usar / importar
1. Importe o arquivo `AI para loja de bicicletas. atendente virtual.json` no seu n8n.
2. Configure as credenciais:
   - Z-API (instance ID e token para enviar/receber mensagens)
   - OpenAI ou Groq (para a IA)
3. Substitua os placeholders:
   - `YOUR_ZAPI_INSTANCE_ID` e `YOUR_ZAPI_TOKEN` pelos seus da Z-API.
   - Credenciais da IA (OpenAI/Groq) pelas suas.
4. Configure o webhook na Z-API apontando para o seu n8n (URL: `https://seu-n8n/webhook/whatsapp-webhook`).
5. Ative o workflow e teste enviando mensagens no WhatsApp da loja.

### Observações importantes
- A IA usa um prompt detalhado com preços e garantia — edite se precisar atualizar valores.
- Hospede o n8n em VPS (ex: AWS, Railway) para rodar 24/7.
- Para escalonamento a humano: configure transferência via Z-API (endpoint `/transfer-to-agent`) ou envie alerta para o dono da loja.
