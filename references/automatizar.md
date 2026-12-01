# @automatizar — tudo em um comando só

O `@automatizar` roda o processo inteiro sozinho, em um comando só: cria a lista, conecta o WhatsApp Web e manda as saudações, sem parar. É o comando que o usuário usa quando quer só ligar e deixar rodando.

## Como funciona

1. **Pergunta o que falta (só se faltar):** se o usuário já deu nicho e cidade no comando, pula. Se não deu, pergunta o nicho (ou usa os nichos do horário: de manhã os nichos da manhã, à noite lanchonetes, hamburguerias, pizzarias e outros de comida) e a cidade. Mostra as opções e deixa ele escolher, ou usa os nichos do horário quando ele disser "você escolhe".
2. **Cria a lista:** busca fresca no Google Maps, com os 5 passos normais, filtro "site com sistema", exclusão gerada por script, score e planilha. Leia as regras da busca na SKILL.md.
3. **Abre o WhatsApp Web:** abre web.whatsapp.com e pede para o usuário escanear o QR Code com o celular dele. Só continua depois que a conta conectar.
4. **Manda as saudações sozinho:** 1 mensagem a cada 10 minutos, saudação variada, só para leads com WhatsApp confirmado (Sim), e SÓ depois de verificar o PERFIL DO WHATSAPP de cada contato: tem que ser conta COMERCIAL do estabelecimento. Perfil pessoal (foto de rosto, selfie, sem nome do local, sem descrição do negócio) NÃO recebe mensagem. Se o local tiver site ou aplicativo COM pedido e pagamento online, NÃO envie.
5. **Monitora as respostas:** fica na lista de conversas e responde quem mandar mensagem (bolinha verde), com as regras de conversa da SKILL.md: sem emoji, sem "-", sem repetir a saudação, humanizado, abordagem da prévia só no momento certo e com a versão certa para o nicho.
6. **Quando terminar de prospectar a lista, cria outra sozinho:** não espera as respostas. Terminou o envio da lista, já começa a próxima (nichos do horário + melhor fit para o sistema). Se alguém da lista anterior responder depois, o monitoramento responde em paralelo.

## Regras

- Tudo em um comando: o usuário não precisa digitar `@prospectar`, depois `@enviar`, depois `@responder`. O `@automatizar` faz os três.
- O usuário pode assumir qualquer conversa a qualquer momento no próprio celular. Quando ele assumir, não mande mais nada naquela conversa até ele dizer.
- "Não tenho interesse" ou "Não obrigado" = agradecer e encerrar, sem insistir.
- Nunca prometa preço, prazo, nem envie prévia, arquivo ou link.
- Aviso honesto: envio frio pela conta pessoal pode levar a bloqueio do número. O ritmo de 1 a cada 10 minutos, a saudação variada e o envio só para conta comercial diminuem o risco, mas não eliminam. O usuário já dispensou a regra da API oficial e assumiu o risco.

# Automação pela API oficial do WhatsApp Business

A API oficial é a opção segura para enviar em volume maior. O envio pela conta pessoal (`@enviar` e `@automatizar`) é o padrão desta skill porque o usuário escolheu assim, mas a API oficial continua disponível para quem quiser migrar.

## Regras

- A automação pela API oficial só funciona pela API oficial do WhatsApp Business, a Cloud API da Meta. Nunca use programa não oficial e nunca envie pela conta pessoal do usuário dentro da automação pela API.
- Padrão seguro para começar: no máximo 20 envios por dia, 1 a cada 30 minutos, só em horário comercial, com no mínimo 3 modelos de mensagem diferentes.
- Prospecte os leads com os 5 passos normais, tire os repetidos e monte a fila de envio em planilha, com data e hora, telefone, modelo usado, mensagem final, status e custo estimado.
- Avise o usuário do que falta para ligar a API: empresa verificada na Meta, número exclusivo, app e conta WhatsApp Business, token guardado com segurança, webhook, template aprovado e cartão em BRL. Sem isso, entregue só a fila pronta, e não prometa envio automático.
- Avise o custo: mensagem de marketing para o Brasil custa cerca de R$ 0,3217 por mensagem entregue, então 20 por dia custam cerca de R$ 6,43 por dia em tarifa da Meta.
- Avise o risco: prospecção fria, para quem nunca pediu contato, pode gerar denúncia e queda na qualidade da conta, mesmo na API oficial. Comece pelos leads com WhatsApp confirmado e volume baixo.
- A skill só PREPARA a fila de envio pela API. Ela não envia sozinha pela API.
