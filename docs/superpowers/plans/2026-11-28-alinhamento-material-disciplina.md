# Alinhamento ao material da disciplina — plano de correção e otimização

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> **Status:** executado no PR #11 (merge `284da94`); checkboxes marcados para registro.

**Goal:** Alinhar o vocabulário, as métricas e o discurso do Mercadinho Seridó ao material da disciplina, sem alterar a decisão, as fórmulas ou os números do MVP.

**Architecture:** Mudanças de copy e documentação. Nenhum código de domínio muda. A interface passa a usar **DAM/EPAM** (com o mapeamento para MAE/MAPE), a regressão vira **tendência linear**, e notas explicam intervalo, `k` e AHP. O P0 preserva os números; o P1 (modelo) fica para uma decisão separada.

**Tech Stack:** HTML/CSS/JS estático, `node:test`, Playwright para screenshots e PIL para montar o PDF.

**Spec:** `docs/superpowers/specs/2026-11-28-alinhamento-material-disciplina-design.md`

## Global Constraints

- **Não mudar** fórmulas, dados, previsões, compras ou números. Referência: Compras **R$ 2.350,10**; Arroz **5,6 AUTO / 37 un / R$ 832,50**.
- `npm test` deve continuar **77/77**.
- App estático, sem build nem dependências de runtime.
- Slides **10 páginas**; PDF **10 páginas**; mobile **360 px sem overflow**.
- Texto em português; usar **DAM/EPAM** como rótulos visíveis e explicar uma vez que **DAM = MAE** e **EPAM = MAPE**.
- Não copiar PDFs do professor para o repositório; citar apenas as seções.
- Versionar assets com `?v=20261128c` para evitar cache.

## Review Focus

- **Rótulos misturados:** sobram MAE/MAPE visíveis no app, slides ou docs depois da troca.
- **DAM como intervalo:** alguém apresenta 2,8 como faixa de ±2,8; o material separa DAM de intervalo de previsão.
- **Mídia velha:** screenshot, deck ou PDF continuam com MAE/MAPE por cache ou por não re-renderizar.
- **AHP sem resposta:** a banca pergunta por que o projeto não usa AHP e não há defesa pronta.
- **k fixo sem explicação:** a banca pergunta por que a janela é 4 e o alfa é 0,3; a resposta precisa estar no roteiro.

## File Structure

- `js/app.js` — apenas textos visíveis: rótulos de método, métricas, tabela, detalhes e notas.
- `index.html` — versão dos assets.
- `slides.html` — slide 5 (previsão) e slide 8 (limites/AHP).
- `README.md`, `docs/verificacao.md`, `docs/demo-rapida.md`, `slides/roteiro.md`, specs — documentação e discurso.
- `slides/img/app-grafico.png`, `slides/img/deck-06.png`, `slides/img/deck-09.png`, `slides.pdf` — mídia.
- `docs/superpowers/specs/2026-11-28-alinhamento-material-disciplina-design.md` — spec.
- `docs/superpowers/plans/2026-11-28-alinhamento-material-disciplina.md` — este plano.

---

### Task 1: Glossário e referências do alinhamento

**Files:**
- Modify: `README.md` (depois da seção “Modelos”)

**Interfaces:**
- Consumes: spec acima.
- Produces: definições únicas de DAM/EPAM/EQM/REQM e o mapeamento para MAE/MAPE; os tasks seguintes usam esses termos.

- [x] **Step 1: Adicionar o glossário ao README**

Inserir depois de “Modelos”:

```markdown
### Glossário de erro

- **DAM (desvio absoluto médio)** = MAE (*mean absolute error*): média de `|previsto − real|`.
- **EPAM (erro percentual absoluto médio)** = MAPE (*mean absolute percentage error*): média de `|previsto − real| / real`, em %. Semanas com venda real zero são ignoradas; se todas forem zero, o EPAM fica “—”.
- **EQM/REQM** = MSE/RMSE; não usados no MVP.
- **Backtest:** as últimas 4 semanas são separadas, o modelo treina antes delas e prevê; DAM/EPAM medem o erro, não são intervalo de previsão.
```

