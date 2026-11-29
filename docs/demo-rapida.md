# Cola rápida — demo do Mercadinho Seridó

**Duração:** 5–8 minutos. **Backup:** `slides.pdf` (10 páginas) e o site publicado.

## Antes de apresentar

- [ ] App aberto (local ou GitHub Pages).
- [ ] **Produtos → Carregar exemplo** (ou janela anônima) para começar do exemplo.
- [ ] Conferir: Compras **R$ 2.350,10**; Arroz **5,6 AUTO / 37 un / R$ 832,50**.
- [ ] Slides e PDF abertos em outra aba.

## Números de referência (exemplo em 28/11/2026)

| Indicador | Valor |
|---|---|
| Compras | **R$ 2.350,10** |
| Arroz: previsão / segurança / compra | **39,1 un / 5,6 un / 37 un** |
| Custo do arroz | **R$ 832,50** |
| Semana | **R$ 3.555,50** |
| Mês | **R$ 14.496,90** |
| Ano | **R$ 158.168,40** |
| Dia (28/11/2026) | **R$ 621,90** |
| Testes | **77** |

> O dia, o mês e o ano são **visões** do exemplo; o app abre no dia de hoje. Use o valor que aparecer na tela. A decisão está na semana: **Compras** e a **semana** são os números que importam.

## Roteiro de 5 passos

### 1. Compras — a decisão (1 min)

- Abra **Compras**.
- Mostre o total **R$ 2.350,10**, a lista e a coluna **Segurança**.
- Aponte **Cobertura de segurança = 1 dia** e o Arroz **5,6 AUTO → 37 un → R$ 832,50**.
- Frase: “A compra cobre a semana prevista + 1 dia de segurança.”
- Opcional: mude a cobertura para **2** (total **R$ 2.733,16**) e volte para **1**.

### 2. Previsão — por que (1 min 30)

- Abra **Previsão**.
- Mostre o **gráfico único de 52 + 1** e o seletor de produto.
- Aponte o método **Automático** e a tabela de erro (DAM/EPAM).
- Frase: “O método é escolhido pelo menor DAM; o erro fica na tela.”
- Opcional: troque para **Arroz** e mostre a próxima semana.

### 3. Vendas — o dado (1 min)

- Abra **Vendas**.
- Mostre o dia de hoje e os 10 produtos.
- Alterne **Dia / Semana / Mês / Ano** e leia os totais na tela.
- Frase: “O período é visão; a decisão é semanal.”

### 4. Produtos — o controle (40 s)

- Abra **Produtos**.
- Mostre **Estoque de segurança manual** e a ajuda **0 = automático**.
- Mostre **Carregar exemplo** e **Limpar dados**.
- Frase: “O dono mantém o controle; o app sugere.”

### 5. Fechamento (30 s)

- Volte para **Compras**.
- Reforce: “Uma decisão, uma semana; o dono decide a compra final.”
- Mostre o link do app e abra para perguntas.

## Plano B

- Se o app falhar: use o **slides.pdf** ou o site publicado.
- Se os números estiverem estranhos: **Produtos → Carregar exemplo** e recarregue.
- Se o navegador estiver com cache: **Ctrl+Shift+R**.
- Se a cobertura estiver em 2: volte para **1** antes de mostrar o total.

## Se perguntarem

- **Por que semanal?** É a rotina de compra do mercadinho; o dia é a fonte, a semana é a decisão.
- **Por que 1 dia de segurança?** É uma política explícita e ajustável (1–7 dias); não é uma garantia. Para lead time, 2–3 dias podem ser mais prudentes.
- **O que é DAM (MAE)?** Desvio absoluto médio = erro médio absoluto: a média de `|previsto − real|` no backtest de 4 semanas. Não é intervalo de previsão.
- **O backtest é rolling?** Não: ele segura as últimas 4 semanas e prevê as 4 a partir de um corte; a previsão exibida é a próxima semana. O DAM/EPAM mostrado vem desse teste de 4 passos; rolling 1-passo é evolução P1.
- **O app prevê 4 semanas?** Não. A decisão é semanal; o backtest de 4 semanas é um teste conservador, não o horizonte da compra.
- **4 semanas à frente é realista?** Como planejamento mensal, sim, com ressalvas; para a decisão semanal, não é o horizonte do MVP. Exigiria intervalo de previsão e validação por horizonte.
- **Por que janela 4 e alfa 0,3?** São fixos no automático; o manual permite janela 1–12 e alfa 0,05–0,95. O material sugere testar vários `k`; o manual cobre isso.
- **E EQM/REQM?** O app usa DAM/EPAM; EQM/REQM penalizam mais os erros grandes e ficam como evolução.
- **Por que não AHP?** No legado, o AHP escolhia fornecedor (multicritério). Aqui a decisão é single-criterion: quanto comprar de cada produto.
- **Que regressão é essa?** Tendência linear no tempo (uma variável: semana); não é a regressão causal da aula 11.
- **É um PDV/ERP?** Não; é uma camada de decisão. O caixa/ERP continua separado.
