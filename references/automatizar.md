# Automação pela API oficial do WhatsApp Business

A API oficial é a opção segura para enviar em volume maior. O envio pela conta pessoal (`@enviar`) é o padrão desta skill porque o usuário escolheu assim, mas a API oficial continua disponível para quem quiser migrar.

## Regras

- A automação só funciona pela API oficial do WhatsApp Business, a Cloud API da Meta. Nunca use programa não oficial e nunca envie pela conta pessoal do usuário dentro da automação.
- Padrão seguro para começar: no máximo 20 envios por dia, 1 a cada 30 minutos, só em horário comercial, com no mínimo 3 modelos de mensagem diferentes.
- Prospecte os leads com os 5 passos normais, tire os repetidos e monte a fila de envio em planilha, com data e hora, telefone, modelo usado, mensagem final, status e custo estimado.
- Avise o usuário do que falta para ligar a API: empresa verificada na Meta, número exclusivo, app e conta WhatsApp Business, token guardado com segurança, webhook, template aprovado e cartão em BRL. Sem isso, entregue só a fila pronta, e não prometa envio automático.
- Avise o custo: mensagem de marketing para o Brasil custa cerca de R$ 0,3217 por mensagem entregue, então 20 por dia custam cerca de R$ 6,43 por dia em tarifa da Meta.
- Avise o risco: prospecção fria, para quem nunca pediu contato, pode gerar denúncia e queda na qualidade da conta, mesmo na API oficial. Comece pelos leads com WhatsApp confirmado e volume baixo.
- A skill só PREPARA a fila de envio. Ela não envia sozinha.
