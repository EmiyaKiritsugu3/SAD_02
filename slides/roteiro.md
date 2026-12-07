# Roteiro de apresentação — Mercadinho Seridó

**Duração alvo:** 10–12 minutos + perguntas.
**Deck:** `slides.html` (interativo) ou `slides.pdf` (backup).
**Cola rápida:** `docs/demo-rapida.md` (5 passos, números e plano B).
**Atalhos no HTML:** →/espaço avançam; ← voltam; `F` tela cheia; `N` notas do apresentador.

## 1. Abertura (30 s)

“Bom dia. O Mercadinho Seridó é um SAD para uma decisão específica: **quanto comprar de cada produto na próxima semana**, em um mercadinho de bairro em Caicó/RN. Ele não é um PDV e não é um ERP: é uma camada de decisão em cima do histórico de vendas que o dono já tem.”

## 2. Contexto (45 s)

- O mercadinho compra, estoca e vende. A rotina é semanal.
- O erro aparece rápido: falta na prateleira, sobra no estoque ou capital parado.
- A planilha registra o passado; não responde “quanto comprar agora?”.
- As vendas são registradas por dia; a decisão de compra é semanal. O exemplo tem 10 produtos e 52 semanas de histórico diário, e prevê a próxima semana.

## 3. Problema (45 s)

- **Ruptura:** o cliente procura e o produto não está.
- **Excesso:** o estoque enche, o dinheiro fica parado e a validade corre.
- **Compra sem histórico:** o dono repete o mês passado e não sabe o erro da previsão.
- “O recorte: um usuário, uma decisão, um domínio.”

## 4. Usuário e decisão (45 s)

- **Usuário:** o dono do mercadinho, uma pessoa, uma rotina semanal.
- **Decisão:** quanto comprar de cada produto para a próxima semana.
- **Fluxo:** o que vendeu → quanto vai vender → quanto comprar.
- **Saída:** lista de compras com quantidade e custo estimado.

## 5. Arquitetura SAD (50 s)

- **Dados:** produtos, vendas diárias, estoque atual e estoque de segurança.
- **Modelos:** média móvel, suavização exponencial, tendência linear (regressão) e backtest.
- **Conhecimento:** unidade de medida, cobertura de segurança e regra de compra.
- **Interface:** Compras, Previsão, Vendas e Produtos.
- “O SAD não substitui o caixa/ERP: consome os dados e devolve decisão.”

## 6. Previsão (1 min)

- Três métodos: média móvel, suavização exponencial e tendência linear (regressão).
- Menos de 4 semanas: sem previsão.
- De 4 a 7 semanas: média móvel.
- A partir de 8 semanas: backtest nas últimas 4 semanas e escolha automática pelo menor DAM.
- Exemplo: arroz com DAM 2,8 unidade e EPAM 6,7%; leite com DAM 4,8 e EPAM 7,5%.
- “O erro está na tela, na aba Previsão. Não é caixa-preta.”

## 7. Regra da compra (1 min 10 s)

- `segurança = previsão ÷ 7 × cobertura` (1 dia por padrão) ou o valor manual do produto.
- `necessidade = max(0, previsão + segurança − estoque atual)`.
- `un` arredonda para cima; `kg` e `L` usam uma casa decimal.
- Exemplo do arroz: segurança 39,1 ÷ 7 = 5,6; 39,1 + 5,6 − 8 = 36,7 → **37 unidades**; a R$ 22,50 → **R$ 832,50**.
- O dono decide a compra final; o app é uma sugestão.
- Limite: o estoque é atualizado manualmente; o app não é um PDV.

## 8. Demonstração (1 min 30 s)

1. Abrir **Compras**: mostrar a lista, a cobertura de segurança (1 dia), o custo total e os produtos sem dados.
2. Selecionar **Arroz**: abrir o gráfico 12 + 1 e “Como calculamos”.
3. Ir para **Previsão**: mostrar a semana de referência, o gráfico de 52 + 1, a tabela de erro e a próxima semana. Trocar o método e o produto, depois voltar para o automático.
4. Ir para **Vendas**: lançar o dia, alterar uma quantidade, salvar e alternar **Dia / Semana / Mês / Ano** no resumo.
5. Voltar para **Compras**: mostrar a previsão e a compra recalculadas.
6. Ir para **Produtos**: mostrar o cadastro, o exemplo e o “Limpar dados”.
7. Mostrar a visão **Mês** e **Ano** no resumo de Vendas.

## 9. Entrega e limites (50 s)

