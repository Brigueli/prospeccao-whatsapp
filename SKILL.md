# Prospecção WhatsApp

Skill para prospectar empresas que precisam de um site COM SISTEMA (pedido e pagamento online, agendamento, catálogo com pedido) e vender esse site pelo WhatsApp, com envio e conversa pela conta pessoal via WhatsApp Web.

Funciona SÓ no Muse. Não existe versão para Codex.

## A regra do arroba

- Use @ na frente para chamar a skill e qualquer comando.
- Os comandos que funcionam são `@prospectar`, `@enviar`, `@responder`, `@automatizar`, `@mensagem`, `@status`, `@nichos`, `@leads`, `@planilha`, `@mais`, `@descartados`, `@resumo`, `@verificar` e `@help`.
- Os comandos que não funcionam são `/prospectar`, `$prospectar`, `prospectar` sem @ e `quero prospectar` sem @.
- Trate qualquer mensagem sem @ como mensagem normal e a skill não ativa sem o comando.

## Comandos

- Use `@prospectar` para começar uma busca nova de leads no Google Maps.
- Use `@prospectar` com o nicho, a cidade e o que o site precisa ter junto para pular a entrevista.
- Use `@enviar` para mandar as saudações aos leads pela conta pessoal no WhatsApp Web.
- Use `@responder` para monitorar as conversas e responder quem mandar mensagem.
- Use `@automatizar` para rodar tudo em um comando só: criar a lista, conectar o WhatsApp Web e mandar as saudações sozinho, sem parar. Leia as regras completas em [automatizar](references/automatizar.md).
- Use `@mensagem` para ver a mensagem de abordagem fixa da estratégia.
- Use `@status` para ver o status do processo: quem já recebeu, quem respondeu, quem falta e o que está pendente.
- Use `@nichos` para ver a lista dos 50 nichos e escolher um deles.
- Use `@leads` para ver os leads já encontrados na conversa atual.
- Use `@planilha` para gerar de novo a planilha com os leads já encontrados.
- Use `@mais` para buscar mais leads do mesmo nicho na mesma cidade, sem repetir os leads já encontrados.
- Use `@descartados` para ver quem foi descartado na busca atual e o motivo do descarte de cada um.
- Use `@resumo` para ver um resumo curto da busca atual: quantos leads, quantos confirmados, quantos prováveis, quantos para testar e qual é o melhor lead.
- Use `@verificar` para rechecar um lead (ou todos os leads da planilha atual) antes de abordar: site próprio, sistema de pedido e pagamento, WhatsApp e se o lugar ainda está aberto. Leia as regras completas em [verificar](references/verificar.md).
- Use `@help` para ver a lista de todos os comandos com uma explicação curta de cada um.
- Mostre a lista completa de comandos quando o usuário digitar `@help`, a qualquer momento, sem apagar o que já foi feito.

## Comece perguntando (entrevista)

- Comece com `@prospectar` mostrando a lista dos 50 nichos numerados de 1 a 50.
- Deixe o usuário escolher pelo número ou pelo nome do nicho.
- Leia a lista completa em [nichos](references/nichos.md) e nunca invente um nicho novo na hora.
- Depois do nicho, peça para o usuário digitar a cidade e o estado.
- Aceite a cidade e o estado digitados como texto livre, como São Paulo SP ou Mogi das Cruzes SP.
- Nunca escolha a cidade sozinho e nunca use a localização do usuário sem ele digitar.
- Depois da cidade, pergunte O QUE O SITE PRECISA TER para esse nicho. As opções dependem do nicho:
  - Lanchonetes, restaurantes, pizzarias, hamburguerias, padarias, confeitarias, açaíterias, bares, cafeterias, farmácias: site com pedido e pagamento online (o cliente faz o pedido e paga direto no site, só a entrega fica fora).
  - Barbearias, salões, clínicas, dentistas, psicólogos, fisioterapia, nutricionistas, estética, veterinários, pet shops, manicures, tatuagem, oficinas, lava-rápidos, auto elétricas, dedetizadoras: site com sistema de agendamento online.
  - Lojas de roupas, lojas, floriculturas, óticas, gráficas: site com catálogo e pedido online.
  - Imobiliárias, advocacia, contabilidade, arquitetos, construtoras, marcenarias, fotógrafos: site com pedido de orçamento online e portfólio.
  - Outros nichos: pergunte ao usuário o que o site precisa ter e use a resposta dele.
