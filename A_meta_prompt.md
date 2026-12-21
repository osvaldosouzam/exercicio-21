# Parte A — Meta-prompt

> **Instrução:** cole o meta-prompt abaixo no **Gemini** para que ele elabore um **prompt de Deep Research** completo. Revise ou adapte o que quiser antes de enviar. Este arquivo deve conter o **meta-prompt** (não a resposta do Gemini).

---

Atue como um especialista em engenharia de prompts e pesquisa sobre serviços públicos digitais no Brasil.

Preciso que você **elabore um prompt detalhado para um assistente de Deep Research realizar uma pesquisa abrangente** sobre o seguinte serviço público:

- **Serviço:** Atendimento ao Seguro-Desemprego pela URA (Unidade de Resposta Audível) da Caixa Econômica Federal.
- **Canal principal:** Telefônico (URA / menu de voz, incluindo eventual transbordo para atendimento humano e encaminhamento para outros canais como aplicativo, site ou posto físico/agência).
- **Órgãos envolvidos:** Caixa Econômica Federal (agente operador/pagador) e Ministério do Trabalho e Emprego (gestor da política pública), além de outros órgãos que participam da cadeia.

**Problema e objetivo:**
Quero mapear **todos os atores** que participam direta ou indiretamente da jornada do cidadão nesse serviço — desde a ligação inicial até a resolução ou desistência. Não busco apenas quem fala com o cidadão na linha de frente: preciso enxergar **atores humanos, sistemas automatizados e atores invisíveis** (quem normatiza a política, quem define regras de negócio e scripts da URA, quem opera e supervisiona a central de atendimento, quem fornece e mantém a tecnologia/infraestrutura de telecomunicações e URA, quem integra bases de dados na retaguarda, quem realiza auditoria, controle externo, ouvidoria e proteção de dados).

**Uso posterior dos dados:**
O resultado dessa pesquisa será submetido a uma **auditoria adversarial** por outro assistente de IA e, em seguida, usado como contexto principal em uma sessão interativa de tomada de decisão (`/grill-me`) para construir um mapa final de atores (tabela RACI ou diagrama Mermaid). Por isso, preciso de um contexto rico, verificável e bem fundamentado — sem lacunas graves nem afirmações vagas.

**O que o prompt de Deep Research deve pedir explicitamente:**
1. Descrição da jornada ponta a ponta do cidadão na URA do Seguro-Desemprego da Caixa (entradas, menus, integrações, transbordos, exceções, saídas e pontos de atrito conhecidos).
2. Levantamento exaustivo de atores divididos por categoria/camada (demandantes, linha de frente, sistemas automatizados/retaguarda, gestão e operação, fornecedores/parceiros de TI e telecom, normatização/governança, controle/auditoria/ouvidoria/LGPD).
3. Papel, responsabilidades, entradas e saídas de cada ator na jornada.
4. Bases normativas, contratos ou documentos oficiais brasileiros que sustentam a participação de cada ator (ex.: leis, resoluções do CODEFAT, normativos do MTE/Caixa, portais oficiais).
5. Separação explícita entre o que tem evidência documental pública e o que é inferência, prática comum de mercado ou ponto em aberto que exige confirmação.

Entregue apenas o **prompt pronto para copiar e colar** em um assistente de Deep Research, estruturado de forma clara e objetiva.
