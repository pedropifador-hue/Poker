# Parâmetros de estratégia do DeeperMind PokerBot (v6.76)

Fontes: `poker/decisionmaker/decisionmaker.py`, `montecarlo_python.py`, `curvefitting.py`, `base.py`, `poker/tools/strategy_handler.py` (padrões), `poker/gui/action_and_signals.py` (Strategy Editor), `poker/scraper/table*.py`, e as estratégias lidas do servidor em 30/11/2026 (`auditoria/estrategias_snapshot.json`).

**Convenções**
- **Padrão no código** = valor aplicado por `StrategyHandler.check_defaults()` quando a estratégia não traz o parâmetro. "—" significa que não há padrão: o parâmetro precisa vir do servidor.
- **Equity** = fração de 0 a 1. No editor ela aparece ×100.
- **Valores monetários** estão na escala da mesa para a qual a estratégia foi feita: todas as estratégias usam `bigBlind` = 0,02.
- **Curva de limite:** `limite(e) = a·(e+b)^Power`. Ela passa por (MinEquity, 2×bigBlind) e por (max_X, initialFunds ou initialFunds2), com max_X = 0,95 no pré-flop e 1 depois; abaixo de MinEquity, o limite é 0. A decisão compara esse limite com o valor de call ou bet lido na tela.

## 1. Estratégias disponíveis (login guest)

| Parâmetro (só os que diferem) | Official 1 | Trial 1 | Trial 2 | Trial 3 |
|---|---|---|---|---|
| PreFlopMinCallEquity / CallPower | 0,59 / 3 | 0,60 / 8 | 0,62 / 10 | 0,59 / 3 |
| PreFlopMinBetEquity / BetPower | 0,61 / 5 | 0,57 / 6 | 0,56 / 5 | 0,65 / 5 |
| PreFlopMaxBetEquity | 1,00 | 0,78 | 0,78 | 1,00 |
| FlopMinCallEquity / CallPower | 0,59 / 3 | 0,66 / 8 | 0,66 / 10 | 0,56 / 3 |
| FlopMinBetEquity | 0,60 | 0,65 | 0,68 | 0,60 |
| TurnMinCallEquity / CallPower | 0,59 / 4 | 0,72 / 8 | 0,73 / 10 | 0,59 / 4 |
| TurnMinBetEquity | 0,65 | 0,70 | 0,76 | 0,65 |
| RiverMinCallEquity / CallPower | 0,73 / 4 | 0,77 / 15 | 0,74 / 10 | 0,73 / 4 |
| RiverMinBetEquity | 0,76 | 0,76 | 0,82 | 0,76 |
| FlopBluffMinEquity | 0,40 | 0,50 | 0,40 | 0,40 |
| FlopCheckDeceptionMinEquity | 0,85 | 0,88 | 0,85 | 0,85 |
| range_preflop | 1,00 | 0,45 | 0,50 | 1,00 |
| range_utg0…5 | 0,40–0,50 | 0,33–0,43 | 0,40 | 0,40–0,50 |
| range_multiple_players | 0,10 | 0,45 | 0,40 | 0,25 |
| range_of_range | 0 | 1 | 1 | 0 |
| pre_flop_equity_reduction_by_position | 0,01 | 0,02 | 0,02 | 0,01 |
| secondRoundAdjustment / PreFlop / PowerIncrease | 0,05 / 0,10 / 2 | 0,02 / 0,07 / 0 | 0,05 / 0,10 / 2 | 0,05 / 0,10 / 2 |
| potAdjustmentPreFlop / maxPotAdjustmentPreFlop | 1 / 0,03 | 0 / 0,01 | 1 / 0,03 | 1 / 0,03 |
| out_multiplier | 2 | 0 | 2 | 2 |
| flop_betting_condidion_1 | 0 | 1 | 0 | 0 |
| secondRiverBetPotMinEquity | 0,98 | 0,97 | 0,98 | 0,98 |
| considerLastGames / max_abs_fundchange | 100 / 3,08 | 10000 / 50 | 2011 / 50 | 100 / 50 |

Todos os outros 50 parâmetros são **iguais nas quatro estratégias**: `bigBlind` 0,02, `initialFunds` 23,83, `initialFunds2` 3,40, `preflop_override` 0, `collusion` 0, `minimum_bet_size` 3, faixas de blefe de turn e river, etc.

Perfis resultantes:
- **Official 1 e Trial 3:** curvas pouco curvas (Power 3–4) e equidades mínimas mais baixas, ou seja, as mais largas. A Trial 3 só aumenta com mais equity no pré-flop (0,65).
- **Trial 1 e Trial 2:** mais apertadas (Power 8–15) e com `PreFlopMaxBetEquity` = 0,78, então pagam (slowplay) com mãos premium. A Trial 1 desliga os ajustes por outs, por pote e por segunda rodada.

