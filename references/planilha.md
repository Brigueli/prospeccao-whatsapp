# Planilha de leads

## Colunas

Crie a planilha com as colunas abaixo, nesta ordem, sem trocar a ordem e sem tirar uma coluna.

1. Nome da empresa
2. Nicho
3. Cidade e estado
4. Endereço
5. Telefone
6. Link do WhatsApp
7. Site próprio
8. Sistema de pedido e pagamento
9. WhatsApp confirmado
10. Como vende hoje
11. Motivo de ser bom lead
12. Fonte
13. Data da busca
14. Score
15. Já falei?

## Coluna Sistema de pedido e pagamento

Escreva "Não tem" quando a empresa não tem site ou aplicativo com pedido e pagamento online (ou com agendamento, conforme o nicho). Escreva o nome da plataforma ou do sistema quando ela já tem (Anota.ai, Goomer, Neemo, site próprio com carrinho, aplicativo próprio). Leads com sistema não entram na aba Leads: vão para a lista de descartados com o motivo "já tem sistema".

## Coluna Como vende hoje

Escreva como a empresa vende hoje, com o que foi verificado nas fontes: iFood, WhatsApp, telefone, balcão, Instagram, ou uma combinação, como "iFood + WhatsApp + balcão". Nunca invente o canal de venda: só o que uma fonte mostrou.

## Coluna Já falei?

Escreva Não em todos os leads novos. Quando o usuário já falou com a empresa, ele avisa no chat ou marca a caixinha na linha dela, direto na planilha, e o agente **remove a linha da aba Leads**. A lista ativa só tem quem ainda não foi abordado. O lead removido é anotado na terceira aba, na seção "Já falei — removidos da lista", com nome, telefone e data da remoção, para nunca voltar em busca nova do mesmo nicho e da mesma cidade: antes de cada `@prospectar` ou `@mais`, leia a planilha e essa seção e exclua quem já foi abordado.

## Preenchimento

Escreva o telefone exatamente como a fonte mostrou, com DDD. Monte o link do WhatsApp como https://wa.me/55 mais DDD mais número sem espaços e sem traço. Depois do número, acrescente `?text=` com a saudação pré-preenchida conforme o horário em que o usuário vai enviar: de manhã `Olá! Bom dia! Tudo bem?`, à tarde `Olá! Boa tarde! Tudo bem?`, à noite `Olá! Boa noite! Tudo bem?`. Tudo codificado para URL (espaço vira %20, letra acentuada codificada, ! vira %21 e ? vira %3F). O link carrega SÓ a saudação, sem o nome da empresa e sem a abordagem. Escreva em Site próprio Sim, Não ou Site da rede. Escreva em WhatsApp confirmado Sim, Provável ou Testar número. Escreva o motivo em uma frase, com o que a empresa vende hoje e o que um site com sistema resolveria. Escreva a fonte com o nome do lugar onde o dado foi achado, como Google Maps, Instagram da empresa ou TeleListas. Escreva a data da busca no formato dia, mês e ano. Escreva o Score calculado pela fórmula em [score](score.md).

## Ordem

Ordene a aba Leads por score, do maior para o menor. Em empate, pela maior nota no Google; persistindo, pelo maior número de avaliações.

## Visual da planilha

Deixe a planilha bonita e fácil de ler, sempre com o mesmo visual abaixo.

- Aba principal chamada Leads, com as 15 colunas nesta ordem.
- Linha de título no topo com o nicho, a cidade e a data da busca, em letras grandes e em negrito.
- Cabeçalho das colunas em negrito, com fundo azul-marinho #1A305A e letras brancas.
- Congele a linha do cabeçalho e aplique filtro em todas as colunas.
- Linhas alternadas com fundo branco e cinza bem claro, para facilitar a leitura.
- Telefone e link do WhatsApp sem quebrar a linha e com a largura certa para caber o conteúdo.
- Coluna WhatsApp confirmado com cor: Sim em verde, Provável em amarelo e Testar número em vermelho.
- Link do WhatsApp clicável, no formato https://wa.me/55 mais DDD mais número, mais `?text=` com a saudação codificada.
- Largura das colunas ajustada ao conteúdo, sem texto cortado: nome e endereço mais largos, telefone e WhatsApp confirmado mais estreitos.
- Coluna Já falei? com caixinha de seleção (checkbox): vazia em todos os leads novos. Quando o usuário já falou com a empresa, o agente remove a linha dela da aba Leads e anota na terceira aba, na seção "Já falei — removidos da lista".
- Segunda aba chamada Resumo, com o total de leads, quantos confirmados, quantos prováveis, quantos para testar, quantos descartados por já terem sistema, quantos já abordados (removidos da lista e anotados na seção "Já falei" da terceira aba) e o nome do melhor lead.
- Terceira aba chamada Como foi feita a busca, com os passos aplicados, as buscas feitas, a lista de descartados com o motivo de cada um e a seção "Já falei — removidos da lista" com quem já foi abordado e saiu da lista.

## Nome do arquivo

Salve a planilha em ~/workspace/your_files/prospeccao-leads/ com o nome leads, traço, nicho em letras minúsculas e com traço no lugar do espaço, traço, cidade em letras minúsculas e com traço no lugar do espaço, traço e a data no formato ano, mês e dia. Entregue o arquivo na mesma mensagem que diz que a busca está pronta.

## Entrega no chat

Escreva no chat um resumo curto com o nome do melhor lead, o telefone dele, quantos leads a planilha tem e quantos foram descartados por já terem sistema. Não cole a planilha inteira no chat.
