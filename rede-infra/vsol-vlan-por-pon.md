---
title: VSOL GPON — VLAN por PON e provisionamento automático
description: Configure a OLT VSOL para entregar cada PON em uma VLAN tagged, migrar ONUs existentes e validar as sessões PPPoE no MikroTik.
published: true
editor: markdown
---

# VSOL GPON — VLAN por PON e provisionamento automático

O objetivo é identificar a PON de origem de cada sessão PPPoE pela interface VLAN no concentrador. Na **VSOL V1600G1-B com firmware V1.5.4R**, a porta ETH1 da ONU recebe o tráfego do cliente sem tag. A ONU aplica a VLAN 1 e a OLT traduz essa VLAN conforme a PON. O uplink entrega o quadro com uma única tag.

Por exemplo, um cliente da **PON3** envia PPPoE pela **ETH1**. A OLT traduz a VLAN 1 para **403** e o MikroTik recebe a sessão em **vlan403**.

| Porta | Perfil de linha | VLAN tagged em GE0/4 | Interface no MikroTik |
|---|---|---:|---|
| PON1 | `PON1_401` | 401 | `vlan401` |
| PON2 | `PON2_402` | 402 | `vlan402` |
| PON3 | `PON3_403` | 403 | `vlan403` |
| PON4 | `PON4_404` | 404 | `vlan404` |
| PON5 | `PON5_405` | 405 | `vlan405` |
| PON6 | `PON6_406` | 406 | `vlan406` |
| PON7 | `PON7_407` | 407 | `vlan407` |
| PON8 | `PON8_408` | 408 | `vlan408` |

> **Impacto em produção** — A troca de VLAN pode interromper sessões PPPoE. A OLT também avisa que alterar o aprendizado automático pode desconectar ONUs. Planeje uma janela de manutenção e mantenha um caminho de gerência disponível.

## 1. Registrar o estado inicial e exportar o backup

1. Em **Monitorar → Visão Geral**, anote o modelo, o firmware e a quantidade de ONUs online.
2. Confira as portas ativas em **Switch → Porta Uplink** e **Switch → PON**. Identifique a VLAN de gerência, o PVID e as VLANs com e sem tag antes de alterar a porta.
3. Em **ONU → Serviço Comum**, confira T-CONT, GEMport, serviço, porta de serviço e VLAN da ETH1. Este exemplo usa uma ONU em bridge com um serviço de internet. Separe para análise ONUs com outras VLANs, múltiplos serviços, VEIP ou WAN roteada.
4. Em **Sistema → Gerenciamento de Dispositivos → Arquivo de Configuração**, clique em **Exportar arquivo de configuração**. Confirme o download e guarde o arquivo em local restrito.

![Tela de exportação do backup e botão Salvar configuração na parte inferior](/assets/screenshots/rede-infra/vsol-vlan-por-pon/backup.png)

## 2. Cadastrar uma rede por VLAN no LHISP e preparar o uplink

No exemplo, a **GE0/4** da OLT está ligada à **sfp-sfpplus4** do MikroTik. Adapte as portas à instalação.

1. No LHISP, acesse **Rede e Infraestrutura → Servidores** e confira se o MikroTik está cadastrado como **Servidor de Acesso/PPPoE**. Se necessário, siga o guia [Cadastrar servidor](/rede-infra/cadastrar-servidor).
2. Em **Rede e Infraestrutura → Redes → Novo**, [cadastre uma rede de acesso](/rede-infra/cadastrar-rede) para cada VLAN da tabela. Selecione o concentrador e a interface VLAN correspondente. Para a tecnologia **GPON**, informe a OLT, o slot, a porta PON, o uplink e a VLAN. Por exemplo, na **PON3**, use a interface `vlan403`, o uplink **GE0/4** e a VLAN **403**.
3. Salve cada rede. O LHISP cria automaticamente o servidor PPPoE na interface da rede. Neste exemplo, são oito redes, de `vlan401` a `vlan408`. Mantenha o serviço anterior disponível durante a migração.
4. Como o LHISP também solicita a configuração do uplink da OLT, confira em **Switch → VLAN** quais VLANs de 401 a 408 já existem. Se faltar alguma, use **Criar**, informe apenas as VLANs ausentes e clique em **Enviar**.
5. Confira se **GE0/4** aparece em **Portas Tag** nas oito VLANs. Se necessário, edite a VLAN pelo ícone de lápis, marque **Tag** na linha **GE0/4** e envie.

A GE0/4 já operava em modo **Hybrid**, com PVID 1 e VLAN 1 **Untag**. Esses valores foram preservados. Mantenha a configuração nativa da sua rede e evite alterar as demais portas.

![VLANs 401 a 408 com GE0/4 em Portas Tag e VLAN 1 preservada em Portas Untag](/assets/screenshots/rede-infra/vsol-vlan-por-pon/vlans.png)

## 3. Migrar ONUs já cadastradas

O aprendizado automático atende novas ONUs. Para as já cadastradas, confira o mapeamento existente em **ONU → Serviço Comum → Porta de serviço**.

1. Selecione a PON e escolha uma ONU de teste. Confirme que ela usa porta de serviço 1, GEMport 1 e VLAN de usuário 1.
2. Neste firmware, **Criar** com a mesma porta de serviço atualizou o mapeamento existente. Preencha os campos abaixo e clique em **Enviar**.
3. Reabra a tabela. Confira a VLAN de destino, o modo **1:1** e o estado **Ativado**. Valide a sessão no MikroTik antes de prosseguir.
4. Repita por PON. Use listas ou intervalos apenas para ONUs que compartilhem os mesmos parâmetros. Preserve cadastros sem serviço até identificar o provisionamento correto.