## 2. Tabela completa de parâmetros

| Parâmetro | Padrão no código | Unidade | Função e impacto na decisão | Dependências | Limitações conhecidas |
|---|---|---|---|---|---|
| `bigBlind` | — | moeda | BB assumido pela estratégia, não lido da mesa. Define o início das curvas (2×BB), o ajuste por pote e o teto do pot bet no river. | Todas as curvas; `potAdjustment*`; `betPotRiverEquityMaxBBM` | Numa mesa com outro blind, toda a escala fica errada (seção 4 do PROJECT_STATUS) |
| `smallBlind` | — | moeda | Só aparece no gráfico de curvas. | — | Sem efeito na decisão |
| `initialFunds` | — | moeda | Teto da curva de **call** (limite com equity máxima). | `{Street}MinCallEquity`, `{Street}CallPower` | Valor absoluto: ignora stack efetivo e profundidade |
| `initialFunds2` | `initialFunds` | moeda | Teto da curva de **bet**. | `{Street}MinBetEquity`, `{Street}BetPower` | Idem; 3,40 = 170 BB na escala 0,02 |
| `{Street}MinCallEquity` (×4) | — | equity | Equity em que o limite de call vale 2×BB. Abaixo, o robô desiste (ou dá check). | Somam-se os ajustes de 2ª rodada, pote, outs e posição | Equity inflada por empates e mal calculada em multiway (P1 a P6) |
| `{Street}CallPower` (×4) | — | expoente | Curvatura do call: valores altos fazem o limite subir só com equity alta. | `initialFunds` | Forma da curva arbitrária, sem relação com pot odds |
| `{Street}MinBetEquity` (×4) | — | equity | Início da curva de **bet**. | `opponent_raised_without_initiative_*`, ajustes | Idem |
| `{Street}BetPower` (×4) | — | expoente | Curvatura da curva de bet. | `initialFunds2` | Idem |
| `PreFlopMaxBetEquity` | — | equity | Acima disso, o limite de bet pré-flop é 0 (só paga). | Curva de bet pré-flop | Faz AA e KK só pagarem quando < 1 |
| `alwaysCallEquity` | — | equity | Acima disso, nunca desiste (limite de call infinito). | — | Ignora o tamanho da aposta e o stack |
| `always_call_low_stack_multiplier` | 8 | multiplicador | Paga tudo se `stack × X < pote`. | `myFunds` (OCR) | Única regra que usa o stack; não usa stack efetivo |
| `pre_flop_equity_reduction_by_position` | 0,01 | equity/posição | Reduz a equity mínima pré-flop em X × UTG+n. | `position_utg_plus` (dealer por imagem) | Linear; não muda o tamanho do range |
| `pre_flop_equity_increase_if_bet` | 0,20 | equity | Soma à equity mínima se alguém aumentou antes. | Detecção de raiser por OCR dos potes | Não depende do tamanho do raise |
| `pre_flop_equity_increase_if_call` | 0,10 | equity | Soma se alguém pagou antes. | Idem | Idem |
| `secondRoundAdjustment` / `PreFlop` | — | equity | Soma à equity mínima quando o robô age de novo na mesma street. | `round_number` | Fixo, independe do tamanho do re-raise |
| `secondRoundAdjustmentPowerIncrease` | — | expoente | Soma ao Power na 2ª rodada. | Idem | — |
| `potAdjustment` / `PreFlop` | — | fator | Reduz a equity mínima em `pote/BB/250 × X`. | `bigBlind`, pote lido | Pré-flop o código usa `potAdjustment` (pós-flop) na curva de bet |
| `maxPotAdjustment` / `PreFlop` | — | equity | Teto do ajuste por pote. | — | Na prática ≤ 3%, efeito mínimo |
| `out_multiplier` | 0 | % por out | Reduz a equity mínima em `outs × X %` (flop/turn). | `Outs_Calculator` | Outs contados sem descontar outs "sujos" |
| `opponent_raised_without_initiative_{flop,turn,river}` | 1 | liga/desliga | +10% na equity mínima de bet se o oponente aumentou sem ter a iniciativa. | `other_player_has_initiative`, botão check | Regra binária |
| `{flop,turn,river}_betting_condidion_1` | 1 | liga/desliga | Não aposta se o oponente tem a iniciativa (com botão check). | Idem | — |
| `{flop,turn,river}_bluffing_condidion_1` | 1 / 0 / 0 | liga/desliga | Só blefa se ninguém age antes. | `playersAhead` | — |
| `{turn,river}_bluffing_condidion_2` | 1 | liga/desliga | Não blefa se o oponente tem a iniciativa. | — | — |
| `{Street}BluffMinEquity` / `MaxEquity` | Max = 100 (sem teto) | equity | Faixa em que um check vira blefe (só heads-up, 1ª ação da street). | Condições de blefe | Ignora textura do board e fold equity |
| `{Flop,Turn,River}CheckDeceptionMinEquity` | Turn/River = 0,10 | equity | Acima disso, uma aposta vira check (armadilha). Turn e river só se o robô pagou antes. | Decisão de bet | Padrão 0,10 transformaria quase toda aposta em check (as estratégias usam 0,85 a 1,0) |
| `minimum_bet_size` | 3 | código 1 a 4 | Tamanho mínimo pós-flop: 2 = BetPlus, 3 = ½ pote, 4 = pote. | Botões mapeados na mesa | Só 4 tamanhos possíveis |
| `BetPlusInc` | — | cliques | Cliques no "+" para o BetPlus. | `mouse_increase` da mesa | Tamanho final depende do cliente |
| `increased_preflop_betting` | 1 | código 1 ou 2 | Com 2, permite bet de ½ pote pré-flop. | — | — |
| `betPotRiverEquity` / `betPotRiverEquityMaxBBM` | — | equity / BB | Pot bet no river se equity ≥ X e pote < Y × BB. | `bigBlind` | — |
| `secondRiverBetPotMinEquity` | — | equity | Pot bet ao agir pela 2ª vez no river. | — | — |
| `range_preflop` | 1,00 (100) | fração das classes | Range dos adversários na simulação pré-flop. | `range_of_range` | Medido em classes (P5); simulação sempre heads-up (P6) |
| `range_utg0`…`range_utg5` | 0,2 | fração | Range pós-flop do adversário único, pela posição dele. | Heads-up; reverse table | Só heads-up; vazamento de ~17% (P4) |
| `range_utg6`…`8` | — | fração | Para mesas com mais de 6 lugares. | — | Sem efeito em 6-max |
| `range_multiple_players` | 0,2 | fração | Range de cada adversário em multiway pós-flop. | — | Um único range para todos |
| `range_of_range` | 0 | liga/desliga | Ordena as mãos pela tabela `preflop_equity-50.json`. | `range_*` | — |
| `differentiate_reverse_sheet` | 1 | liga/desliga | Na reverse table (range pela ação), distingue call de raise. | Planilha pré-flop do servidor | — |
| `preflop_override` | 1 | liga/desliga | Decide o pré-flop pela planilha (call/raise por posição e ação) em vez das curvas. | Planilha baixada do servidor (`get_internal`) | **Desligado** nas 4 estratégias |
| `use_relative_equity` | 0 | liga/desliga | Equity relativa ao próprio range. | — | **Quebrado:** gera `RuntimeError` |
| `use_pot_multiples` | 0 | liga/desliga | Curvas em múltiplos do pote, em vez de valores absolutos. | `initialFunds*` | — |
| `collusion` | 1 | liga/desliga | Troca cartas com outros robôs na mesa via servidor. | Servidor | Trapaça; desligado (0) nas 4 estratégias |
| `gather_player_names` | 0 | liga/desliga | Lê nomes e stacks dos adversários por OCR. | OCR | — |
| `minBullyEquity`, `maxBullyEquity`, `bullyDivider` | — | equity / fator | "Modo bully" contra stack curto. | — | **Sem efeito** (`bully()` comentado) |
| `CoveredPlayersCallLikelihoodFlop` | — | fração | Segundo o tooltip, ajustaria os jogadores simulados. | — | **Sem efeito** (não lido) |
| `antibluff_percentage` | 0 | — | — | — | **Sem efeito** |
| `max_abs_fundchange` | 4 | moeda | Só registra mãos com variação ≤ X (filtra erros de OCR). | Logger | Só afeta estatísticas |
| `considerLastGames`, `strategyIterationGames`, `minimumLossForIteration` | — | mãos / moeda | Gatilho do algoritmo genético automático. | Dados do servidor | Ajusta só parâmetros de equity |
| `pokerSite` | — | texto | Sala de origem (PP). | — | Informativo |

## 3. Comportamentos fixos no código (não são parâmetros)

- **Fast fold pré-flop** (`table_screen_based.check_fast_fold`): descarta toda mão que não está na planilha da posição (`UTG+n+1`), mesmo com `preflop_override` = 0. É aqui que os **ranges por posição** de fato entram. A planilha vem do servidor (há uma cópia local, `preflop.xlsx`).
- **Equity pré-flop:** sempre heads-up (2 jogadores); pós-flop, no máximo `total_players − 2`.
- **Empates contam como vitória** e o avaliador tem defeitos em straight flush e quadra no board (P1 a P3).
- **Pot odds:** `maxCallEV` é calculado, mas só vai para o log.
- **Rake e stack efetivo:** não existem no código.
