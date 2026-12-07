# Mercadinho Seridó — SAD de compra semanal

App estático que ajuda o dono de um mercadinho de bairro em Caicó/RN a decidir **quanto comprar de cada produto para a próxima semana**.

É uma **camada de decisão**, não um PDV nem um ERP. O dono continua usando o caixa para as vendas; o app usa o histórico diário de vendas para prever a demanda semanal e sugerir a compra.

- **Usuário:** dono/gestor do mercadinho.
- **Decisão:** quantidade de compra por produto na semana seguinte.
- **Domínio:** reposição de produtos de um pequeno mercadinho.
- **Site:** https://emiyakiritsugu3.github.io/SAD_02/
- **Slides:** `slides.html` e `slides.pdf`

![Tela de Compras: lista sugerida da semana, com previsão, estoque, segurança e custo por produto](slides/img/app-compras.png)

## Como funciona

### 1. Produtos

Cadastre nome, unidade (`un`, `kg` ou `L`), custo, preço, estoque atual e estoque de segurança manual. O custo entra na compra; o preço, na receita por período. **Estoque de segurança 0 = automático:** o app usa 1 dia da previsão (ajustável em Compras).

### 2. Vendas

Lance um dia por vez, com a quantidade vendida de cada produto. O resumo pode ser consultado por **dia, semana, mês ou ano**, com quantidade e receita por produto. O período é só para consulta: a previsão e a compra usam a semana.

### 3. Previsão

A aba **Previsão** mostra o histórico semanal de até 52 semanas, a previsão da próxima semana e o erro do método. O dono escolhe a **semana de referência** no topo e pode trocar o método:

- **Automático:** testa média móvel, suavização exponencial e tendência linear (regressão); escolhe o menor DAM no backtest.
- **Manual:** fixa o método e ajusta a janela da média móvel ou o alfa da suavização.

Um produto selecionável aparece em um gráfico largo, com o histórico e a previsão. As tabelas mostram **todos os produtos**: erro (DAM/EPAM) e a próxima semana. O método escolhido também alimenta a aba Compras.

### 4. Compras

Para cada produto com pelo menos 4 semanas de histórico, o app projeta a próxima semana e calcula:

```text
segurança = estoque de segurança manual > 0
            ? estoque de segurança manual
            : (previsão da próxima semana ÷ 7) × dias de cobertura
necessidade = max(0, previsão da próxima semana + segurança − estoque atual)
sugestão = unidade "un" ? arredonda para cima : arredonda com 1 casa
custo estimado = sugestão × custo unitário
```

A **cobertura de segurança** fica na lista de compras: 1 dia por padrão, ajustável de 1 a 7. Um valor manual no produto (maior que 0) substitui o automático. O total da compra aparece no topo. O estoque é atualizado manualmente pelo dono; o app não controla compras ou vendas como movimentos de estoque.

### Modelos

- Média móvel (janela 4), suavização exponencial (α 0,3) e tendência linear (regressão).
- No automático, a janela é 4 e o alfa é 0,3; o manual permite janela 1–12 e alfa 0,05–0,95.
- Menos de 4 semanas: sem previsão.
- De 4 a 7 semanas: média móvel.
- A partir de 8 semanas: backtest nas últimas 4 semanas e escolha automática pelo menor DAM.
- Gráfico com até 52 semanas + 1 prevista, com um produto selecionável.
- A semana corrente entra no histórico com os dias já lançados; a previsão é revista quando ela fecha.
- “Como o SAD prevê” e a tabela de erro mostram método, DAM, EPAM e backtest.
- DAM/EPAM não são intervalo de previsão; intervalos (`Se`/`t`) ficam fora do MVP.

### Glossário de erro

- **DAM (desvio absoluto médio)** = MAE (*mean absolute error*): média de `|previsto − real|`.
- **EPAM (erro percentual absoluto médio)** = MAPE (*mean absolute percentage error*): média de `|previsto − real| / real`, em %. Semanas com venda real zero são ignoradas; se todas forem zero, o EPAM fica “—”.
- **EQM/REQM** = MSE/RMSE; não usados no MVP.
- **Backtest:** as últimas 4 semanas são separadas, o modelo treina antes delas e prevê; DAM/EPAM medem o erro, não são intervalo de previsão.

Referências do alinhamento: `Sries_Temporais.pdf` (“Medindo acurácia”, “Médias móveis”); `11_-_SAD_-_Analise_de_regressao.pptx.pdf` (“O erro padrão”, “Um intervalo de previsão aproximado/exato”); bibliografia de Turban e Sprague & Watson (`Semana_01`/`Semana_02`); AHP (`Semana_09`).

## Dados de exemplo

Na primeira abertura, o app carrega 10 produtos e as últimas 52 semanas de vendas diárias ilustrativas (até hoje; a semana corrente vai até a data atual), marcadas como **dados de exemplo**. Os produtos do exemplo usam **estoque de segurança 0 (automático, 1 dia da previsão)**. Em **Produtos** é possível:

- **Carregar exemplo** — restaura o conjunto de exemplo.
- **Limpar dados** — apaga produtos e vendas e começa do zero.