- [x] **Step 2: Adicionar as referências**

No fim do glossário, citar as seções do material:

```markdown
Referências do alinhamento: `Sries_Temporais.pdf` (“Medindo acurácia”, “Médias móveis”); `11_-_SAD_-_Analise_de_regressao.pptx.pdf` (“O erro padrão”, “Um intervalo de previsão aproximado/exato”); bibliografia de Turban e Sprague & Watson (`Semana_01`/`Semana_02`); AHP (`Semana_09`).
```

- [x] **Step 3: Verificar**

Run: `grep -n "DAM\|EPAM\|EQM\|REQM\|Sries_Temporais" README.md`
Expected: as definições e as referências aparecem; nenhuma cópia de PDF.

- [x] **Step 4: Commit**

```bash
git add README.md
git commit -m "docs: adiciona glossário DAM/EPAM alinhado à disciplina"
```

---

### Task 2: Rótulos e notas no app

**Files:**
- Modify: `js/app.js` (`metodoLabel`, `renderPrevisao`, `renderGraficoProduto`)
- Modify: `index.html` (versão dos assets)
- Create/Update: `slides/img/app-grafico.png` (screenshot)

**Interfaces:**
- Consumes: glossário da Task 1.
- Produces: rótulos visíveis **DAM/EPAM** e **Tendência linear (regressão)**; nenhuma mudança de lógica; o screenshot novo é usado na Task 3.

- [x] **Step 1: Trocar os rótulos visíveis em `js/app.js`**

Substituir, sem tocar em `metricas.mae`/`metricas.mape`:

```text
regressao: "Regressão linear"                         -> "Tendência linear (regressão)"
["regressao", "Regressão linear"]                     -> ["regressao", "Tendência linear (regressão)"]
["auto", "Automático (menor MAE)"]                    -> ["auto", "Automático (menor DAM)"]
"MAE:" (métricas do card e detalhes)                  -> "DAM:"
"MAPE:" (métricas do card e detalhes)                 -> "EPAM:"
"MAE e MAPE" (descrição da tabela)                    -> "DAM e EPAM"
"MAE é o erro médio absoluto; MAPE, o erro percentual médio." -> "DAM é o erro médio absoluto (MAE); EPAM, o erro percentual médio (MAPE)."
caption "Quanto menor, melhor. O automático escolhe o menor MAE por produto." -> "Quanto menor, melhor. O automático escolhe o menor DAM por produto. DAM/EPAM não são intervalo de previsão."
<th class="num">MAE</th><th class="num">MAPE</th>    -> <th class="num">DAM</th><th class="num">EPAM</th>
"menor MAE" (todas as 3 ocorrências: nota do método, caption da tabela e lista “Como o SAD prevê”) -> "menor DAM"
"Regressão linear:" (lista “Como o SAD prevê”)        -> "Tendência linear (regressão):"
```

- [x] **Step 2: Adicionar as notas de escopo**

No card de método, acrescentar uma nota:

```text
No automático, a janela é 4 e o alfa é 0,3; para ajustar, escolha um método manual.
```

No “Como calculamos” de Compras, acrescentar:

```text
DAM/EPAM medem o erro médio; não são intervalo de previsão.
```

- [x] **Step 3: Bump da versão**

Em `index.html`, trocar `?v=20261128b` por `?v=20261128c` em CSS e scripts.

- [x] **Step 4: Verificar sintaxe e testes**

Run: `node --check js/app.js && npm test`
Expected: **77/77 passando**.

- [x] **Step 5: Conferir o app e recapturar o screenshot**

Com o servidor local (`python3 -m http.server 8000`), abrir a aba **Previsão**, selecionar **Arroz** e capturar o card do gráfico em 1440×900 para `slides/img/app-grafico.png`. Conferir:

