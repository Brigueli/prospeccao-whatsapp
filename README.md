# Prospecção WhatsApp

Skill para prospectar empresas que precisam de um site COM SISTEMA (pedido e pagamento online, agendamento, catálogo com pedido) e vender esse site pelo WhatsApp, com envio e conversa pela conta pessoal via WhatsApp Web.

Funciona SÓ no Muse.

## Comandos

Todos os comandos só funcionam com `@` na frente.

- `@prospectar` — começa uma busca nova de leads no Google Maps
- `@enviar` — manda as saudações aos leads pela conta pessoal no WhatsApp Web
- `@responder` — monitora as conversas e responde quem mandar mensagem
- `@mensagem` — mostra a mensagem de abordagem fixa da estratégia
- `@status` — mostra o status do processo: quem já recebeu, quem respondeu, quem falta
- `@nichos` — mostra a lista dos 50 nichos
- `@leads` — mostra os leads já encontrados na conversa atual
- `@planilha` — gera de novo a planilha com os leads já encontrados
- `@mais` — busca mais leads do mesmo nicho na mesma cidade, sem repetir os já encontrados
- `@descartados` — mostra quem foi descartado e o motivo de cada descarte
- `@resumo` — mostra o resumo da busca atual
- `@verificar` — recheca um lead ou todos os leads antes de abordar
- `@help` — mostra todos os comandos

## Como funciona

1. `@prospectar` mostra os 50 nichos numerados de 1 a 50.
2. Você escolhe o nicho pelo número ou pelo nome.
3. Você digita a cidade e o estado.
4. Você diz o que o site precisa ter (pedido e pagamento online, agendamento, catálogo com pedido).
5. A skill busca o nicho na cidade INTEIRA no Google Maps, com no mínimo 4 buscas diferentes, só quem está aberto agora.
6. Descarta quem já tem site próprio OU quem já tem sistema de pedido e pagamento (ou de agendamento).
7. Quem vende só por iFood, WhatsApp, telefone ou balcão QUALIFICA: iFood e WhatsApp não contam como sistema próprio, são o argumento de venda.
8. Fica só com quem tem celular ou WhatsApp.
9. Marca como WhatsApp confirmado só quando a própria empresa publica o número como WhatsApp.
10. Entrega a planilha com endereço, telefone, link do WhatsApp, como a empresa vende hoje, motivo e score.

## Envio e conversa

- `@enviar` manda as saudações pela conta pessoal no WhatsApp Web (QR Code), 1 mensagem a cada 10 minutos, com a saudação variada a cada pessoa.
- Antes de enviar, a skill verifica o PERFIL DO WHATSAPP do contato e se o local tem site ou aplicativo com sistema. Se o perfil não mostrar nada do local ou se tiver sistema, NÃO envia.
- `@responder` monitora a lista de conversas e responde quem mandar mensagem (bolinha verde), sem pesquisar número nenhum, sem repetir a saudação e pensando na resposta conforme o que a pessoa falar.
- A abordagem da prévia vai só depois que o lead responder e mostrar abertura. Nunca prometa preço, prazo, nem envie prévia, arquivo ou link.

## Regras de escrita

Em TODAS as mensagens enviadas a um lead: NUNCA emoji e NUNCA "-" (hífen ou traço).

## Mensagem de abordagem (fixa)

> Olá! [Bom dia/Boa tarde/Boa noite]. Queria saber se vocês teriam o interesse de uma prévia de um site com pedido e pagamento online para vocês! Sem compromisso e gratuita. O cliente faz o pedido e paga direto no site de vocês, sem taxa por pedido — só a entrega fica fora.

Para nichos de agendamento, "pedido e pagamento online" vira "agendamento online".

## Planilha

A planilha tem as colunas: Nome da empresa, Nicho, Cidade e estado, Endereço, Telefone, Link do WhatsApp, Site próprio, Sistema de pedido e pagamento, WhatsApp confirmado, Como vende hoje, Motivo de ser bom lead, Fonte, Data da busca, Score e Já falei?. Ela é formatada com cabeçalho azul-marinho, filtro, linhas alternadas, cores no WhatsApp confirmado (verde, amarelo e vermelho) e abas de Resumo e de Como foi feita a busca.

## Arquivos

- `SKILL.md` — as instruções da skill
- `skill.yaml` — nome, título e descrição da skill
- `references/nichos.md` — os 50 nichos e o que o site precisa ter em cada um
- `references/verificacao-whatsapp.md` — as regras de WhatsApp confirmado e provável
- `references/planilha.md` — as regras da planilha
- `references/mensagem.md` — a mensagem de abordagem fixa
- `references/enviar.md` — as regras do envio pela conta pessoal no WhatsApp Web
- `references/responder.md` — as regras de responder quem mandar mensagem
- `references/score.md` — a fórmula do score 0 a 100
- `references/verificar.md` — as regras de rechecagem antes de abordar
- `references/exclusao.md` — como gerar a lista de exclusão com script
- `references/automatizar.md` — a opção de envio pela API oficial do WhatsApp Business

## Instalação

Copie a pasta `prospeccao_whatsapp` para `~/workspace/custom-skills/` no Muse. Os comandos passam a funcionar com `@` na frente.
