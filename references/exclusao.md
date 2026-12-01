# Lista de exclusão (quem já foi entregue não volta)

## A regra

Antes de qualquer busca nova (`@prospectar` ou `@mais`), gere a lista de exclusão com um script a partir das planilhas já entregues desse nicho e dessa cidade, e nunca traga de volta um telefone já entregue ou já abordado.

**Nunca digite a lista de exclusão à mão no pedido da busca.** Uma lista de exclusão digitada à mão já teve 7 erros de digitação e 6 telefones faltando. Gere sempre com script e use a saída exata do script.

## Como gerar

1. Leia as planilhas já entregues desse nicho e dessa cidade em `~/workspace/your_files/prospeccao-leads/` (arquivo xlsx e planilha do Google).
2. Extraia os telefones da coluna Telefone de todas as abas Leads e da seção "Já falei — removidos da lista" da aba Como foi feita a busca.
3. Normalize cada telefone para só dígitos com DDD (exemplo: 11 96822-9614 vira 11968229614).
4. Escreva o arquivo JSON em `~/workspace/your_files/prospeccao-leads/` com o nome `exclusao-<nicho>-<cidade>.json`, no formato:

```json
{
  "nicho": "lanchonetes",
  "cidade": "São Paulo SP",
  "data": "2026-12-01",
  "telefones": ["11968229614", "11953037032"]
}
```

5. A busca lê esse arquivo e exclui esses telefones antes de entregar a lista.
6. Depois de entregar a lista nova, confira que nenhum telefone da exclusão voltou: compare a lista final com o arquivo, dígito por dígito.

## O que entra na exclusão

- Telefones das planilhas já entregues do mesmo nicho e da mesma cidade.
- Telefones da seção "Já falei — removidos da lista" de qualquer planilha do mesmo nicho e cidade.
- Telefones que o usuário disse que já abordou no chat, mesmo sem planilha.
