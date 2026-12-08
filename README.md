# Dray — assistente para WhatsApp com n8n

Dray é um projeto de automação que recebe pedidos no WhatsApp, encaminha perguntas e comandos a um fluxo n8n e devolve a resposta no mesmo chat. Também pode gerar arquivos editáveis de Excel, Word e PowerPoint.

**Autoria e criação: Criador do Dray.**

![Fluxo do Dray, do WhatsApp à entrega da resposta](fluxo-dray.png)

## O que o Dray faz

- Responde a mensagens diretas e, em grupos, exige uma menção real ao bot.
- Separa perguntas gerais de comandos de tarefas. A IA responde às perguntas. Comandos operacionais seguem regras explícitas do fluxo.
- Gera arquivos editáveis `.xlsx`, `.docx` e `.pptx` a partir de descrições curtas.
- Permite configurar consultas a fontes públicas, um glossário e avisos programados.

## Como montar

### 1. Preparar o ambiente

Use uma instância do n8n, um ambiente Node.js com suporte a `node:sqlite`, um navegador compatível e uma conta de WhatsApp autorizada para o teste. Na montagem de referência, o nó OpenAI usa **GPT‑5.4 mini**. A geração local usa ExcelJS, docx e PptxGenJS.

### 2. Criar e proteger o webhook no n8n

Crie um fluxo com o nó **Webhook**, método `POST`, caminho `dray` e autenticação **Header Auth**. Gere um segredo exclusivo e configure o cabeçalho como `X-Dray-Key` no webhook e na integração local.

Use um evento com os seguintes campos de exemplo. Os identificadores abaixo são fictícios.

```json
{
  "chatId": "chat-exemplo",
  "senderId": "pessoa-exemplo",
  "messageId": "mensagem-exemplo-01",
  "text": "Qual é a capital do Brasil?",
  "addressed": true,
  "fromMe": false
}
```

### 3. Separar comandos e perguntas

1. Depois do Webhook, use um nó **Code** para validar o evento, reconhecer o tipo de pedido e ignorar mensagens do próprio bot.
2. Use um nó **If** para separar os pedidos de IA dos comandos estruturados.
3. Na rota de IA, use **OpenAI → Message a Model**, com GPT‑5.4 mini. Passe apenas o texto necessário para a pergunta. Na rota estruturada, consulte a base de tarefas ou produza a resposta apropriada.
4. Formate as duas saídas como `{"chatId":"chat-exemplo","reply":"Resposta de exemplo"}`. Configure o webhook para responder quando o último nó terminar e publique o fluxo.

### 4. Vincular o WhatsApp à integração local

O cliente WhatsApp local vincula o dispositivo por QR Code e mantém uma sessão dedicada. Ao receber uma mensagem:

1. Descarte eventos próprios e mensagens de grupo sem a menção real do bot.
2. Envie o evento ao webhook pela URL de produção, com o cabeçalho de autenticação.
3. Confirme que o `chatId` devolvido é o mesmo do evento. Envie a resposta a esse chat.

Use um número com autorização para esse vínculo. Mantenha a sessão em um diretório local privado e o segredo em um cofre ou mecanismo de credenciais do sistema.

### 5. Acrescentar documentos e avisos

Para arquivos, peça à IA um modelo de dados em JSON e valide campos e limites antes de gerar o anexo:

| Pedido | Estrutura de exemplo | Gerador local |
|---|---|---|
| Excel | Colunas e linhas | ExcelJS |
| Word | Título, seções e parágrafos | docx |
| PowerPoint | Títulos e tópicos por slide | PptxGenJS |

Envie o arquivo com o MIME do formato e a extensão correspondente. Para avisos, armazene horário e destino em SQLite. Autorize alterações com o identificador do criador verificado pelo WhatsApp, registre o estado do envio e use um identificador único por agendamento para evitar duplicação. A integração local precisa estar conectada para entregar o aviso no horário.

### 6. Testar antes de colocar em uso

- Confirme uma pergunta simples no privado e uma menção em um grupo de teste.
- Consulte uma tarefa de teste e verifique que a mensagem vai ao chat correto.
- Peça uma planilha, um documento e uma apresentação. Abra cada anexo para conferir se pode ser editado.
- Agende um aviso em um chat de teste e verifique horário, fuso e destinatário.
- Reinicie a integração e valide a reconexão e a persistência da fila.

## Exemplos de pedidos

- “Crie uma planilha de estoque com produto, quantidade e validade.”
- “Faça um documento em Word com um checklist de recebimento.”
- “Monte um PowerPoint de 3 slides sobre organização de tarefas.”
- “Minhas tarefas às 18:30.”

Este repositório documenta a arquitetura e a configuração de referência. Os exemplos usam informações fictícias. E-mails, telefones, chats reais, preços internos, tokens, banco de dados e sessões do WhatsApp ficam fora da publicação.

**Assinado: Criador do Dray.**