- método **Tendência linear (regressão)**;
- **DAM 2,8 un** e **EPAM 6,7%**;
- Compras continua **R$ 2.350,10** e Arroz **5,6 AUTO / 37 un / R$ 832,50**.

- [x] **Step 6: Commit**

```bash
git add js/app.js index.html slides/img/app-grafico.png
git commit -m "feat: usa DAM/EPAM e tendência linear na interface"
```

---

### Task 3: Slides e PDF alinhados

**Files:**
- Modify: `slides.html` (slide 5 e slide 8)
- Modify: `slides/img/deck-06.png`, `slides/img/deck-09.png`
- Modify: `slides.pdf`

**Interfaces:**
- Consumes: labels da Task 2 e screenshot novo.
- Produces: deck/PDF coerentes com o app; 10 páginas.

- [x] **Step 1: Atualizar o slide 5**

No `slides.html`, slide `data-slide="5"`:

```text
"Regressão linear" (lista de métodos)      -> "Tendência linear (regressão)"
"menor MAE" (texto do modo automático)     -> "menor DAM"
"MAE 2,8 un" / "MAE 4,8 un"                -> "DAM 2,8 un" / "DAM 4,8 un"
"MAPE 6,7%" / "MAPE 7,5%"                  -> "EPAM 6,7%" / "EPAM 7,5%"
caption "MAE, MAPE"                        -> "DAM, EPAM"
rodapé "MAE e MAPE calculados..."          -> "DAM e EPAM calculados no backtest de 4 semanas; não são intervalo de previsão."
notas "MAE/MAPE"                            -> "DAM/EPAM"
src="...app-grafico.png?v=20261128b"        -> "?v=20261128c"
```

- [x] **Step 2: Atualizar o slide 8 (limites)**

Adicionar à lista “Limites e próximos passos”:

```html
<li>Sem AHP: a decisão é single-criterion, não multicritério.</li>
```

- [x] **Step 3: Re-renderizar deck e PDF**

Re-renderizar `deck-06.png` (slide 5) e `deck-09.png` (slide 8) em 1440×900, com `?captura#6` e `?captura#9` (o hash precisa ser só o número). Se “Tendência linear (regressão)” quebrar o layout da lista, use “Tendência linear” no slide; o app mantém o rótulo completo. Se o card de limites estourar com o AHP, use “Sem AHP (decisão single-criterion)” em uma linha ou mova para as notas. Remontar `slides.pdf` com PIL em 96 dpi.

Run: `pdfinfo slides.pdf | grep Pages`
Expected: `Pages: 10`.

- [x] **Step 4: Verificar textos**

Run: `grep -n "MAE\|MAPE\|Regressão linear" slides.html`
Expected: nenhum rótulo visível antigo; o mapeamento pode aparecer apenas em nota/glossário, se houver.

- [x] **Step 5: Commit**

```bash
git add slides.html slides/img/deck-06.png slides/img/deck-09.png slides.pdf
git commit -m "docs: alinha slides e PDF a DAM/EPAM e ao escopo do MVP"
```

---

### Task 4: Documentação e specs

**Files:**
- Modify: `README.md`
- Modify: `docs/verificacao.md`
- Modify: `docs/demo-rapida.md`
- Modify: `docs/superpowers/specs/2026-11-27-mercadinho-previsao-legado-design.md`
- Modify: `docs/superpowers/specs/2026-11-27-mercadinho-serido-design.md`

**Interfaces:**
- Consumes: glossário e labels.
- Produces: documentação consistente; nenhum número alterado.

- [x] **Step 1: Atualizar README**

- Trocar **todas** as ocorrências de “menor MAE” (2 no README), “MAE/MAPE” e “MAE, MAPE” por “menor DAM”, “DAM/EPAM” e “DAM, EPAM”.
- Trocar “Regressão linear” / “regressão linear” (case-insensitive) por “Tendência linear (regressão)” na seção de modelos.
- Acrescentar: “DAM/EPAM não são intervalo de previsão; intervalos (`Se`/`t`) ficam fora do MVP.”
- Acrescentar: “No automático, janela 4 e alfa 0,3; o manual permite 1–12 e 0,05–0,95.”
- Acrescentar em limitações: “Sem AHP: decisão single-criterion.”