- **Entrega:** 6 abas (incluindo Sobre e Equipe), previsão com 52 + 1, segurança automática com override manual, compra sugerida, exemplo rotulado, dados no navegador, 77 testes e deploy no GitHub Pages.
- **Limites:** estoque manual; sem lead time, validade, orçamento, fornecedores, CSV ou multiusuário.
- **Próximo passo:** validar com um mercadinho real e, depois, integrar ao caixa/ERP.
- A versão frigorífico ficou preservada como legado no Git.

## 10. Encerramento (20 s)

“Uma decisão simples, toda semana. O app está publicado em `emiyakiritsugu3.github.io/SAD_02`. Obrigado — perguntas?”

## Perguntas prováveis

**“Isso não é só um dashboard?”**
Não: a saída é uma decisão de compra com quantidade e custo, não um gráfico para o usuário interpretar sozinho. O gráfico é apoio; a lista de compras é a ação.

**“Por que não é um ERP/PDV?”**
O ERP registra a operação inteira; o Mercadinho Seridó decide em cima dos dados. Ele não emite nota, não controla caixa e não substitui o sistema da loja.

**“Como funciona com poucos dados?”**
Menos de 4 semanas: sem previsão. De 4 a 7: média móvel. A partir de 8: backtest e escolha automática. O app avisa quando não há dados suficientes.

**“E produtos perecíveis?”**
O MVP não modela validade. É uma evolução natural: incluir validade, lead time e alerta de vencimento. Hoje o dono controla isso manualmente.

**“Como você sabe que está certo?”**
77 testes automatizados, smoke test com Playwright e um conjunto de exemplo reproduzível. A validação com dados reais de um mercadinho é o próximo passo.

**“O que é real e o que é ilustrativo?”**
O conjunto inicial de 10 produtos, 52 semanas e estoques de segurança automáticos é ilustrativo e está rotulado. Os dados que o dono digita são reais e ficam no navegador. Não há dados públicos nesta versão.

**“Por que o estoque é manual?”**
Para manter o MVP simples e não duplicar um PDV. O dono atualiza o estoque depois de comprar/vender; a recomendação usa esse número.

**“DAM ou MAE?”**
É a mesma coisa: DAM é o nome em português (desvio absoluto médio); MAE é o nome em inglês.

**“O 2,8 é uma faixa de ±2,8?”**
Não. DAM é o erro médio absoluto do backtest; não é intervalo de previsão. O material trata intervalo à parte (`Se`/`t`, na regressão); intervalos ficam fora do MVP.

**“O backtest é rolling?”**
Não. Ele segura as últimas 4 semanas e prevê as 4 a partir de um corte; a previsão exibida é a próxima semana. O DAM/EPAM mostrado vem desse teste de 4 passos; um backtest rolling de 1 passo (treinar até `t`, prever `t+1`, repetir) é a evolução P1.

**“O app prevê 4 semanas?”**
Não. A previsão exibida é a próxima semana; o backtest de 4 semanas é um teste conservador. O DAM/EPAM mostrado vem desse teste de 4 passos; o rolling 1-passo é a evolução P1.

**“4 semanas à frente é realista?”**
Como planejamento mensal, sim, com ressalvas. Para a decisão de compra semanal, não é o horizonte do MVP: o erro cresce, o app não calcula intervalo e a decisão é semanal. Com 52 semanas e modelos simples, 4 semanas seria otimista.

**“Por que janela 4 e alfa 0,3?”**
São os parâmetros fixos do automático; o manual permite janela 1–12 e alfa 0,05–0,95. O material sugere testar vários `k`; o modo manual permite, o automático fixa 4 para simplificar.

**“E EQM/REQM?”**
O material lista as quatro medidas; o app usa DAM/EPAM. DAM está na unidade do produto e é fácil comparar com a segurança; EQM/REQM penalizam mais os erros grandes e podem entrar como evolução.

**“Por que não AHP?”**
No legado, o AHP escolhia fornecedor (multicritério). Aqui a decisão é single-criterion: quanto comprar de cada produto; AHP seria artificial.

**“Que regressão é essa?”**
É uma tendência linear no tempo (uma variável: semana), da parte de séries temporais; não é a regressão causal com variáveis independentes da aula 11.

## Checklist antes de apresentar

- [ ] `npm test` verde (77 testes).
- [ ] App aberto em `http://localhost:8000` com o exemplo carregado.
- [ ] Slides em `http://localhost:8000/slides.html` ou `slides.pdf`.
- [ ] Abrir a aba Compras e deixar o Arroz selecionado.
- [ ] Abrir a aba Previsão e conferir o gráfico de 52 + 1.
- [ ] Testar a demo uma vez: Previsão → método → Vendas → lançar o dia → alternar período → salvar → Compras.
- [ ] Conferir o link do Pages no encerramento.
