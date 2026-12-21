# Parte C — Mapa de Atores da Jornada

- **Serviço analisado:** Atendimento ao Seguro-Desemprego pela URA da Caixa (`0800 726 0207` — Atendimento CAIXA Cidadão)
- **Formato escolhido:** Formato A — Tabela RACI (definido na Rodada 8 da sessão `/grill-me`)
- **Escopo decidido nas rodadas 1 a 7 de `C_grill_transcript.md`:**
  - **Modalidade:** apenas **trabalhador formal** (doméstico, bolsa de qualificação, resgatado e seguro-defeso fora de escopo — Rodada 1).
  - **Fronteira inicial e final:** estritamente a ligação ao **`0800 726 0207`**, iniciando em `t=0` quando o trabalhador disca e encerrando ao término da chamada (Empregador, agências, lotéricas, `158`, SINE e SRTEs fora do mapa principal — Rodadas 2 e 4).
  - **Critério documental:** fornecedores/BPO não confirmados (como Plansul e operadora específica do tronco `0800`) ficam fora do mapa principal (Rodada 3).
  - **Atores invisíveis e camadas incluídos:** núcleo institucional + controle externo (Rodada 5), acessibilidade + segunda instância + LGPD (Rodada 6), financiamento pelo FAT e teleatendente humano com ressalva explícita (Rodada 7).

---

## Tabela RACI da Jornada (15 atores distintos)

