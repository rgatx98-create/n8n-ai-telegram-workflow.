{
  "name": "Telegram AI Workflow Optimizado",
  "nodes": [
    {
      "parameters": {
        "updateMode": "polling",
        "pollingInterval": 1000,
        "botToken": "TU_BOT_TOKEN"
      },
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1,
      "position": [200, 300]
    },
    {
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{$json[\"message\"]}}",
              "operation": "contains",
              "value2": "/img"
            },
            {
              "value1": "={{$json[\"message\"]}}",
              "operation": "contains",
              "value2": "/video_manual"
            }
          ]
        }
      },
      "name": "Switch Tipo Contenido",
      "type": "n8n-nodes-base.switch",
      "typeVersion": 1,
      "position": [450, 300]
    },
    {
      "parameters": {
        "url": "https://miworker.cloudflareworkers.com",
        "method": "POST",
        "jsonParameters": true,
        "bodyParametersJson": "={\"prompt\": \"{{ $json[\"message\"].replace('/img ','') }}\"}"
      },
      "name": "Generar Imagen Worker",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 1,
      "position": [700, 200]
    },
    {
      "parameters": {
        "chatId": "={{$json[\"message\"][\"chat\"][\"id\"]}}",
        "photo": "={{$json[\"image_url\"]}}"
      },
      "name": "Enviar Imagen Telegram",
      "type": "n8n-nodes-base.telegramSendPhoto",
      "typeVersion": 1,
      "position": [950, 200]
    },
    {
      "parameters": {
        "chatId": "={{$json[\"message\"][\"chat\"][\"id\"]}}",
        "text": "Hola! Para generar videos, usa /video_manual y sigue las instrucciones para crear videos manualmente con LunaAI o Vidful."
      },
      "name": "Enviar Instrucción Video Manual",
      "type": "n8n-nodes-base.telegramSendMessage",
      "typeVersion": 1,
      "position": [950, 400]
    },
    {
      "parameters": {
        "url": "https://api.openai.com/v1/chat/completions",
        "method": "POST",
        "jsonParameters": true,
        "bodyParametersJson": "={\"model\":\"gpt-4\",\"messages\":[{\"role\":\"user\",\"content\":\"{{ $json[\"message\"] }}\"}]}",
        "headers": {
          "Authorization": "Bearer TU_OPENAI_API_KEY",
          "Content-Type": "application/json"
        }
      },
      "name": "Chat GPT",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 1,
      "position": [700, 500]
    },
    {
      "parameters": {
        "chatId": "={{$json[\"message\"][\"chat\"][\"id\"]}}",
        "text": "={{$json[\"choices\"][0][\"message\"][\"content\"]}}"
      },
      "name": "Enviar Chat Telegram",
      "type": "n8n-nodes-base.telegramSendMessage",
      "typeVersion": 1,
      "position": [950, 500]
    }
  ],
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "Switch Tipo Contenido",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Switch Tipo Contenido": {
      "main": [
        [
          {
            "node": "Generar Imagen Worker",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Enviar Instrucción Video Manual",
            "type": "main",
            "index": 1
          }
        ],
        [
          {
            "node": "Chat GPT",
            "type": "main",
            "index": 2
          }
        ]
      ]
    },
    "Generar Imagen Worker": {
      "main": [
        [
          {
            "node": "Enviar Imagen Telegram",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Chat GPT": {
      "main": [
        [
          {
            "node": "Enviar Chat Telegram",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}





# n8n-ai-telegram-workflow.
Workflow de n8n para Telegram: genera imágenes AI realistas con Cloudflare Workers y responde mensajes con GPT-4. Comandos: /img &lt;prompt> para imagen, mensajes normales para chat. Fácil de usar, automatizado y preparado para futuras integraciones de video AI. Gratis para pruebas.
