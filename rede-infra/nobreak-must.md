---
title: Nobreak MUST HBP1500 — configurações recomendadas pela Ensolar
description: Comparação dos 13 ajustes do HBP15-1012, impacto na autonomia e limites do religamento automático após sobrecarga.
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

## Configuração registrada e recomendação da Ensolar

**9 dos 13 ajustes mudam.** A coluna “Registro inicial” reproduz as fotos de 30/12/2026 de uma unidade. Os menus **02, 06, 08 e 11** permanecem iguais. Registre os valores de cada POP antes de aplicar mudanças.

| Menu | Visor | Registro inicial | Ensolar | Efeito do ajuste recomendado |
|---|---|---|---|---|
| SE 01 | `oUtF` | `UtI` | **`SbU`** | Prioriza solar, depois bateria e por último a rede. |
| SE 02 | `ACUP` | `On` | `On` | Ativa as tomadas CA ao ligar. |
| SE 03 | `dCUP` | `OF` | **`On`** | Ativa as saídas de corrente contínua ao ligar. |
| SE 04 | `SoC` | `10P` | **`30P`** | Eleva de 10% para 30% o limite de desligamento por carga baixa. |
| SE 05 | `ACIn` | `dEF` | **`APL`** | Amplia a faixa de entrada CA indicada no manual. |
| SE 06 | `CHrF` | `SnU` | `SnU` | Permite recarga pela rede e por energia solar. |
| SE 07 | `bLoF` | `11.5` V | **`11.8` V** | Interrompe a descarga em uma tensão mais alta. |
| SE 08 | `PUbL` | `12.0` V | `12.0` V | Define a tensão da bateria para transferir a carga à rede em `SbU` ou `SOL`. |
| SE 09 | `PUbr` | `13.5` V | **`14.0` V** | Exige tensão maior para voltar ao modo bateria em `SbU` ou `SOL`. |
| SE 10 | `dISP` | `OF` | **`On`** | Mantém a iluminação do visor ligada. |
| SE 11 | `bEEP` | `On` | `On` | Mantém o aviso sonoro ativo. |
| SE 12 | `LrSt` | `Lr0` | **`Lr3`** | Permite até três tentativas de religamento após sobrecarga. |
| SE 13 | `oFrE` | `ACI` | **`60.0` Hz** | Seleciona 60 Hz para a saída do inversor. Em `ACI`, a frequência acompanha a entrada CA. |

## O que conferir antes de alterar um POP

### Prioridade e reserva de bateria — SE 01, 08 e 09

Em `UtI`, a rede alimenta as cargas enquanto estiver disponível. Em `SbU`, a bateria pode alimentar o POP mesmo com a rede presente. **Sem painéis solares**, isso pode aumentar os ciclos de descarga e deixar menos reserva para uma queda de energia. Se a prioridade do POP for manter a bateria cheia para emergências, confirme com a Ensolar a escolha de `SbU`.

O vídeo mostra `UtI` e `SOL` ao demonstrar as setas e volta a `SbU`. Os limites de transferência de **12,0 V** e **14,0 V** referem-se à tensão da bateria.

### Autonomia estimada — SE 04 e 07

Considerando apenas o SE 04, elevar o limite de 10% para 30% reduz em **22,2%** a energia disponível para uso a partir da carga plena. A diferença é de 256 Wh antes das perdas.

| Estimativa | Limite de 10% | Limite de 30% |
|---|---:|---:|
| Energia utilizável da bateria | 1.152 Wh | 896 Wh |
| Autonomia com 100 W | 10 h 22 min | 8 h 04 min |
| Autonomia com 150 W | 6 h 55 min | 5 h 23 min |

Cálculo em horas = 1.280 Wh × fração utilizável × 0,90 ÷ carga em watts. A estimativa considera bateria cheia, carga constante e eficiência hipotética de 90%. O consumo interno, o desgaste e o corte por tensão do SE 07 podem antecipar o desligamento. Para dimensionar o POP, use a autonomia medida com a carga real.

### Tensão de entrada e bypass — SE 05

O [manual do HBP1500, página 9](https://storage.ua.prom.st/3106381_manual_hbp1500.pdf#page=11) indica **170–280 V** em `dEF` e **90–280 V** em `APL`. A [ficha da MUST](https://www.mustpower.com/product/hbp1500-series-600w-1200w-640wh-1280wh/) informa **176–278 V CA ±3%** para a série, sem separar os modos.

Em bypass, a rede alimenta as cargas. A faixa de entrada aceita pelo nobreak, por si só, não garante a tensão entregue às tomadas. **Antes de usar `APL`**, confirme com a Ensolar a faixa de saída em bypass para a unidade instalada e compare-a com a faixa permitida pelas fontes dos equipamentos do POP.

### Sobrecarga e curto-circuito — SE 12

Com `Lr0`, uma sobrecarga bloqueia a saída sem tentativa automática. Com `Lr3`, o nobreak pode recuperar a saída após uma sobrecarga transitória. O ajuste não elimina a causa da falha.

| Código | Significado | Conduta |
|---|---|---|
| `E-01` | Sobrecarga com recuperação automática habilitada | Verifique a carga conectada e registre se a saída voltou. |
| `E-11` | Bloqueio por sobrecarga, com tentativas desativadas ou esgotadas | Corrija a sobrecarga antes de reiniciar manualmente. |
| `E-00` | Curto-circuito na saída | Mantenha a saída desligada e acione a equipe técnica. O `Lr3` não se aplica. |

## Como alterar e salvar

1. Registre os valores atuais antes de editar.
2. No menu correspondente, use **▲** ou **▼** para selecionar o valor desejado.
3. Confira os ajustes e mantenha pressionada a tecla **Voltar** até o visor retornar à tela inicial.
4. Abra o menu novamente e confira se os valores foram gravados.

## Referências

- [Site da Ensolar](https://ensolarenergia.com/) e [catálogo de nobreaks e geradores](https://ensolarenergia.com/collections/nobreaks-e-geradores). Os valores recomendados foram transcritos do vídeo de orientação da Ensolar.
- [Manual MUST HBP1500 em inglês (PDF)](https://storage.ua.prom.st/3106381_manual_hbp1500.pdf) — cópia hospedada por terceiros. Consulte as páginas impressas 8 a 10 para os menus e 10 a 12 para falhas e diagnóstico.
- [Especificações da série HBP1500 no site da MUST](https://www.mustpower.com/product/hbp1500-series-600w-1200w-640wh-1280wh/) — coluna HBP15-1012.
