# Análise de Vendas de Restaurante

Relatório de vendas para restaurantes, feito em Python com pandas. O objetivo é transformar o histórico de vendas em respostas práticas para o dono do restaurante: o que mais vende, quando o movimento é maior e como o faturamento está evoluindo.

Este projeto usa um dataset **fictício** como demonstração.

📊 **[Abrir o painel interativo](https://datastudio.google.com/reporting/87300381-8d99-42e5-a696-b8ade8004add)**: indicadores, horários de pico, dias da semana, ranking de itens, evolução mensal e canais de venda, com filtros por mês, canal e categoria.

## Principais resultados

| Indicador | Valor |
|---|---|
| Faturamento (ago a out/2026) | **R$ 205.745,00** |
| Pedidos | **4.243** |
| Ticket médio | **R$ 48,49** |
| Crescimento de agosto para outubro | **+13,7%** (+9,5% na média por dia) |

1. **O almoço sustenta o restaurante:** 62,8% do faturamento sai entre 10h e 14h, com pico das 12h às 13h (29,9% do faturamento, numa hora só). O jantar tem um segundo pico, menor, às 19h.
2. **Sexta e sábado são os dias fortes:** o sábado fatura em média R$ 3.783 por dia, o dobro da terça (R$ 1.826).
3. **Três pratos concentram 44% do faturamento:** Marmitex Tradicional, Marmitex Grande e Parmegiana de Frango.
4. **Curva ABC:** 8 dos 18 itens (44%) trazem 79,7% do faturamento. As sobremesas estão todas na classe C.
5. **O delivery já é 37,6% do faturamento**, com ticket médio de R$ 49,66, ligeiramente acima do Salão (R$ 47,29).

### Recomendações

- **Escala e estoque:** reforçar a equipe para o almoço de sexta e sábado, garantir o estoque da feijoada no sábado e nunca deixar faltar os itens da classe A.
- **Terça e quarta:** os dias mais fracos são o melhor alvo para promoções, como um prato do dia com preço especial.
- **Sobremesas:** um combo de prato + sobremesa pode aumentar o ticket médio com pouco custo de operação.
- **Intervalo da tarde:** entre 15h e 16h quase não há vendas (0,4% do faturamento). Vale avaliar se compensa manter o atendimento completo nesse horário.
- **Registro de dados:** padronizar o cadastro dos itens no sistema e conferir registros duplicados quando o sistema travar.

## O problema

Muitos restaurantes pequenos registram as vendas no sistema do caixa, mas não usam esses dados para tomar decisões. Perguntas simples, como "qual prato traz mais dinheiro?" ou "qual dia precisa de mais funcionários?", ficam sem resposta, mesmo com a informação já disponível.

## Os dados

O arquivo [`vendas_restaurante.csv`](vendas_restaurante.csv) traz 3 meses de vendas (agosto a outubro de 2026) de um restaurante que funciona de terça a domingo, com **8.506 linhas** e **10 colunas**.

Cada linha representa **um item dentro de um pedido**. Um mesmo pedido pode ter várias linhas.

| Coluna | Descrição |
|---|---|
| `id_pedido` | Identificador do pedido |
| `data` | Data da venda |
| `hora` | Horário da venda |
| `canal` | Salão, Balcão ou Delivery iFood |
| `item` | Nome do produto |
| `categoria` | Pratos, Bebidas, Porções ou Sobremesas |
| `quantidade` | Quantidade do item no pedido |
| `preco_unitario` | Preço de uma unidade |
| `valor_total` | Quantidade × preço unitário |
| `forma_pagamento` | Como o cliente pagou |

Assim como acontece em dados reais, o dataset tinha problemas de qualidade que precisaram ser tratados antes da análise.

## Perguntas de negócio

1. Quais itens mais vendem e quais mais faturam?
2. Quais dias da semana e horários são mais fortes?
3. Qual é o ticket médio (faturamento dividido pelo número de pedidos)?
4. O faturamento está subindo ou caindo ao longo dos meses?
5. Curva ABC: quais poucos itens trazem a maior parte do faturamento?

## Etapas

- [x] **1. Exploração inicial**: entender a estrutura, os tipos e a qualidade dos dados
- [x] **2. Limpeza**: corrigir os problemas encontrados na exploração
- [x] **3. Análise**: responder às 5 perguntas de negócio
- [x] **4. Painel**: visualização interativa no [Looker Studio (Data Studio)](https://datastudio.google.com/reporting/87300381-8d99-42e5-a696-b8ade8004add)
- [x] **5. Conclusões**: recomendações para o restaurante

Todo o processo, com o código e a explicação de cada decisão, está no notebook [`analise.ipynb`](analise.ipynb).

## Exploração inicial: o que aprendemos

- **Uma linha não é um pedido.** Cada linha é um item, e um pedido tem em média 2 itens. Por isso, o número de pedidos é calculado contando os valores distintos de `id_pedido`, e não as linhas.
- **Esse cuidado muda o resultado.** Se as linhas fossem contadas como pedidos, o ticket médio cairia para cerca de R$ 24, metade do valor real.

## Limpeza dos dados

Regras seguidas: o arquivo original nunca é alterado, cada problema é investigado antes de ser corrigido, e toda correção é verificada.

| Problema | Decisão |
|---|---|
| **Nomes de itens escritos de formas diferentes**: 34 nomes para 18 itens, por espaços sobrando e letras minúsculas (ex.: `'Refrigerante Lata '` e `'refrigerante lata'`) | Remover espaços com `strip()` e corrigir as 8 versões em minúsculo com um dicionário. O `title()` foi descartado porque estragava nomes como "Porção De Calabresa" |
| **Linhas duplicadas**: 6 itens registrados duas vezes, que inflavam o faturamento em R$ 123,00 | Remover as cópias. Como duas unidades de um item ficam numa só linha (`quantidade` = 2), linhas idênticas não são vendas reais |
| **`data` e `hora` como texto** | Converter a `data` para o tipo de data. A `hora` não foi convertida direto, porque o pandas inventaria uma data para completá-la: em vez disso, foi criada a coluna `hora_cheia` (10, 11, ..., 22). Validação: nenhuma venda numa segunda-feira, dia em que o restaurante fecha |
| **15 formas de pagamento vazias** | As linhas foram mantidas, porque as vendas aconteceram. Como cada pedido tem uma única forma de pagamento, 10 foram recuperadas das outras linhas do mesmo pedido, e 1 pelo canal (no iFood, o pagamento é sempre "iFood Online"). Os 4 casos sem nenhuma pista ficaram como "Não informado", em vez de um valor inventado |

Resultado: **8.500 linhas** e nenhum valor vazio. A base limpa está em [`vendas_restaurante_limpo.csv`](vendas_restaurante_limpo.csv), com colunas de apoio para o painel (`dia_semana`, `nome_mes`, `hora_cheia` e `periodo`).

## Limitações

- São só **3 meses** de dados: a tendência de crescimento ainda é inicial e não permite separar crescimento de efeito sazonal.
- O dataset não tem custos, então a análise trata de **faturamento**, e não de lucro.
- Os dados são **fictícios**, criados para demonstração.

## Tecnologias

- Python 3.13
- pandas
- Jupyter Notebook
- Looker Studio / Data Studio (painel interativo, com campos calculados para o ticket médio, a média por dia e a ordem dos dias da semana)

## Como rodar

```bash
git clone https://github.com/LufeCovizzi/analise-vendas-restaurante.git
cd analise-vendas-restaurante
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

Depois, abra o `analise.ipynb` no Jupyter ou no VS Code e execute todas as células em ordem (Run All). O notebook lê o arquivo original e gera o `vendas_restaurante_limpo.csv`.

## Autor

**Luiz Fernando**: 
[GitHub](https://github.com/LufeCovizzi) 
[Linkedin](https://www.linkedin.com/in/luiz-fernando-covizzi/)

