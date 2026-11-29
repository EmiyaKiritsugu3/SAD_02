# Auditoria: alinhamento ao material da disciplina

**Data:** 2026-11-28
**Alvo:** spec + plano `docs/superpowers/{specs,plans}/2026-11-28-alinhamento-material-disciplina*`
**Material:** `material_do_prof/` (Séries Temporais, Análise de Regressão, SAD, AHP)
**Escopo:** auditar o plano antes de implementar. Nenhum código de app foi alterado.

## ✅ STATUS: 90/100 — PASS (após correções no plano)

O plano está tecnicamente coerente com o material e preserva a decisão/números. Os achados médios abaixo foram corrigidos no próprio plano antes da execução.

## 🔴 CRITICAL

Nenhum. As mudanças P0 são de copy/documentação; não há risco de dados, segurança ou deploy.

## ⚠️ MEDIUM (corrigidos no plano)

| # | Evidência | Achado | Correção no plano |
|---|---|---|---|
| 1 | `docs/superpowers/specs/2026-11-27-mercadinho-serido-design.md:56,142,145,148` | Quatro ocorrências antigas de MAE/MAPE/“regressão linear” não estavam explicitamente na tarefa de docs; o grep de aceite falharia. | Task 4, Step 3 agora lista as quatro linhas e o mapeamento; Step 4 inclui a spec original no grep. |
| 2 | `js/app.js:417,475,508` | “menor MAE” aparece 3 vezes no app; o plano dizia no singular. | Task 2 agora diz “todas as 3 ocorrências”. |
| 3 | `js/app.js:470` / `slides.html:804` | A nota “DAM não é intervalo” estava só em Compras/README/Q&A; a aba Previsão e o slide 5 não a mostravam. | Task 2 adiciona a nota no caption da tabela de erro; Task 3 adiciona no rodapé do slide 5. |
| 4 | `slides.html:787` | “Tendência linear (regressão)” pode quebrar o layout da lista de métodos no slide. | Task 3 prevê fallback “Tendência linear” no slide, mantendo o rótulo completo no app. |
| 5 | `slides.html` slide 8 | Adicionar o bullet de AHP pode estourar o card de limites. | Task 3 prevê fallback de uma linha / mover para as notas. |
| 6 | `js/previsao.js:54-64` | O EPAM/MAPE ignora semanas com real zero e retorna `—` se todas forem zero; o plano não explicava. | Glossário (Task 1) agora registra o comportamento. |
| 7 | `js/previsao.js:66-78` | O backtest é um holdout de 4 semanas que prevê 4 passos, não rolling de 1 passo; a banca pode confundir. | Task 5 adiciona a pergunta “O backtest é rolling?” e a evolução P1. |
| 8 | `Semana_09` (AHP) + legado frigorífico | O AHP do legado escolhia fornecedor; o mercadinho não tem essa decisão. | Task 5 ajusta a resposta: single-criterion no mercadinho; AHP no legado era multicritério. |

## ✅ APPROVED

| Categoria | Item |
|---|---|
| Material | DAM/EPAM são as medidas do material; `js/previsao.js:46-64` calcula as mesmas fórmulas (MAE/MAPE). |
| Material | O material recomenda testar técnicas e comparar erro recente; o app testa 3 métodos e usa as últimas 4 semanas. |
| Material | O material separa DAM de intervalo de previsão (`Se`/`t`, regressão); o plano não trata DAM como intervalo e declara intervalos fora do MVP. |
| Escopo | P0 não muda fórmulas, dados, previsões, compras ou números; Compras **R$ 2.350,10** e Arroz **5,6 / 37 / R$ 832,50** ficam intactos. |
| Modelo | `k=4/α=0,3` no automático e 1–12/0,05–0,95 no manual estão documentados; a busca de `k` e o rolling ficam em P1, com spec própria. |
| SAD | Turban e Sprague & Watson aparecem no material e no deck; a arquitetura de dados/modelos/conhecimento/interface está alinhada. |
| AHP | A defesa single-criterion está pronta; não se implementa AHP no MVP. |
| Verificação | 77 testes, 10 slides, PDF 10, mobile 360, Sonar/GitGuardian/Pages no fluxo de entrega. |
| Legal | Nenhum PDF do professor é copiado; apenas referência às seções. |

## 📊 Recursos

| Componente | Limite/Expectativa | Situação |
|---|---|---|
| Testes | 77/77 | Preservado; P0 não altera lógica |
| Slides | 10 páginas | Re-render de deck-06/09 e PDF |
| PDF | 10 páginas | Rebuild com PIL |
| Mobile | 360 px sem overflow | Smoke existente |
| Dependências | Nenhuma nova | App estático |

## 🎯 NEXT STEPS

1. Revisar o plano atualizado e esta auditoria (PR #10).
2. Escolher a execução: **Native** (recomendado: 6 tarefas de copy/docs, sequenciais) ou **Subagent-driven**.
3. Executar P0 e validar 77 testes, números, slides/PDF e mobile.
4. Só abrir P1 (EQM/REQM, rolling, auto-`k`, intervalo) se o professor exigir.