- [x] **Step 2: Atualizar verificação e cola**

- `docs/verificacao.md`: “MAE/MAPE” -> “DAM/EPAM”; a checagem do slide 5.
- `docs/demo-rapida.md`: “MAE/MAPE” -> “DAM/EPAM”; a pergunta “O que é MAE?” -> “O que é DAM (MAE)?”; acrescentar “não é intervalo”.
- A cola deve continuar com os números atuais.

- [x] **Step 3: Atualizar as specs**

- Na spec de Previsão: “MAE” -> “DAM”, “MAPE” -> “EPAM”; acrescentar a nota de intervalo e o `k=4/α=0,3`.
- Na spec original, substituir as quatro ocorrências atuais: “MAE/MAPE” (linha 56) -> “DAM/EPAM”; “regressão linear” (linha 142) -> “tendência linear (regressão)”; “menor MAE” (linha 145) -> “menor DAM”; “MAE, MAPE” (linha 148) -> “DAM, EPAM”. A nota de atualização no topo já existe; acrescentar apenas “DAM/EPAM = MAE/MAPE”.

- [x] **Step 4: Verificar**

Run: `grep -RniE "MAE|MAPE|Regressão linear" README.md docs/verificacao.md docs/demo-rapida.md docs/superpowers/specs/2026-11-27-mercadinho-previsao-legado-design.md docs/superpowers/specs/2026-11-27-mercadinho-serido-design.md`
Expected: MAE/MAPE aparecem apenas no mapeamento “DAM = MAE” / “EPAM = MAPE”; nenhum rótulo isolado.

- [x] **Step 5: Commit**

```bash
git add README.md docs/verificacao.md docs/demo-rapida.md docs/superpowers/specs
git commit -m "docs: alinha documentação a DAM/EPAM e ao escopo"
```

---

### Task 5: Perguntas da banca no roteiro

**Files:**
- Modify: `slides/roteiro.md`
- Modify: `docs/demo-rapida.md`

**Interfaces:**
- Consumes: glossário, notas e resultados.
- Produces: respostas curtas para as perguntas que o material da disciplina provoca.

- [x] **Step 1: Atualizar os termos do roteiro**

Trocar “MAE” por “DAM” e “MAPE” por “EPAM” na seção de Previsão e no exemplo do arroz. Ajustar “menor MAE” para “menor DAM”.

- [x] **Step 2: Adicionar as perguntas**

Em “Perguntas prováveis”:

```markdown
**“DAM ou MAE?”**
É a mesma coisa: DAM é o nome em português (desvio absoluto médio); MAE é o nome em inglês.

**“O 2,8 é uma faixa de ±2,8?”**
Não. DAM é o erro médio absoluto do backtest; não é intervalo de previsão. O material trata intervalo à parte (`Se`/`t`, na regressão); intervalos ficam fora do MVP.

**“O backtest é rolling?”**
Não. Ele segura as últimas 4 semanas e prevê as 4 a partir de um corte; a previsão exibida é a próxima semana. Um backtest rolling de 1 passo (treinar até `t`, prever `t+1`, repetir) é a evolução P1.

**“Por que janela 4 e alfa 0,3?”**
São os parâmetros fixos do automático; o manual permite janela 1–12 e alfa 0,05–0,95. O material sugere testar vários `k`; o modo manual permite, o automático fixa 4 para simplificar.

**“E EQM/REQM?”**
O material lista as quatro medidas; o app usa DAM/EPAM. DAM está na unidade do produto e é fácil comparar com a segurança; EQM/REQM penalizam mais os erros grandes e podem entrar como evolução.

**“Por que não AHP?”**
No legado, o AHP escolhia fornecedor (multicritério). Aqui a decisão é single-criterion: quanto comprar de cada produto; AHP seria artificial.

**“Que regressão é essa?”**
É uma tendência linear no tempo (uma variável: semana), da parte de séries temporais; não é a regressão causal com variáveis independentes da aula 11.
```

