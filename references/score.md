# Score do lead (0 a 100)

O score é calculado no momento da leitura, com a fórmula da API própria de prospecção, e nunca é gravado na base. A fórmula é a mesma da skill prospeccao_leads.

## Fórmula

geral = arredondar(0,4 x contato + 0,3 x presença + 0,3 x cadastro)

## Contato (peso 0,4)

- WhatsApp confirmado (Sim): 100
- WhatsApp provável: 65
- Testar número: 35
- Site da rede no campo de WhatsApp confirmado: 0

## Presença (peso 0,3)

- Ficha no Google Maps: 20
- Instagram próprio com @handle confirmado: 40
- Histórico (avaliações, fotos, movimento no perfil): 20
- Outro canal (Facebook, iFood, avaliações em outro site, seguidores): 20
- Máximo: 100

## Cadastro (peso 0,3)

- Nome da empresa: 20
- Endereço com número: 20 (sem número: 10)
- Telefone com 10 dígitos ou mais: 20 (telefone com menos dígitos: 10)
- Nicho e cidade: 10
- Motivo: 15
- Fonte e data da busca: 15
- Máximo: 100

## Potencial

- 80 ou mais: ALTO
- 65 a 79: MÉDIO
- Menos de 65: BAIXO

## Observações

- Score 100 exige Sim no WhatsApp, presença completa e cadastro completo. Por isso scores altos são raros.
- Só o status Provável no WhatsApp limita o score a no máximo 86.
- Nunca arredonde o score para cima nem mude o score para parecer melhor. O score é uma medida real: mudar o número mente para quem recebe a lista.
- Exclua da lista de WhatsApp os números fixos (10 dígitos começando com 2, 3, 4 ou 5): fixo não é WhatsApp, mesmo com score alto.
