# Alinhamento ao material da disciplina — design

**Data:** 2026-11-28
**Base:** `main` em `3c0d2ab`
**Material:** `material_do_prof/` (checkout principal)
**Objetivo:** alinhar o vocabulário e o discurso do projeto ao material da disciplina **sem mudar a decisão, as fórmulas nem os números** do MVP.

## O que o material cobre

- **Séries temporais** (`Sries_Temporais.pdf`):
  - métodos de média móvel, suavização exponencial, tendência linear, Holt/Holt-Winters, regressão sazonal e previsão composta;
  - medidas de acurácia **DAM**, **EPAM**, **EQM** e **REQM** (seção “Medindo acurácia”);
  - recomendação de testar várias técnicas e vários valores de `k` na média móvel (seção “Médias móveis”);
  - alerta para comparar erro usando valores recentes.
- **Análise de regressão** (`11_-_SAD_-_Analise_de_regressao.pptx.pdf`):
  - regressão causal, R², erro padrão (`Se`), intervalo de previsão aproximado/exato.
- **SAD** (`Semana_01`, `Semana_02`, `Semana_03`):
  - processo de decisão, modelagem, bibliografia de **Turban** e **Sprague & Watson**.
- **AHP** (`Semana_09`): método multicritério.

## Diagnóstico

| Tema | Material | Projeto | Situação |
|---|---|---|---|
| Erro absoluto | DAM | MAE | Mesma definição; nome diferente |
| Erro percentual | EPAM | MAPE | Mesma definição; nome diferente |
| Outras medidas | EQM, REQM | não usadas | Subconjunto; não é erro |
| Média móvel | testar vários `k` | auto fixa `k=4`; manual 1–12 | Simplificação |
| Validação | comparar valores recentes | holdout das últimas 4 semanas | Alinhado no espírito; protocolo simplificado |
| Intervalo | `Se`/`t` na regressão | não calculado | Lacuna se o professor exigir |
| Regressão | causal (aula 11) e tendência (séries) | tendência temporal | Alinhado, mas o rótulo confunde |
| SAD | Turban; Sprague & Watson | citados no deck | Alinhado |
| AHP | aula específica | não usado | Justificar decisão single-criterion |

## Decisões

### P0 — correção de alinhamento (este plano)

1. **Adotar DAM/EPAM como rótulos visíveis**, com mapeamento explícito uma vez:
   “DAM = MAE (erro médio absoluto); EPAM = MAPE (erro percentual absoluto médio)”.
   Os identificadores internos `mae`/`mape` do código **não mudam**.
2. **Qualificar a regressão** como **“Tendência linear (regressão)”**, para não confundir com a regressão causal da aula 11.
3. **Explicitar que DAM/EPAM são medidas de erro, não intervalo de previsão**; intervalos (`Se`/`t`) ficam fora do MVP.
4. **Documentar os parâmetros do automático**: janela 4 e alfa 0,3; o modo manual permite janela 1–12 e alfa 0,05–0,95. O material sugere testar `k`; o manual permite, o automático não search.
5. **Defender a ausência de AHP**: a decisão é single-criterion (quantidade por produto), não seleção multicritério de fornecedor.
6. **Adicionar referências** ao material no README/roteiro (seções, não cópia).
7. **Não mudar** fórmulas, dados, previsões, compras ou números. 77 testes; 10 slides; PDF 10 páginas.

### P1 — otimizações condicionais (fora deste plano)

Só executar se o professor exigir ou se houver tempo após a apresentação; cada uma muda o modelo/números e precisa de spec/plano próprio:

- **EQM/REQM** na tabela de erro (não muda a decisão; adiciona colunas e testes).
- **Backtest rolling de 1 passo** (treina até `t`, prevê `t+1`, repete); muda DAM/métodos/números.
- **Busca automática de `k`** (ex.: 2–6) no automático; muda métodos/números.
- **Intervalo de previsão da regressão** (`Se`/`t`); adiciona um conceito novo à interface.
- **AHP**: não recomendado; a defesa single-criterion é mais honesta.
- **Previsão composta, Holt/Holt-Winters, regressão causal**: fora do escopo do MVP.

## Critérios de aceite

- App, slides, README, verificação e cola usam **DAM/EPAM** de forma consistente; o mapeamento para MAE/MAPE aparece uma vez.
- Nenhum texto visível apresenta DAM como intervalo de previsão.
- O automático está documentado como `k=4`/`α=0,3`; o manual como 1–12/0,05–0,95.
- A pergunta “por que não AHP?” tem resposta no roteiro/cola.
- Regressão aparece como **tendência linear**, não como a regressão causal da aula 11.
- Números inalterados: Compras **R$ 2.350,10**; Arroz **5,6 AUTO / 37 un / R$ 832,50**.
- `npm test` 77/77; slides 10; PDF 10; mobile 360 sem overflow.
- Nenhum PDF do material do professor é copiado para o repositório; apenas referência.

## Riscos

- **Rótulo duplicado** (MAE e DAM no mesmo lugar) pode poluir a tela; usar DAM/EPAM e o mapeamento só no glossário/nota.
- **Screenshot/PDF/cache** podem continuar com MAE/MAPE; recapturar e usar versão nova dos assets.
- **Mudar o modelo agora** (k search, rolling backtest, intervalos) altera os números e todo o material; por isso fica em P1.
- **AHP** é uma aula da disciplina; a defesa precisa ser explícita, não parecer esquecimento.
