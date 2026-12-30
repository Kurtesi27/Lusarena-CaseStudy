# Algoritmo de Classificação (Elo)

O motor de *rating* utiliza um reajuste linear adaptativo (inspirado em mecânicas competitivas tipo FACEIT) em vez de uma curva logística clássica, priorizando previsibilidade e auditoria.

## Formulação Matemática (Duelos 1v1)
1. **Diferença adaptativa:**
   $$\alpha = \frac{|R_B - R_A|}{50}$$
2. **Stake base ($K = 25$):**
   - Cenário de *upset* (vitória do *underdog* ou derrota do favorito): $\text{stake} = 25 + \alpha$.
   - Cenário esperado: $\text{stake} = 25 - \alpha$.
3. **Clamping e piso mínimo:**
   $$\Delta \text{Elo}_{\text{final}} = \text{clamp}(\text{round}(\text{stake}), 10, 40)$$
   $$R'_A = \max(500, R_A \pm \Delta \text{Elo}_{\text{final}})$$

## Variantes de Modo
- **Equipas:** calcula-se a média aritmética do *rating* de cada elenco, aplica-se o cálculo linear e propaga-se a variação de forma uniforme aos membros.
- ***Battle Royale*:** política fixa fora do diferencial par-a-par (+50 para o vencedor isolado; -10 para os restantes, respeitando o piso de `500`).

## Cenários de Referência (Simulação do Relatório)
| Cenário | Elo A | Elo B | Diferença | Vencedor | Variação A | Variação B |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| Equilíbrio | 1000 | 1000 | 0 | Jogador A | +25 | -25 |
| Ligeiro favoritismo | 1050 | 1000 | 50 | Jogador A | +24 | -24 |
| Desequilíbrio maior | 1300 | 1000 | 300 | Jogador A | +19 | -19 |
| Teto máximo (*upset*) | 1000 | 1800 | 800 | Jogador A | +40 | -40 |
| Piso de variação | 1800 | 1000 | 800 | Jogador A | +10 | -10 |
| Retenção no piso (500) | 1100 | 505 | 595 | Jogador A | +13 | -5 |

## Roadmap / Futuro
- Deteção de anomalias / *match-fixing* por ML sobre `EloHistory`.