Qualquer edição troca o selo para **Histórico de exemplo** — as vendas simuladas continuam no histórico e nas previsões. O selo **Seus dados** só aparece quando não resta nenhum dia do exemplo: depois de **Limpar dados** ou de apagar todos os dias de venda. Os dados ficam no `localStorage` do navegador (`mercadinho-serido:v2`); nada é enviado a servidor. Se o navegador tiver o exemplo antigo de 12 semanas, ele é regenerado com 52 ao carregar; um exemplo editado é preservado e passa a mostrar o selo **Histórico de exemplo**.

## Apresentação, instruções e contato

Duas abas fecham os requisitos de apresentação do trabalho:

- **Sobre** — problema, usuário e decisão apoiada; como o app decide (backtest, DAM, fórmula da necessidade); passo a passo de uso; origem dos dados e limites.
- **Equipe** — integrante, e-mail institucional, instituição e links do app e do repositório.

## Fontes de referência

A série de demonstração é ilustrativa. As referências públicas consultadas para calibrar volumes e preços ao usar dados reais são:

| Fonte | Uso | Link |
|---|---|---|
| IBGE — POF 2017-2018 | Aquisição alimentar domiciliar per capita anual (kg/pessoa/ano), Nordeste | <https://sidra.ibge.gov.br/tabela/8157> |
| DIEESE / Conab — Cesta Básica | Preços médios por produto; Natal, out/2026: R$ 678,05 | <https://www.dieese.org.br/cesta/> |
| IBGE — Censo 2022 | Caicó/RN: 61.146 habitantes | <https://cidades.ibge.gov.br/brasil/rn/caico/panorama> |
| CEASA-RN | Boletim diário de preços de hortifrúti | <https://transparencia.ceasa.rn.gov.br/> |

Consultadas em 07/12/2026.

## Como rodar

Não há build nem dependências de runtime.

```bash
python3 -m http.server 8000
```

Abra:

- App: <http://localhost:8000>
- Slides: <http://localhost:8000/slides.html>
- PDF: `slides.pdf`
- Cola rápida da demo: [`docs/demo-rapida.md`](docs/demo-rapida.md)

## Testes

```bash
npm test
```

**77 testes** com `node:test`, cobrindo estado/persistência, política de cobertura, migração do formato semanal, produtos, dias, série semanal, resumos por período, previsão, compra sugerida, segurança automática/manual e arredondamento. O smoke test manual com Playwright está documentado em [`docs/verificacao.md`](docs/verificacao.md) e cobre as quatro abas originais, o CRUD de produtos, o lançamento diário, os períodos, a previsão 52 + 1, a cobertura de segurança, o override manual, o exemplo/limpar, o backtest, a falha de gravação e o mobile em 360 px. As abas **Sobre** e **Equipe** foram verificadas à parte, em desktop e em 390 px.

## Estrutura

```text
.
├── index.html
├── style.css
├── js/
│   ├── datas.js       # helpers de data compartilhados
│   ├── estado.js      # localStorage, validação e exemplo
│   ├── produtos.js    # cadastro e validação
│   ├── vendas.js      # dias, série semanal e resumos por período
│   ├── previsao.js    # média móvel, SES, regressão e backtest
│   ├── compras.js     # compra sugerida
│   ├── charts.js      # gráfico SVG
│   └── app.js         # interface das 6 abas
├── test/
├── slides.html
├── slides.pdf
├── slides/roteiro.md
├── docs/
│   ├── superpowers/specs/2026-11-27-mercadinho-serido-design.md
│   ├── superpowers/specs/2026-11-27-mercadinho-vendas-diarias-design.md
│   ├── superpowers/specs/2026-11-27-mercadinho-previsao-legado-design.md
│   ├── superpowers/plans/2026-11-27-mercadinho-serido-mvp.md
│   ├── superpowers/plans/2026-11-27-mercadinho-vendas-diarias-mvp.md
│   └── arquivo/       # legado do frigorífico
└── .github/workflows/pages.yml
```

## Limitações e próximos passos

- Estoque manual; o app não é PDV e não importa notas.
- Sem lead time, validade/perecíveis, orçamento ou comparação de fornecedores.
- Sem CSV, multiusuário ou integração com ERP.
- A base de dados diária está pronta para uma futura integração com o caixa/PDV; a integração em si não faz parte do MVP.
- A previsão é uma sugestão; o dono decide a compra final.
- Sem AHP: a decisão é single-criterion (não multicritério).

Esses itens ficam como trabalho futuro. O foco do MVP é a decisão semanal, com uma interface simples e explicável.

## Legado

A versão anterior, um SAD de planejamento de abate/estoque para um frigorífico, está preservada na tag `legacy-frigorifico-v1` e na branch `legacy/frigorifico`. Veja `docs/arquivo/README.md` para o motivo do pivô e como rodar o legado.

## Deploy

O workflow `.github/workflows/pages.yml` publica a `main` no GitHub Pages. O site é estático e usa caminhos relativos, então funciona na subpasta do projeto.
