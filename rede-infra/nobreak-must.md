---
title: Nobreak MUST HBP1500 — configurações recomendadas pela Ensolar
description: Como conferir os 13 ajustes do painel MUST e salvar alterações conforme a orientação da Ensolar.
published: true
editor: markdown
---

# Nobreak MUST HBP1500 — configurações recomendadas pela Ensolar

A [Ensolar](https://ensolarenergia.com/collections/nobreaks-e-geradores) recomenda os valores abaixo para o nobreak MUST demonstrado em seu vídeo de orientação. Use o número do menu e o código do visor para identificar cada ajuste.

## Identificação do equipamento

Confira os dados da etiqueta do equipamento de referência antes de usar a tabela.

| Característica | Especificação da etiqueta |
|---|---|
| Modelo | MUST HBP1500 |
| Variante (MD) | `HBP15-1012` |
| Bateria | 12,8 V · 100 Ah · 1.280 Wh |
| Entrada CA | 230 V · 50/60 Hz · 5,9 A · monofásica |
| Saída CA | 230 V · 1.000 W · 50/60 Hz · 4,4 A · monofásica |

> A identificação vem da etiqueta da unidade de referência. O vídeo não mostra a etiqueta da unidade demonstrada. Confirme com a Ensolar a compatibilidade dos ajustes, especialmente as tensões dos menus SE 07 a SE 09, se o modelo ou a bateria forem diferentes.

## Como conferir o painel

![Painel do nobreak MUST com visor e teclas de navegação](/assets/screenshots/rede-infra/must-painel.jpg)

1. Mantenha pressionada a tecla de **engrenagem** até aparecer `SE 01`.
2. Compare o valor da linha superior direita com a tabela. O código do ajuste aparece logo abaixo do valor.
3. Dê um toque curto na **engrenagem** para avançar ao próximo menu. Repita até `SE 13`.
4. Para apenas consultar, evite as setas. Elas alteram o valor selecionado.

## Valores recomendados

| Menu | Código no visor | Valor recomendado |
|---|---|---|
| SE 01 | `oUtF` | `SbU` |
| SE 02 | `ACUP` | `On` |
| SE 03 | `dCUP` | `On` |
| SE 04 | `SoC` | `30P` |
| SE 05 | `ACIn` | `APL` |
| SE 06 | `CHrF` | `SnU` |
| SE 07 | `bLoF` | `11.8` V |
| SE 08 | `PUbL` | `12.0` V |
| SE 09 | `PUbr` | `14.0` V |
| SE 10 | `dISP` | `On` |
| SE 11 | `bEEP` | `On` |
| SE 12 | `LrSt` | `Lr3` |
| SE 13 | `oFrE` | `60.0` Hz |

No **SE 01**, a Ensolar mostra as opções `UtI` e `SOL` durante a demonstração das setas. O valor recomendado é **`SbU`**.

## Como alterar e salvar

1. Registre os valores atuais antes de editar.
2. No menu correspondente, use **▲** ou **▼** para selecionar o valor desejado.
3. Confira os ajustes e mantenha pressionada a tecla **Voltar** até o visor retornar à tela inicial.
4. Abra o menu novamente e confira se os valores foram gravados.
