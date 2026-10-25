# rgarage_pursuitv2 — Instalação no VRPeX

---

## 1. Dependências

Inicie estes **antes** do `rgarage_pursuitv2` no `server.cfg`:

```cfg
ensure vrpex
ensure oxmysql
ensure ox_lib
ensure rgarage_pursuitv2
```

## 2. Banco de dados

Não precisa rodar nada: as duas tabelas são criadas no primeiro start.

- `rgarage_pursuit_led` — a posição do LED de cada modelo de viatura
- `rgarage_pursuit_ref` — as referências de classe capturadas no jogo

O `rgarage_pursuitv2.sql` fica na pasta para instalação manual. Sem banco? Use
`config.Storage = "file"` e tudo vai para arquivos JSON dentro do resource.

## 3. config.lua

```lua
config.Framework = "vrpex"
config.Language  = "pt_br"   -- en, pt_br, es, fr, de, it, ru, zh, ja, ko
```

## 4. fxmanifest.lua

Deixe esta linha **ativa**:

```lua
server_scripts {
    '@vrp/lib/utils.lua',
    'modules/bridge/server.lua',
    'server/main.lua'
}
```

## 5. Quem pode ligar

```lua
config.Access = {
    groups     = { ["policia.permissao"] = true },   -- {} = qualquer um dirigindo uma viatura listada
    tierGroups = {
        ["S"] = { ["policia.comando"] = true },
    },
}
```

Nome de **grupo ou permissão** do VRPeX, do jeito que a sua base escreve. O valor é sempre `true`.
`tierGroups` é opcional: uma exigência a mais para uma classe.

As ferramentas da staff (`/pursuitled`, `/pursuitref`, `/pursuittest`, `/pursuitlist`) têm
cada uma o seu `groups` no `config.lua`. **Admin com a ace `admin` sempre pode usar.**

## 6. As viaturas

Uma linha por nome de spawn em `config.Vehicles`:

```lua
config.Vehicles = {
    ["police"]  = { maxTier = "A" },   -- vai até a A
    ["police3"] = { maxTier = "S" },
    ["police2"] = { maxTier = "S", adjust = { S = { grip = -5 } } },   -- 5% menos aderência na S
}
```

Massa, dano, freio, esterço e suspensão vêm sempre do `handling.meta` da viatura. O script só
mexe em arrancada, velocidade final, troca de marcha, arrasto, resposta do motor e aderência.

## 7. As classes

A escada padrão é **D, C, B, A, S** (da mais fraca para a mais forte). Cada classe copia uma
**referência**: o handling de um carro civil típico daquela classe no seu servidor. A viatura
recebe esses números **mais uma pequena vantagem** (`config.PoliceEdge`, por padrão +6% de
arrancada, +2% de velocidade final, +5% de aderência). Em toda classe ela fica um pouco acima
dos carros que persegue, nunca muito acima.

**O jeito fácil: capturar no jogo.** Sente num carro civil original típico da classe (sem chip,
sem remap) e digite:

```
/pursuitref A
```

O script copia os números desse carro como classe A, e toda viatura na A já passa a usar. Uma
vez por classe. `/pursuitref` sozinho mostra o que cada classe usa; `/pursuitref A reset` volta
para o `config.lua`.

Pode ser um civil 4x4: o script tira a tração dos números e põe de volta em cada viatura
(`config.DriveLayout`), então uma viatura 60/40 é comparada com um civil 60/40.

**Ou à mão:** escreva os números do civil na tabela `reference` de cada classe em `config.Tiers`.

## 8. O LED no para-brisa

Toda viatura ligada mostra a letra da classe **para todos os jogadores em volta**: quem está
fugindo sabe o que vem atrás. O motorista vê a classe no indicador da tela.

Posicione uma vez por modelo: entre na viatura e digite `/pursuitled`. **E** mover, **R** girar,
**Q** local/mundo, **botão direito** câmera, **PgUp/PgDn** zoom, **Shift/Ctrl** altura, **ENTER**
salva, **BACKSPACE** cancela. Depois de posicionar todos, `config.LedEditor.enabled = false`.

As letras são `led/<classe>.png` (128x128, fundo transparente): troque o arquivo para mudar a
letra ou a cor.

## 9. Conferir

1. Na viatura, `/pursuittune` mostra no F8 os números de cada classe naquele carro.
2. Numa reta longa e plana, parado: `/pursuittest`, acelere tudo, solte para terminar. Uma vez
   por classe (**U** entre uma e outra) e uma num civil: o F8 mostra 0-100, 0-160 e máxima lado
   a lado.

## 10. Comandos e teclas

| Tecla / comando | Quem | O que faz |
|---|---|---|
| **Y** | motorista | Liga / desliga (liga direto na última classe usada no modelo) |
| **U** | motorista | Próxima classe permitida (só ligado) |
| `/pursuithud` | motorista | Arrastar o indicador. `/pursuithud reset` volta ao canto |
| `/pursuittune` | quem estiver numa viatura listada | Números de cada classe no F8 |
| `/pursuitled` | staff | Posicionar o LED do modelo. `remove` apaga |
| `/pursuitref <classe>` | staff | Copiar o carro como referência da classe. `reset` volta ao config |
| `/pursuittest` | staff | Cronometra 0-100, 0-160 e máxima. `clear` / `show` |
| `/pursuitlist` | staff (e console) | Viaturas ligadas: classe, placa, policial, há quanto tempo. GPS ao clicar |

## 11. Integração

```lua
-- client
exports['rgarage_pursuitv2']:GetPursuitTier()          -- tier id of the car I drive, or nil
exports['rgarage_pursuitv2']:IsPursuitOn()             -- true / false
exports['rgarage_pursuitv2']:GetVehicleTier(vehicle)   -- tier id of any car near me, or nil
AddEventHandler('rgarage_pursuitv2:client:tierChanged', function(vehicle, tierId) end)  -- nil = off

-- server
exports['rgarage_pursuitv2']:GetVehicleTier(vehicle)   -- tier id, or nil
exports['rgarage_pursuitv2']:GetActivePursuits()       -- { { netId, tier, plate, source, onMinutes, tierMinutes }, ... }
AddEventHandler('rgarage_pursuitv2:tierChanged', function(netId, tierId, source, plate) end)  -- false = off
```

Use them to show the tier in your MDT, dispatch or HUD.

## Problemas comuns

**"rgarage_pursuit is running... v2 stays inactive"** no console: uma versão antiga do Pursuit
está ligada. Pare ou remova; as duas usam as mesmas teclas.

**O LED não aparece:** o modelo ainda não tem posição (`/pursuitled`) ou os modelos do LED não
carregaram. Rode `refresh` e `ensure rgarage_pursuitv2` depois de copiar os arquivos.

**O carro parece igual em toda classe:** meça com `/pursuittest`. Se os números não mudam, outro
script está reescrevendo o handling da viatura (chip, remap). Deixe as viaturas fora dele.