| # | Ator | Categoria | Responsável (R) | Aprovador (A) | Consultado (C) | Informado (I) | Entra na jornada | Sai da jornada |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Trabalhador/cidadão beneficiário | Demandante (trabalhador formal) | Originar a chamada ao `0800 726 0207`, interagir com a URA ou canais de acessibilidade/segunda instância | — | — | Status da parcela/pagamento, orientações e protocolo (quando houver) | `t=0` (discagem ao `0800 726 0207`) | Resolução na chamada, encaminhamento ou encerramento/desistência |
| 2 | URA do `0800 726 0207` | Sistema de atendimento (CAIXA Cidadão — eletrônico) | Executar autoatendimento eletrônico 24h/7d sobre informações abrangidas pelo canal *(árvore exata e regras de autenticação em aberto)* | — | — | — | `t=0` (recepção da chamada) | Conclusão do autoatendimento, tentativa de transbordo ou encerramento |
| 3 | Teleatendente humano da Central CAIXA Cidadão | Linha de frente `[papel geral comprovado; transbordo do submenu SD em aberto]` | Prestar atendimento humano nas janelas gerais do número (seg–sex 8h–21h, sáb 10h–16h) | — | — | — | Eventual transbordo da URA dentro do horário humano | Conclusão da orientação ou encerramento da chamada |
| 4 | Canal `0800 726 2492` | Acessibilidade (telefônico) | Prestar atendimento telefônico 24h/7d para pessoas surdas ou com deficiência auditiva/fala | — | — | — | Quando o cidadão opta pelo canal acessível | Encerramento da interação acessível |
| 5 | ICOM | Acessibilidade (videochamada em Libras) | Intermediar em Libras, por videochamada via `caixa.gov.br/libras`, o atendimento acionado no **SAC** *(rota distinta do `0800 726 2492`)* | — | — | — | Quando o cidadão inicia videochamada em Libras | Término da mediação no SAC |
| 6 | SAC CAIXA (`0800 726 0101`) | Segunda instância / Reclamações | Registrar reclamações, sugestões, elogios, cancelamentos e informações gerais (24h/7d) | — | — | — | Quando o cidadão escala insatisfação após o canal primário | Resposta/registro da manifestação no SAC |
| 7 | Ouvidoria da Caixa (`0800 725 7474`) | Segunda instância bancária | Tratar reclamações bancárias não solucionadas no SAC/canais primários *(não substitui recurso administrativo do MTE)* | Encerramento da tratativa de ouvidoria bancária | Áreas internas da Caixa (para apuração) | Cidadão manifestante | Quando há reclamação não resolvida no SAC | Resposta conclusiva ao cidadão |
| 8 | Caixa Econômica Federal | Agente Pagador / Operadora contratada (`Contrato nº 07/2026`, Superintendência Nacional Benefícios Sociais e preposto) | Operar o pagamento e o canal bancário, manter o preposto, tratar bloqueios/contestações no fluxo de pagamento e enviar retornos diários de liquidação/rejeições ao MTE/Dataprev | Execução operacional do serviço bancário contratado (nos termos do Contrato nº 07/2026) | — | Demandas via Portal de Demandas/SIRCA e auditorias | Contínuo (disponibilidade do canal e liquidação) | Permanente (retorno de liquidação e prestação de contas) |
| 9 | Ministério do Trabalho e Emprego (MTE) | Gestor da política / Contratante / Controlador LGPD | Gerir a política pública, fiscalizar o Contrato nº 07/2026 (gestor e fiscais técnico/administrativo) e o Contrato nº 20/2024 (Dataprev), e atuar como controlador dos dados no âmbito contratual | Regras operacionais, habilitação/cálculo e decisões do contrato de pagamento | — | Retornos de movimento liquidado, rejeições e comunicações de fraude/controle | Contínuo (pré-requisito da informação servida na jornada) | Permanente (acompanhamento contratual e regulatório) |
| 10 | Dataprev | Retaguarda tecnológica federal (`Contrato nº 20/2024 MTE–Dataprev`) | Processar dados e sustentar a Base Operacional e os sistemas federais do Seguro-Desemprego usados pelo MTE | — | MTE (regras e parâmetros) | Arquivos de movimento liquidado e rejeições retornados pela Caixa | Contínuo (processamento de retaguarda) | Permanente (manutenção e atualização das bases) |
| 11 | CODEFAT | Normatização e governança (Conselho Deliberativo do FAT) | — | Aprovar normas e diretrizes do programa (incluindo designação da Caixa na Res. CODEFAT nº 957/2022, art. 64 § 1º) | MTE (estudos técnicos) | Relatórios de gestão e resultados de auditoria | Contínuo (define as regras estruturantes) | Permanente (revisão normativa periódica) |
| 12 | FAT | Financiamento (Fundo de Amparo ao Trabalhador) | Custear o pagamento das parcelas e a remuneração do Contrato nº 07/2026 (`R$ 2,25` por parcela paga) | — | — | Prestações de contas e devoluções de parcelas não sacadas | Contínuo (lastro financeiro do serviço) | Permanente (conciliação financeira) |
| 13 | TCU | Controle externo (Tribunal de Contas da União) | Conduzir auditorias operacionais e de controles internos (ex.: Acórdãos nº 135/2024 e nº 1.621/2026) | Emitir acórdãos com determinações vinculantes e recomendações | MTE, Caixa e Dataprev (instrução auditada) | Resultados de cumprimento das determinações | Pós-evento / ciclos de auditoria | Emissão e monitoramento do acórdão |
| 14 | Encarregados de Dados (DPOs) institucionais (MTE e Caixa) | Proteção de dados (LGPD) | Atuar na interlocução com titulares e na orientação interna de conformidade com a Lei nº 13.709/2018 *(designação específica para o fluxo da URA em aberto)* | — | Controlador (MTE) e operadora (Caixa) | Incidentes e requisições de titulares | Sob demanda (privacidade/LGPD) | Conclusão do atendimento ou orientação |
| 15 | ANPD | Fiscalização de proteção de dados (LGPD) | Fiscalizar conformidade com a LGPD e apurar incidentes de dados pessoais (art. 55-J da Lei nº 13.709/2018) | Aplicar sanções e diretrizes regulatórias de privacidade | — | Comunicações obrigatórias de incidentes relevantes | Pós-evento / fiscalização | Encerramento da apuração regulatória |

---

## Síntese das decisões de escopo (rastreabilidade com `C_grill_transcript.md`)

- **Rodada 1:** foco exclusivo no **trabalhador formal** (exclui doméstico, bolsa de qualificação, resgatado e seguro-defeso).
- **Rodada 2:** fronteira inicial estrita na discagem ao **`0800 726 0207`** (Empregador fora do mapa).
- **Rodada 3:** rigor documental estrito — exclui fornecedores/BPO não confirmados (Plansul e operadora específica do `0800`).
- **Rodada 4:** fronteira de saída estrita dentro do **`0800 726 0207`** (exclui agências, lotéricas, `158`, SINE e SRTEs).
- **Rodada 5:** inclusão do núcleo institucional + controle externo (**Caixa Econômica Federal**, **MTE**, **Dataprev**, **CODEFAT** e **TCU**).
- **Rodada 6:** inclusão das três camadas de proteção (**Canal `0800 726 2492`**, **ICOM**, **SAC CAIXA**, **Ouvidoria da Caixa**, **Encarregados de Dados/DPOs institucionais** e **ANPD**).
- **Rodada 7:** inclusão do **FAT** e do **Teleatendente humano da Central CAIXA Cidadão** (com ressalva explícita sobre transbordo do submenu SD em aberto).
- **Rodada 8:** adoção do **Formato A — Tabela RACI**.