| Campo | Exemplo na PON8 |
|---|---|
| Lista de ONUs | Primeiro `1`, depois `2-65` se todas forem compatíveis |
| Modo | CVLAN |
| Porta de serviço | 1 |
| Gemport ID | 1 |
| VLAN do Usuário | 1 |
| Traduzir VLAN | 408 |
| Traduzir SVLAN | Deixar em branco |

Na PON1, use **401** em **Traduzir VLAN**. A VLAN do usuário continua **1**. A mesma regra vale para as outras PONs.

## 4. Criar os perfis para novas ONUs

### Perfil de serviço comum à ETH1

Em **Perfil → Perfil → Serviço**, crie o perfil `ETH1_VLAN1` com um ID disponível. No exemplo foi usado o ID 1. Edite o perfil, abra **PortoVLAN → Criar** e selecione **Tag**, tipo **Eth**, porta **1**, VLAN **1** e prioridade **0**. Clique em **Enviar**.

![Perfil de serviço com a porta eth_0/1 em modo Tag e VLAN 1](/assets/screenshots/rede-infra/vsol-vlan-por-pon/eth.png)

### Um perfil de linha por PON

Em **Perfil → Perfil → Linha → Criar**, informe o ID e o nome. No exemplo, o ID coincide com a VLAN de saída. Edite o perfil e crie os itens na ordem abaixo, enviando cada formulário.

| Aba | Valores para a PON1 |
|---|---|
| Tcont | ID 1, nome `tcont_1`, perfil DBA `default1` já usado na rede |
| Gemport | ID 1, nome `gem_1`, Tcont 1, estado ativo |
| Serviço | Nome `ser_1`, Gemport 1, modo Tag, lista de VLANs `1` |
| Porta de serviço | Modo CVLAN, porta 1, Gemport 1, VLAN do usuário 1, traduzir VLAN 401, sem SVLAN |

Confira se o perfil DBA corresponde à política de banda da instalação. Repita para as demais portas, alterando o ID, o nome e **Traduzir VLAN** conforme a tabela inicial. Mantenha o mapeamento fixo, sem incremento por ONU.

![Perfil de linha 401 com VLAN inicial e final 1 e tradução para 401](/assets/screenshots/rede-infra/vsol-vlan-por-pon/linha.png)

## 5. Vincular os perfis ao aprendizado automático

Em **ONU → Aprendizado Automático**, configure os vínculos por porta.

1. Mantenha o perfil de ONU `default`, **Plug and play** habilitado, **Padrão VLAN** em 1 e **Variável VLAN** desabilitada.
2. Em cada linha, habilite **Ativar** e **Plug and play**. Escolha o **Perfil de Linha** correspondente à PON e o **Perfil SRV** `ETH1_VLAN1`.
3. Revise as oito linhas antes de clicar em **Enviar**. Confirme o aviso de desconexão dentro da janela de manutenção.
4. Clique em **Atualizar** e confira se os vínculos permaneceram corretos.

![Aprendizado automático com perfis PON1_401 a PON8_408 e serviço ETH1_VLAN1](/assets/screenshots/rede-infra/vsol-vlan-por-pon/auto.png)

## 6. Validar e salvar

- **OLT** — Em **Switch → MAC**, procure a VLAN de destino na ONU e no uplink. Compare a quantidade de ONUs online com o registro inicial.
- **MikroTik** — Confira o tráfego e as sessões PPPoE na interface VLAN esperada. A interface física continua mostrando tráfego agregado.
- **Nova ONU** — Conecte uma ONU compatível ainda não cadastrada na PON1. Confira os perfis em **Perfil → Vincular Perfil**, a tradução para 401 e a autenticação PPPoE em `vlan401`. Teste a navegação e repita em outra PON com outra ONU nova.

Na migração observada, somente a PON8 tinha clientes online. As sessões passaram da interface física para `vlan408` e a contagem de ONUs online voltou ao valor inicial. Os vínculos automáticos foram conferidos na configuração salva. O teste físico com uma ONU nova ficou pendente.

Em **Sistema → Gerenciamento de Dispositivos → Arquivo de Configuração**, clique em **Salvar configuração**. Aguarde a confirmação e exporte uma segunda cópia para comparar com o backup inicial.

## Se o PPPoE não conectar

| Sintoma | O que conferir |
|---|---|
| ONU online, sem MAC na VLAN de destino | ETH1, GEMport, VLAN do usuário e tradução da porta de serviço |
| MAC na VLAN correta, sem sessão PPPoE | Tag na GE0/4, transporte até o concentrador, VLAN ID e vínculo da rede com o servidor e a interface VLAN no LHISP |
| ONU nova com VLAN incorreta | PON selecionada, perfil de linha associado, perfil SRV e vínculo efetivamente aplicado |

Se a ONU de teste perder o serviço, interrompa o lote. Restaure o mapeamento anterior dessa ONU e confira a reconexão. Se necessário, reverta os vínculos de aprendizado e os demais mapeamentos alterados. Só remova VLANs depois de confirmar que nenhum serviço depende delas. A restauração integral do backup substitui a configuração e reinicia a OLT.

Veja também [integração da OLT V-Solutions com o LHISP](/rede-infra/olt-v-solutions) e [cadastro GPON OLT](/rede-infra/gpon-olt).