- Se o usuário já der nicho, cidade e o que o site precisa ter no comando, pule a entrevista e vá direto para a busca.
- Se o usuário responder só parte das perguntas, trabalhe com o que ele deu e pergunte só o que falta.

## A ideia da estratégia (o que muda em relação à prospecção comum)

- O alvo NÃO é só quem não tem site. O alvo é quem NÃO TEM O SISTEMA que o site precisa ter, mesmo que tenha um site simples.
- Quem vende só por iFood, WhatsApp, telefone ou balcão QUALIFICA. iFood e WhatsApp NÃO contam como sistema próprio: eles são o argumento de venda (site próprio = sem taxa por pedido).
- Quem já tem site ou aplicativo próprio COM pedido e pagamento online é DESCARTADO.
- O motivo de cada lead registra COMO ela vende hoje (iFood, WhatsApp, telefone, balcão ou uma combinação).
- A abordagem vende a prévia do site com o sistema, sem compromisso e gratuita. Nunca prometa preço, prazo, nem envie prévia, arquivo ou link antes do lead pedir.

## Os 5 passos da busca

- Faça os 5 passos abaixo em ordem em toda busca e nunca pule um deles.
- Use o método do Maps primeiro: priorize quem no Google Maps não tem botão de site e tem botão de WhatsApp. Leia o método completo em [método do Maps](#método-do-maps-sem-site-e-com-botão-de-whatsapp) antes de começar.
- Busque o nicho na cidade INTEIRA no Maps e no Google, com várias buscas diferentes, e junte os resultados de todas as fontes.
- Descarte quem já tem site próprio OU quem já tem sistema de pedido e pagamento (ou de agendamento, conforme o que o site precisa ter). Fique só com quem não tem o sistema.
- Fique só com quem tem celular ou WhatsApp e descarte quem só tem telefone fixo sem celular publicado.
- Marque como WhatsApp confirmado só quando a própria empresa publica o número como WhatsApp.
- Avise quando o número está em formato antigo ou incompleto e peça para testar antes de mandar mensagem.
- Entregue endereço, telefone, link do WhatsApp, como a empresa vende hoje e o motivo de ser um bom lead para cada lead da lista.

## Método do Maps: sem site e com botão de WhatsApp

- Antes de abrir qualquer outro site, filtre no Google Maps: abra a ficha de cada empresa do nicho na cidade e olhe os botões de contato da ficha.
- Prioridade máxima: ficha **sem botão de site e com botão de WhatsApp**. É o lead ideal: a empresa não tem site próprio e já usa WhatsApp para atender.
- O botão de WhatsApp na ficha do Google Maps é publicado pela própria empresa no perfil dela (Google Business Profile). Por isso ele conta como prova publicada pela empresa: marque **WhatsApp confirmado** e escreva na Fonte "Google Maps — botão de WhatsApp no perfil da empresa".
- Se a ficha tem botão de site, abra o link e confira o que o site faz: domínio da empresa com pedido e pagamento online (carrinho com Pix ou cartão) ou plataforma de pedido (Anota.ai, Goomer, Neemo, ola.click, cardapiodigital.io, Menudino, Hubt e parecidas) é sistema próprio e o lead é descartado. Site simples sem pedido e sem pagamento NÃO descarta: o lead qualifica, porque o que falta é o sistema. Instagram, Facebook, Linktree e página de pedido de terceiros (iFood e parecidos) não são site próprio nem sistema próprio.
- Se a ficha não tem botão de WhatsApp mas publica um celular, o lead entra como **WhatsApp provável** e a confirmação segue a regra normal, com prova publicada pela empresa no Instagram, no perfil do Google ou em outro lugar.
- Se a ficha só tem telefone fixo e nenhum celular, descarte o lead.
- Use `places details` com o place_id para confirmar endereço, telefone e os botões de contato de quem não tem site listado.
- Mesmo com o filtro do Maps, faça no mínimo 4 buscas diferentes na cidade INTEIRA e junte os resultados, porque nem toda ficha mostra os botões certos na busca.

## Descarte de quem tem site próprio ou sistema

- Considere site próprio um domínio da empresa, como nomedaempresa.com.br.
- Considere sistema próprio: site ou aplicativo da empresa com pedido e pagamento online (carrinho com Pix ou cartão), ou plataforma de pedido contratada pela empresa (Anota.ai, Goomer, Neemo, ola.click, cardapiodigital.io, Menudino, Hubt e parecidas).
- Não considere sistema próprio: iFood, WhatsApp, telefone, balcão, Instagram, Facebook, Linktree ou perfil no Google. Quem vende só por esses canais QUALIFICA.
- Site simples sem pedido e sem pagamento NÃO descarta o lead: o lead qualifica, porque o que falta é o sistema. Anote no motivo que o site é simples e sem sistema.
- **Verifique a MARCA, não só a ficha do Maps: antes de marcar "Não" em site próprio, busque "[nome da empresa] site oficial" e "[nome da empresa] franquia". Se a marca for franquia ou rede com site corporativo (como Oggi oggisorvetes.com.br, Chiquinho chiquinho.com.br, Oh Delícia ohdeliciaacai.com.br, The Best Açaí thebestacai.com.br), a unidade NÃO é um lead sem site: marque "Site da rede" com o endereço do site da rede, deixe no fim da lista com a ressalva de que a decisão de site passa pela franqueadora, e nunca coloque no topo nem como "Não".**
- Rede com várias filiais: a decisão de site é da matriz. Anote o aviso no motivo e deixe o usuário decidir se aborda.
- Registre o site ou o sistema encontrado em cada lead descartado, para o usuário conferir depois.

## Verificação do WhatsApp

- Leia as regras completas em [verificação do WhatsApp](references/verificacao-whatsapp.md).
- Marque WhatsApp confirmado só com prova publicada pela própria empresa.
- Considere prova um post da empresa que diz WhatsApp e mostra o número, a bio do Instagram com o número, o botão de WhatsApp no perfil do Google ou o site da empresa com o número de WhatsApp.
- Marque WhatsApp provável quando o número é celular e não há prova publicada pela empresa.
- Nunca marque WhatsApp confirmado só porque o número é celular ou porque o link wa.me abre.
- Use o caso da MultiTravel Mogi como exemplo de prova e a MultiTravel publicou o número 11 99662-8511 como WhatsApp no Instagram em 19 de outubro de 2026.
- Avise quando o número é fixo e não há celular publicado e descarte esse lead da lista final.

## Aviso de número antigo ou incompleto

- Confira o formato de todo telefone antes de entregar a planilha.
- Considere formato certo o celular com DDD e 9 dígitos começando com 9, como 11 99662-8511.
- Considere formato antigo o número com 8 dígitos, como 11 9888-9838, e o número com DDD e 8 dígitos sem o 9 na frente.
- Escreva o número exatamente como a fonte mostrou e escreva ao lado a versão para testar com o 9 na frente.
- Nunca invente o dígito que falta e nunca apresente a versão testada como se fosse o número confirmado.
- Avise no campo de observação da planilha que o número precisa de teste no WhatsApp antes do contato.

## Busca na cidade INTEIRA

- A busca cobre a cidade INTEIRA que o usuário digitou, nunca só o centro e nunca só a primeira página de resultados.
- Nunca pare na primeira busca: faça no mínimo 4 buscas diferentes antes de fechar a lista.
- Varie as buscas em cada rodada: o nicho com a cidade, o nicho com "centro" e a cidade, o nicho com "delivery" e a cidade, o nicho com "bairro" e a cidade, e variações do nome do nicho, como sinônimos e o nome no singular e no plural.
- Busque também por bairros e regiões da cidade quando souber os nomes deles, e por ruas e avenidas movimentadas, para alcançar quem não aparece na busca geral.
- Busque também em listas locais, como TeleListas, Guia Fácil, Apontador, Lista Mais e Restaurant Guru, quando o Maps trouxer poucos lugares.
- Junte os resultados de todas as buscas e tire os repetidos pelo nome, pelo telefone e pelo endereço antes de montar a lista.
- Mire no MÁXIMO de leads que conseguir encontrar: não pare em 10. Continue com buscas novas (outros bairros, variações do nome do nicho, listas locais, Instagram, iFood) até as buscas pararem de trazer nomes novos. Só entregue menos quando a cidade realmente não tiver mais empresas do nicho sem sistema.
- Busque só quem está ABERTO AGORA no horário da busca, salvo se o usuário pedir outro filtro. Confira o horário de funcionamento na ficha do Maps e descarte quem está fechado de forma permanente.
- Use `places details` com o place_id para confirmar endereço, telefone e links de quem não tem site listado.
- Nomeie só lugares que uma ferramenta devolveu e nunca invente um lugar.
- Guarde a lista de descartados com o motivo de cada um, para o comando `@descartados` mostrar depois.

## Exclusão de quem já foi entregue

- Antes de qualquer busca nova (`@prospectar` ou `@mais`), gere a lista de exclusão com um script a partir das planilhas já entregues desse nicho e dessa cidade, e nunca traga de volta um telefone já entregue ou já abordado.
- **Nunca digite a lista de exclusão à mão no pedido da busca.** Gere com script e escreva num arquivo JSON que a busca lê, ou cole a saída exata do script. Listas digitadas à mão já tiveram erros de digitação e telefones faltando.
- Leia a planilha e a seção "Já falei — removidos da lista" da aba Como foi feita a busca antes de buscar, e nunca traga de volta um lead removido.
- Guarde o arquivo de exclusão em `~/workspace/your_files/prospeccao-leads/` com o nome `exclusao-<nicho>-<cidade>.json`.

## Score do lead (0 a 100)

- Calcule o score de cada lead com a fórmula da API própria, no momento da leitura, e nunca grave o score na base. Leia a fórmula completa em [score](references/score.md).
- Resumo da fórmula: geral = arredondar(0,4 x contato + 0,3 x presença + 0,3 x cadastro). Contato: Sim 100, Provável 65, Testar número 35. Presença: Maps 20 + Instagram 40 + histórico 20 + outro canal 20. Cadastro: nome 20, endereço com número 20, telefone com 10 dígitos ou mais 20, nicho e cidade 10, motivo 15, fonte e data da busca 15.
- Potencial: 80 ou mais ALTO, 65 a 79 MÉDIO, menos de 65 BAIXO.
- Ordene a planilha por score, do maior para o menor. Em empate, pela maior nota no Google.

## A saída é planilha

- Entregue o resultado sempre em planilha e nunca entregue só a lista no chat.
- Leia as colunas, o nome do arquivo e a entrega em [planilha](references/planilha.md).
- Coloque na planilha nome, nicho, cidade e estado, endereço, telefone, link do WhatsApp, site próprio, sistema de pedido e pagamento, WhatsApp confirmado, como vende hoje, motivo de ser bom lead, fonte, data da busca, Score e Já falei?, nesta ordem.
- Monte o link do WhatsApp com a saudação pré-preenchida conforme o horário em que o usuário vai enviar: de manhã `Olá! Bom dia! Tudo bem?`, à tarde `Olá! Boa tarde! Tudo bem?`, à noite `Olá! Boa noite! Tudo bem?`. A saudação do link é só a saudação, sem o nome da empresa e sem a abordagem.
- Ordene a planilha com WhatsApp confirmado primeiro, depois WhatsApp provável e por último os números para testar. Dentro de cada grupo, por score.
- Guarde a planilha em `~/workspace/your_files/prospeccao-leads/` com o nome do nicho e da cidade.
- Escreva no chat um resumo curto com o melhor lead, quantos leads a planilha tem e quantos foram descartados por já terem sistema.

## Mensagem de abordagem (fixa)

- A mensagem de abordagem é FIXA e só vai DEPOIS que o lead responder à saudação. Leia o texto exato em [mensagem](references/mensagem.md).
- Texto fixo (a saudação segue o relógio — Bom dia, Boa tarde ou Boa noite): "Olá! [Bom dia/Boa tarde/Boa noite]. Queria saber se vocês teriam o interesse de uma prévia de um site com pedido e pagamento online para vocês! Sem compromisso e gratuita. O cliente faz o pedido e paga direto no site de vocês, sem taxa por pedido — só a entrega fica fora."
- Para nichos de agendamento, troque "pedido e pagamento online" por "agendamento online" e "o cliente faz o pedido e paga direto no site" por "o cliente agenda direto no site".
- A mensagem NÃO afirma que o lead vende por iFood ou WhatsApp: vários vendem só no balcão ou por telefone. O motivo do lead diz como ele vende hoje, e a conversa usa isso quando for natural.
- Nunca mande a abordagem para quem não respondeu à saudação. Nunca mande a abordagem junto com a saudação.

## Envio pela conta pessoal no WhatsApp Web

- O `@enviar` manda as saudações pela conta pessoal do usuário no WhatsApp Web, com QR Code escaneado por ele. Leia as regras completas em [enviar](references/enviar.md).
- Regras fixas do envio:
  - 1 mensagem a cada 10 minutos, no máximo.
  - A saudação VARIA a cada pessoa DENTRO DA MESMA LISTA: nunca o mesmo texto exato duas vezes na mesma rodada. Depois que TODAS as saudações da lista forem enviadas, a próxima lista pode copiar e reusar as mesmas saudações. Exemplos: "Olá! Boa noite, tudo bem?", "Olá! Boa noite!! Tudo bem??", "Boa noite! Tudo bem?", "Olá, boa noite! Tudo certo por aí?", "Oi! Boa noite, tudo bem?", "Boa noite!! Tudo bem?".
  - Antes de mandar, verifique o PERFIL DO WHATSAPP do contato (painel "Dados do contato"): conta comercial, foto, descrição, categoria. Se o perfil não mostrar nada do local (perfil pessoal, sem foto, sem nome, sem descrição), NÃO envie e avise o usuário.
  - SÓ MANDE PARA CONTA COMERCIAL: o perfil tem que ser a conta do estabelecimento. Perfil pessoal (foto de rosto de pessoa, selfie, sem nome do local, sem descrição do negócio) NÃO recebe mensagem, mesmo que o número seja o do lead. Se o perfil é de uma pessoa e não do local, pule o lead e avise o usuário.
  - Antes de mandar, verifique se o local tem site ou aplicativo COM pedido e pagamento online. Se tiver, NÃO envie e avise o usuário.
  - Trabalhe direto na lista de conversas do WhatsApp Web, clicando no nome do contato. NÃO use links wa.me ou api.whatsapp.com com número. Contato novo se acha buscando pelo NOME dentro do WhatsApp Web. Se o contato NÃO aparecer na busca por nome (não é contato salvo e não tem conversa), abra o chat pelo campo "Número de telefone" DENTRO do próprio WhatsApp Web, na tela "Nova conversa" — nunca por link wa.me e nunca colando número fora do WhatsApp. Depois de abrir o chat, confira o perfil antes de mandar, como sempre.
  - Envie primeiro só para os leads com WhatsApp confirmado (Sim), salvo se o usuário pedir outros.
- Aviso honesto que o usuário já aceitou: envio frio pela conta pessoal pode levar a bloqueio do número. O ritmo de 1 a cada 10 minutos e a saudação variada diminuem o risco, mas não eliminam. O usuário dispensou a regra da API oficial do WhatsApp Business para o envio dele e assumiu o risco.
- A API oficial do WhatsApp Business continua sendo a opção segura para volume maior. Leia as regras em [automatizar](references/automatizar.md) se o usuário quiser migrar o envio para lá.

## Quando a lista acabar, crie uma nova sozinho

- Quando TERMINAR DE PROSPECTAR a lista atual (todas as saudações enviadas ou todos os leads pulados pela verificação), NÃO espere as respostas: crie uma lista nova sozinho e continue prospectando. Não interessa se alguém respondeu ou não — a lista nova não espera a resposta da lista velha.
- Se alguém da lista anterior responder depois, o monitoramento (`@responder`) responde normalmente. Uma coisa não espera a outra: prospectar continua e responder continua, em paralelo.
- Escolha os nichos da lista nova por dois critérios: (1) o HORÁRIO — nichos do horário em que a busca vai rodar (de manhã: clínicas, dentistas, psicólogos, fisioterapia, imobiliárias, advocacia, contabilidade, arquitetos, farmácias, óticas, pet shops, lojas; depois das 15h e à noite: lanchonetes, hamburguerias, pizzarias, bares, açaíterias, salões, barbearias, academias); (2) o que faz mais sentido para o SISTEMA que o usuário vende — só nichos em que o site com sistema resolve um problema real do negócio.
- Avise o usuário no chat qual nicho e cidade a lista nova cobre, quantos leads ela tem e qual é o melhor lead, e siga o envio com as mesmas regras (1 a cada 10 min, saudação variada, verificação do perfil, bolinha verde).
- A mensagem de abordagem MUDA por nicho: use a versão certa para cada nicho (pedido e pagamento para comidas, agendamento para serviços, catálogo para lojas, orçamento para profissionais). Nunca use a mensagem de um nicho em outro. Leia a tabela em [mensagem](references/mensagem.md).

## Responder quem mandar mensagem

- O `@responder` monitora a lista de conversas do WhatsApp Web e responde quem mandar mensagem. Leia as regras completas em [responder](references/responder.md).
- Regras fixas da conversa:
  - Responda os chats COM A BOLINHA VERDE (mensagem não lida). É só isso: apareceu a notificação, responda. Não pesquise número nenhum.
  - NUNCA repita a saudação: se a pessoa já disse "boa noite", não diga "boa noite" de novo nem pergunte "tudo bem por aí?". Continue a conversa a partir do que ela falou.
  - Humanize e pense na resposta conforme o que a pessoa falar: leia o que ela escreveu e responda àquilo. Se ela perguntou algo, responda aquilo. Se demonstrou interesse, avance com naturalidade. Se ficou na dúvida, tire a dúvida com calma. Se foi curta, seja curto também. Se foi simpática, seja simpático de volta. Nada de resposta genérica.
  - Converse como o dono da conta falaria: português natural, informal, frases curtas, sem cara de texto pronto.
  - A abordagem da prévia vai no momento certo da conversa, depois que o lead responder e mostrar abertura. Nunca junto com a saudação e nunca antes dele responder.
  - Nunca prometa preço, prazo, nem envie prévia, arquivo ou link.
  - Pedido de ligação, reunião ou contato direto vai para o dono decidir: avise o usuário e não marque nada sozinho.
  - "Não tenho interesse" = agradecer e encerrar, sem insistir.
  - Se quem responder for um BOT (resposta automática, mensagem de boas-vindas, cardápio, link de pedido): não converse com o bot e não faça pedido. Diga que quer falar com um funcionário ou atendente, por exemplo: "Olá! Teria como falar com um funcionário, por favor?" Aguarde o humano responder e só então mande a abordagem (e só se o lead não tiver sistema).
  - Se o lead confirmar que é o estabelecimento e mostrar interesse, leve a conversa para a abordagem da prévia. Se o contato não for o estabelecimento, agradeça e encerre.
- O usuário pode assumir a conversa a qualquer momento no próprio celular ou navegador. Quando ele assumir, não mande mais nada naquela conversa até ele dizer.

## Regras de escrita em TODAS as mensagens

- NUNCA use emoji em nenhuma mensagem enviada a um lead. Nenhum emoji, em nenhuma situação.
- NUNCA use "-" (hífen ou traço) nas mensagens. Não use traço como pontuação, separador ou enfeite em nenhum texto enviado.
- As duas regras valem para saudações, respostas e abordagem, a partir de hoje, sem exceção.
- Vale também para as mensagens da planilha: os links wa.me carregam só a saudação, que nunca tem emoji nem traço.

## Coluna Já falei? — quem você já abordou sai da lista

- Toda planilha tem a coluna **Já falei?** como última coluna, com a caixinha vazia em todos os leads novos.
- Quando o usuário já falou com uma empresa, avise no chat (como "já falei com o My Sorvetes") ou marque a caixinha na planilha: o agente **remove a linha dela da aba Leads**. A lista ativa só tem quem ainda não foi abordado.
- O lead removido não some para sempre: o agente anota o nome e o telefone dele na aba "Como foi feita a busca", numa seção **"Já falei — removidos da lista"**, com a data em que foi removido.
- Antes de qualquer busca nova (`@prospectar` ou `@mais`) do mesmo nicho e da mesma cidade, o agente lê a planilha e a seção "Já falei" e **nunca traz de volta um lead removido**.

## Verificar, mais, descartados, resumo e status

- Quando o usuário digitar `@verificar` com o nome de um lead, recheque só esse lead: busque o site oficial e a franquia da marca, confira se tem sistema de pedido e pagamento (ou agendamento), confira a prova do WhatsApp, confira se o lugar ainda está aberto e passe o checklist de novo. Depois atualize a planilha: corrija o site para "Site da rede" se for franquia, corrija o status do WhatsApp se a prova mudou, tire o lead da lista se fechou ou se ganhou site próprio ou sistema, ou mova o lead para "Quase qualificados" se perdeu algum item do checklist. Mostre no chat o que mudou.
- Quando o usuário digitar `@verificar todos`, faça o mesmo para todos os leads da planilha atual, um por um, e entregue um resumo do que mudou.
- Quando o usuário digitar `@mais`, leia primeiro a planilha que já existe para esse nicho e essa cidade, anote quem está na seção "Já falei — removidos da lista" da aba Como foi feita a busca e nunca traga esses leads de volta. Depois busque mais leads do mesmo nicho na mesma cidade, com buscas novas que ainda não foram feitas, sem repetir nenhum lead já encontrado, e acrescente os novos na planilha.
- Quando o usuário digitar `@descartados`, mostre no chat quem foi descartado na busca atual, com o motivo de cada descarte, como site próprio, já tem sistema, só telefone fixo ou fechado.
- Quando o usuário digitar `@resumo`, mostre no chat quantos leads a busca atual tem, quantos confirmados, quantos prováveis, quantos para testar, quantos foram descartados por já terem sistema e qual é o melhor lead, com o telefone dele.
- Quando o usuário digitar `@status`, mostre no chat o status do processo de envio e conversa: para cada lead da lista atual, se a saudação já foi enviada (com o texto e a hora), se ele respondeu (com o que disse), se a abordagem já foi enviada, se a conversa foi encerrada e o que falta fazer. Não invente status: só o que foi verificado na lista de conversas do WhatsApp Web.

## Available connectors

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for place search results, rich details, photos and identifying a place from a photo.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Maps](https://maps.google.com/) for finding businesses by niche and city and for checking phone, address and website.

- [TeleListas](https://www.telelistas.net/) for finding small businesses by niche and city when Maps returns few results.

- [Guia Fácil](https://guiafacil.com/) for finding small businesses by niche and city when Maps returns few results.

## Alternatives for better results

- Busque em uma cidade vizinha quando a cidade pedida trouxer poucos leads sem sistema.
- Busque um nicho parecido da lista de 50 quando o nicho pedido trouxer poucos leads sem sistema.
- Refaça a busca em outro dia quando muitos números estiverem desatualizados e avise o usuário.
