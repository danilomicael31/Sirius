# 🤖 Sistema de IA — Inimigos Missão 3

> **Status:** 🔴 A preencher (prioridade protótipo)  
> **Relacionado:** [[07_Prototipo/Missão 3 - Julgamento de Campo]] · [[04_Game_Design/Mecânicas Core - Movimentação, Tiro, Dash e Balões de Diálogo]]

---

## 🧠 Arquitetura Base (State Machine)

```
                    ┌─────────┐
                    │  IDLE   │
                    └────┬────┘
           detect player │
                    ┌────▼────┐
                    │  ALERT  │──► acionar alarme (Olheiro)
                    └────┬────┘
              in range │
                    ┌────▼────┐
         ┌──────────│ COMBAT  │──────────┐
         │          └────┬────┘          │
    low HP          cover │         no LOS
         │          ┌────▼────┐          │
         │          │  COVER  │          │
         │          └────┬────┘          │
         │               │ peek/shoot    │
         ▼               ▼               ▼
    ┌─────────┐    ┌─────────┐    ┌─────────┐
    │  FLEE   │    │ ATTACK  │    │ SEARCH  │
    └─────────┘    └─────────┘    └─────────┘
                         │
                    ┌────▼────┐
                    │  DEAD   │
                    └─────────┘
```

---

## 👁️ Olheiro

| Parâmetro | Valor (draft) |
|-----------|---------------|
| HP | <!-- baixo --> |
| Velocidade | Alta (zigue-zague) |
| Dano | Molotov — área, fogo persistente |
| Prioridade | Alarme > Molotov > Fuga |

### Estados Específicos
- **PATROL:** <!-- -->
- **FLEE_ZIGZAG:** movimento errático em 8 direções
- **THROW_MOLOTOV:** range máximo, telegraph visual
- **TRIGGER_ALARM:** interação com objeto de cenário

### Função de Design
Força **Dash** e priorização de alvos rápidos.

---

## 🔫 Vapor

| Parâmetro | Valor (draft) |
|-----------|---------------|
| HP | <!-- médio --> |
| Velocidade | Média |
| Arma | Revólver .38 — 3 tiros por rajada |
| Comportamento pós-tiro | Corre para cover |

### Estados Específicos
- **SHOOT_BURST:** 3 projéteis, pausa
- **SEEK_COVER:** pathfinding para caixa mais próxima
- **PEEK_AND_SHOOT:** alterna cover ↔ exposição

### Função de Design
Testa **flanqueamento** e tiro tático em arena Side-Scroll.

---

## 💪 Contrabandista (Heavy)

| Parâmetro | Valor (draft) |
|-----------|---------------|
| HP | Alto |
| Velocidade | Lenta |
| Arma | Espingarda cano serrado — spread amplo |
| Wind-up | <!-- telegraph longo antes do tiro --> |

### Estados Específicos
- **ADVANCE:** avanço lento em direção ao jogador
- **AIM_SHOTGUN:** telegraph + spread cone
- **RELOAD:** janela de vulnerabilidade

### Função de Design
Mini-barreira. Exige **Active Reload** para eliminar antes do tiro.

---

## 📊 Tabela de Transições Global

| De | Para | Condição |
|----|------|----------|
| IDLE | ALERT | Player entra em aggro range |
| ALERT | COMBAT | LOS confirmada |
| COMBAT | COVER | Vapor: após 3 tiros |
| COMBAT | DEAD | HP ≤ 0 |
| * | FLEE | Olheiro: HP crítico ou alarme acionado |

---

## 🔧 Notas de Implementação (Engine)

- Component-based: `HealthComponent`, `AIStateMachine`, `WeaponComponent`, `CoverSensor`
- Hitstop 0.05s em todo dano aplicado
- Sangue #D90429 pinta tileset ao morrer