- [x] **Step 3: Replicar as respostas curtas na cola**

Em `docs/demo-rapida.md`, seção “Se perguntarem”, acrescentar as versões de 1–2 linhas das respostas acima.

- [x] **Step 4: Verificar**

Run: `grep -n "DAM\|EPAM\|AHP\|intervalo\|k=4\|janela 4" slides/roteiro.md docs/demo-rapida.md`
Expected: as respostas estão presentes e não há “MAE” isolado.

- [x] **Step 5: Commit**

```bash
git add slides/roteiro.md docs/demo-rapida.md
git commit -m "docs: prepara respostas da banca para DAM, intervalo, k e AHP"
```

---

### Task 6: Verificação final e publicação

**Files:**
- Verify: app, slides, PDF, docs.
- No new source files.

- [x] **Step 1: Testes e sintaxe**

Run: `for f in js/*.js; do node --check "$f"; done && npm test`
Expected: **77/77**.

- [x] **Step 2: Varredura de rótulos**

Run: `grep -RniE "MAE|MAPE|Regressão linear" js/app.js slides.html README.md docs/verificacao.md docs/demo-rapida.md slides/roteiro.md`
Expected: somente o mapeamento “DAM = MAE” / “EPAM = MAPE” e identificadores internos `mae`/`mape`; nenhum rótulo visível isolado.

- [x] **Step 3: Smoke local**

Conferir em 1440×950 e 360×800:

- Compras **R$ 2.350,10**; Arroz **5,6 AUTO / 37 un / R$ 832,50**;
- Previsão: **DAM/EPAM**, tabela da próxima semana 10×1, método **Tendência linear (regressão)**;
- “Como calculamos”: nota de que DAM/EPAM não são intervalo;
- mobile sem overflow.

- [x] **Step 4: Slides/PDF**

Run: `pdfinfo slides.pdf | grep Pages`
Expected: `Pages: 10`.
Conferir no slide 5 “DAM/EPAM”, no slide 8 “Sem AHP” e a imagem nova.

- [x] **Step 5: PR e Pages**

Commit, push e abrir PR. Aguardar **SonarCloud** e **GitGuardian**; mergear e acompanhar o Pages. Validar app/slides/PDF no ar. Se o Sonar acusar algo, corrigir antes do merge.

---

## P1 — Otimizações condicionais (não executar neste plano)

Cada item abaixo muda o modelo ou os números e exige spec/plano próprio. Só iniciar se o professor exigir ou se houver tempo após a apresentação.

- **EQM/REQM na tabela:** adicionar `eqm`/`reqm` em `js/previsao.js`, testes e colunas; não muda a decisão, mas amplia a tabela.
- **Backtest rolling de 1 passo:** treinar até `t`, prever `t+1`, repetir; comparar métodos/números antes de adotar; pode mudar as compras.
- **Busca automática de `k`:** testar `k=2..6` no automático; comparar métodos/previsões; pode mudar as compras.
- **Intervalo de previsão da regressão:** calcular `Se` e usar `t`; mostrar só para o método de tendência; novo conceito na interface.
- **AHP:** não recomendado; manter a defesa single-criterion. Implementar AHP só se a disciplina exigir explicitamente uma decisão multicritério.

## Critérios de aceite do plano

- Nenhuma mudança de fórmula, dado ou número.
- DAM/EPAM consistentes no app, slides, README, verificação e cola; MAE/MAPE só no mapeamento.
- DAM não é apresentado como intervalo; a nota e a resposta da banca existem.
- `k=4/α=0,3` do automático e o manual 1–12/0,05–0,95 estão documentados.
- AHP tem defesa pronta.
- Regressão aparece como tendência linear.
- 77 testes; 10 slides; PDF 10; mobile sem overflow; Pages verde.
