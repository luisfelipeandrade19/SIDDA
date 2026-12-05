# SPRINTS — Plano de execução em ciclos (1 bolsista)

**Versão:** 0.1 (rascunho de trabalho)
**Documento-fonte (normativo):** [`ROADMAP/ROADMAP.md`](./ROADMAP.md)
**Natureza deste documento:** plano operacional derivado. **Não** substitui o ROADMAP, **não** cria compromissos de edital e **não** decide escopo de domínio. Em caso de divergência, **prevalece o ROADMAP.md** e, acima dele, o **edital completo/termo de concessão**.

---

## 1. Propósito

Traduzir os marcos, hipóteses, bloqueadoras e critérios do `ROADMAP.md` em **ciclos de trabalho (sprints)** executáveis por **1 bolsista**, com objetivo, prioridade, tarefas concretas, entregáveis, aceite verificável, dependências, riscos e **gate** de decisão em cada ciclo.

Este arquivo serve para:

- dar granularidade semanal/quinzenal ao cronograma da **§5** do ROADMAP;
- transformar as **questões bloqueadoras da §6** em pauta de reunião e registro em ata, **sem** respondê-las por suposição;
- explicitar, em cada ciclo, **o que fazer quando não há dado** (alternativa NO-GO), para que ausência de dados seja **pivot**, não fracasso;
- deixar auditável o que é **Must / Should / Stretch** e o que **não é compromisso padrão**.

## 2. Vínculo com o ROADMAP.md

Cada sprint referencia as seções pertinentes do ROADMAP:

| Tema | Seção do ROADMAP |
|---|---|
| Pergunta e hipóteses (H1–H5) | §3 |
| Plano de dados, fontes e anti-padrões | §4 |
| Cronograma e gates | §5 |
| Dúvidas/bloqueadoras para o orientador | §6 |
| Plano de trabalho do bolsista e checkpoints | §7 |
| Protocolo de validação, métricas e integridade | §8 |
| Riscos e mitigação | §9 |
| Ações concretas das próximas 2 semanas | §10 |
| Critérios de sucesso proporcionais | §11 |

> Nenhuma decisão de domínio (claim, desfecho primário, escolha de coorte, autorização de pivot) é tomada neste arquivo. Quando o ROADMAP diz "a confirmar com o orientador", este arquivo apenas **agenda a confirmação e o registro**.

## 3. Premissas explícitas

1. **Equipe:** **1 bolsista**, com apoio de orientador em checkpoints. As frentes são **sequenciais e priorizadas** (§7 do ROADMAP), não paralelas.
2. **Período provisório:** **05/12/2026 → 31/07/2027**. Datas de início de vigência, encerramento, prazos e entregas obrigatórias **não estão confirmados** e devem ser verificados no **edital completo/termo de concessão** e com orientador/coordenação (§5, §6 do ROADMAP). O PDF da proposta **não** é fonte de calendário.
3. **Capacidade inicial:** nas **duas primeiras semanas** assume-se provisoriamente **4–6 h/semana**, total **8–12 h**. **Não** se presume que esse ritmo se mantenha depois; ver §7 deste documento.
4. **Execução sequencial:** uma frente por vez; o bolsista executa e o orientador valida nos checkpoints (§7 do ROADMAP).
5. **Resultado nulo é válido:** AUC incremental pequena/nula deve ser reportada como achado, não escondida (§8, §11 do ROADMAP).
6. **Sem claim clínico/diagnóstico:** o projeto **não** promete diagnóstico nem triagem precoce de DA. Desempenho de caso-controle **não** comprova detecção precoce (§4, §8, §11 do ROADMAP).
7. **Treino supervisionado para DA é condicionado** a: (a) **pareamento válido imagem + rótulo** por pessoa; (b) **acesso legal/autorização** e, quando aplicável, **CEP/consentimento/LGPD**; (c) contrato de dados acordado antes do treino (§4, §6, §7 do ROADMAP). Sem isso, **não há treino supervisionado para DA**.
8. **Sem financiamento/compute presumidos:** priorizar modelos leves, pesos pré-treinados e eficiência de rótulo (§9 do ROADMAP).

## 4. Como ler cada sprint

- **Prioridade** segue o esquema **Must / Should / Stretch**, ajustável ao longo do projeto:
  - **Must:** mínimo para o ciclo não travar; se não cumprir, aciona plano alternativo.
  - **Should:** desejável; cai primeiro sob restrição de tempo/compute.
  - **Stretch:** só após confirmar dependências (dado/licença/ambiente); nunca vira promessa.
- **Aceite verificável:** critério objetivo e checável (documento existe, tabela preenchida, decisão registrada, métrica reproduzível).
- **Gate:** ponto de decisão que **bloqueia** o próximo passo até registro. Gate não é "aprovação por suposição".
- **Alternativa NO-GO / ausência de dados:** o que fazer se a dependência não existir; **ausência de dado justifica pivot**, não é fracasso (§9, §11 do ROADMAP).
- **Critérios de parada/retorno:** quando interromper e levar ao orientador antes de continuar.

> Datas de cada ciclo são **provisórias** enquanto a vigência não for confirmada (§6). Ajustar após a primeira reunião.

## 5. Visão geral

| Sprint | Período (provisório) | Objetivo central | Must (resumo) | Gate / decisão | Alternativa NO-GO |
|---|---|---|---|---|---|
| **S0** | 05–18/12/2026 | Preparar e realizar 1ª reunião; matriz inicial de fontes; claim/pergunta/GO-NO-GO provisórios | Pauta da §6, ata, matriz verificado vs pendente, critérios GO-NO-GO provisórios | Reunião realizada **ou** tentativa documentada com follow-up | Registrar pendências e responsáveis; não travar |
| **S1** | ~19–31/12/2026 | Fechar documentação da Fase 0 e preparar decisão de dados | Matriz de fontes consolidada; nota de escopo/claim; plano da próxima semana | Bloqueadoras da §6 endereçadas/registradas | Manter tudo como "a verificar"; sem suposição |
| **S2** | Jan/2027 | Decisão de dados; baseline de segmentação/métricas se apropriado; protocolo; **GO/NO-GO antecipado** | Protocolo de dados/validação; decisão de dados registrada; métricas H1 se ambiente/licença ok | **GO/NO-GO fim de janeiro** | Pivot formal para estudo metodológico/segmentação ou desfecho cognitivo delimitado |
| **S3** | Fev/2027 | Formalizar decisão; preparar treino **só se GO**; ou executar pivot | Decisão por escrito; desfecho primário; plano revisado | Escopo travado com orientador | Executar plano alternativo autorizado |
| **S4** | Mar/2027 | Ablation/baselines/explicabilidade **quando o dado permitir** | Tabela de ablation com IC ou justificativa de não execução | Confirmar/registrar nulo | Documentar limitação; sem overclaim |
| **S5** | Abr/2027 | Validação/calibração/confundidores proporcionais ao dado | Relatório de validação; subgrupos; confundidores | Ajustar claim ao resultado | Declarar limitação; sem validação externa se não houver 2ª fonte |
| **S6** | Mai/2027 | Consolidação e limitações; reader study **só condicionado** | Resultados/figuras; seção de limitações; revisão de claims | Revisão interna claim vs evidência | Reader study vira "trabalho futuro" |
| **S7** | Jun/2027 | Redação do relatório PIBIC e resumo/artigo conforme acordado | Relatório + rascunho/resumo | Checagem de consistência | Reduzir formato ao mínimo acordado |
| **S8** | Jul/2027 | Finalização, reprodutibilidade, apresentação; encerramento provisório 31/07/2027 | Relatório final, código/doc, apresentação | Encerrar com claim alinhado à evidência | Encerrar com limitações explícitas |

---

## 6. Sprints detalhadas

### Sprint S0 — Primeiras duas semanas (05–18/12/2026)

**Objetivo:** iniciar a Fase 0 com escopo **realista** para **4–6 h/semana** (total **8–12 h**): preparar e realizar a primeira reunião conforme disponibilidade do orientador, registrar respostas e bloqueadoras, montar a matriz inicial de fontes e deixar claim/pergunta/critérios GO-NO-GO **provisórios** e o plano da semana seguinte. **Não** prometer dataset auditado, baseline nem modelo neste ciclo.

**Referências:** ROADMAP §5 (linha Dez/2026), §6 (bloqueadoras), §10 (ações das próximas 2 semanas), §3 (pergunta/hipóteses), §4 (fontes).

**Prioridade e tarefas:**

- **Must (cabe em ~8–12 h):**
  1. **Agendar/preparar a 1ª reunião** com o orientador, conforme disponibilidade dele; montar pauta a partir da **§6** (bloqueadoras + decisões) e levar o ROADMAP.
  2. **Realizar a reunião** (se possível) e **registrar em ata**: perguntas feitas, respostas obtidas, itens em aberto, responsáveis e próximos passos.
  3. **Matriz inicial de fontes** (fonte / tipo de rótulo / acesso / limitações), marcando explicitamente **verificado vs pendente**, com base na tabela da §4 — **sem** declarar acesso confirmado.
  4. **Nota provisória de claim/pergunta** (DA precoce vs DA prevalente vs MCI/fenótipos vasculares) e **rascunho dos critérios GO-NO-GO** (o que conta como "dado com rótulo confiável"), derivados da §3/§5/§11.
  5. **Plano da próxima semana** (o que fazer até 31/12) escrito em poucas linhas.
- **Should:**
  - Registrar, na matriz, **requisitos de acesso e pareamento por paciente** das coortes candidatas (sem presumir que tenham o pareamento — §4).
  - Listar **fontes de verificação** futuras (edital completo/termo de concessão, dicionários de variáveis).
- **Stretch (condicional):**
  - **Ler/inspecionar** documentação de DRIVE/STARE/CHASE_DB1 e, **somente após** confirmar que são públicos e com licença adequada e que há ambiente mínimo, **executar** um baseline de segmentação/extrair métricas (H1). **Não** é entregável deste ciclo.

**Entregáveis:**
- Ata da 1ª reunião (ou registro de tentativa, ver abaixo).
- `matriz_de_fontes` inicial (verificado vs pendente).
- Nota provisória de claim/pergunta + critérios GO-NO-GO em rascunho.
- Plano da semana seguinte.

**Aceite verificável:**
- Existe um documento de ata com **data, participantes, itens da §6 abordados e status de cada um** (respondido / pendente / responsável).
- A matriz de fontes distingue claramente **verificado** de **a verificar**, sem afirmações de acesso confirmado.
- Os critérios GO-NO-GO estão escritos de forma objetiva o suficiente para serem aplicados no fim de janeiro.
- Nenhuma promessa de dataset auditado, baseline ou modelo foi assumida como entregue.

**Dependências:** disponibilidade do orientador; acesso ao edital completo/termo de concessão (se já disponível).

**Riscos / gate:**
- **Gate S0:** reunião realizada **ou** tentativa documentada. Nada é tratado como aprovado sem registro (§6).
- Risco: orientador indisponível → **não** inventar respostas; registrar pendências.

**Se a reunião não ocorrer (alternativa NO-GO de agenda):**
- Documentar **a tentativa** (datas propostas, canal, resposta recebida).
- Listar **decisões pendentes**, **responsáveis** (orientador/coordenação) e **data de follow-up**.
- Prosseguir apenas com o que não depende de decisão (matriz de fontes, rascunho de claim/critérios), mantendo tudo como **provisório**.
- **Não** iniciar treino nem assumir acesso a dados.

**Critérios de parada/retorno ao orientador:** qualquer bloqueadora da §6 que impeça avançar (datas, escopo, acesso legal, CEP) **para** a execução e exige decisão dele; retornar antes de qualquer passo irreversível.

---

### Sprint S1 — Restante de Dez/2026 (~19–31/12/2026)

**Objetivo:** consolidar a documentação da Fase 0 e chegar a janeiro com insumos para a **decisão de dados** e o **gate antecipado**.

**Referências:** ROADMAP §5 (Dez/2026), §6, §10, §11.

**Prioridade e tarefas:**

- **Must:**
  1. **Consolidar a matriz de fontes** (incluir coortes candidatas e datasets de retina geral), com status verificado/pendente e requisitos de acesso.
  2. **Fechar a nota de escopo/claim** em versão revisável (sem decidir sozinho o rename; propor e levar ao orientador).
  3. **Detalhar os critérios GO-NO-GO** objetivos (o que é "rótulo confiável", o que é "pareamento válido", o que autoriza pivot).
  4. **Atualizar o plano** com as pendências da reunião e datas de follow-up.
- **Should:**
  - Buscar e **documentar** (com fonte) se existe ou não dataset público de DA + fundoscopia — **sem presumir** (§10, item 4).
  - Rascunhar o **protocolo de dados/validação** (rótulo, covariáveis, split por pessoa, métricas) para amadurecer em janeiro (§8).
- **Stretch:**
  - Preparar **ambiente** (checar GPU/armazenamento/licenças) apenas como levantamento, sem executar treino.

**Entregáveis:** matriz de fontes consolidada; nota de escopo/claim revisável; critérios GO-NO-GO detalhados; protocolo de dados em rascunho.

**Aceite verificável:** documentos existem e estão versionados; cada item da matriz tem status explícito; critérios GO-NO-GO são aplicáveis por terceiro.

**Dependências:** respostas da reunião (ou pendências registradas da S0).

**Riscos / gate:** risco de "resolver por suposição" — proibido (§6). Gate: bloqueadoras endereçadas **ou** explicitamente registradas como abertas.

**Alternativa NO-GO / ausência de dados:** manter tudo como "a verificar"; **não** preencher lacunas com estimativas. Se não houver edital/termo, registrar como bloqueadora e seguir só com o que é independente de vigência.

**Critérios de parada/retorno:** falta de clareza sobre escopo/claim ou acesso legal → levar ao orientador antes de planejar janeiro.

---

### Sprint S2 — Janeiro/2027 (decisão de dados + baseline + GO/NO-GO antecipado)

**Objetivo:** fechar a **decisão de dados**; montar baseline de segmentação e métricas vasculares (DRIVE/STARE/CHASE_DB1) **se apropriado**; escrever o **protocolo de validação**; e realizar o **GO/NO-GO antecipado no fim do mês**. Se já houver pareamento imagem+rótulo, **preparar** (não iniciar às cegas) o treino supervisionado.

**Referências:** ROADMAP §5 (Jan/2027), §3 (H1), §4 (fontes/estratégias), §8 (protocolo), §9, §11.

**Prioridade e tarefas:**

- **Must:**
  1. **Decisão de dados documentada e justificada**: existe ou não coorte com rótulo confiável e acesso legal? Registrar a evidência.
  2. **Protocolo de dados/validação** concluído (rótulo, covariáveis, split **por pessoa**, métricas, critérios de qualidade) (§8).
  3. **Aplicar os critérios GO-NO-GO** e registrar formalmente a decisão no fim de janeiro.
  4. **Contrato de dados** (o que é rótulo, o que é covariável, o que é proibido como feature) acordado com o orientador **antes** de qualquer treino (§7).
- **Should (se ambiente/licença/escopo confirmados):**
  - Pipeline de **segmentação vascular** + extração de métricas (CRAE/CRVE/AVR/fractal/tortuosidade) nos datasets de retina geral, com controle de qualidade (H1).
  - Documentar licenças e condições de uso de datasets/pesos.
- **Stretch (condicional):**
  - Preparação (não início) do treino supervisionado **apenas** se já houver pareamento válido + autorização.

**Entregáveis:** decisão de dados registrada; protocolo de dados/validação; pipeline de segmentação + métricas **se apropriado**; decisão GO/NO-GO antecipada.

**Aceite verificável:**
- A decisão de dados cita a evidência (fonte/acesso) e não presume disponibilidade.
- O protocolo define split por indivíduo e métricas da §8.
- A decisão GO/NO-GO está registrada com data e justificativa.
- Métricas H1, se produzidas, são **reprodutíveis** com controle de qualidade documentado.

**Dependências:** respostas do orientador; confirmação de licença/ambiente; acesso a datasets de retina geral.

**Riscos / gate:**
- **Gate GO/NO-GO (fim de janeiro):** **sem dado com rótulo confiável ⇒ NO-GO**, pivotando formalmente para estudo metodológico/segmentação ou desfecho cognitivo bem delimitado. **Não** anunciar DA precoce (§5).
- Risco: baseline "sem ganho" → registrar, não esconder (§8).

**Alternativa NO-GO / ausência de dados:**
- Pivotar para **estudo metodológico de segmentação/fenótipos vasculares** ou **desfecho cognitivo delimitado**, desde que **autorizado** (§6, §9).
- Manter H1 (segmentação reprodutível) como contribuição principal.
- Registrar dados não obtidos como **justificativa de pivot**, não como fracasso.

**Critérios de parada/retorno:** decisão de dados ambígua, acesso ilegal/incerto ou ausência de CEP quando necessário → **parar** e levar ao orientador; **não** iniciar treino.

---

### Sprint S3 — Fevereiro/2027 (formalização / pivot ou preparação de treino)

**Objetivo:** formalizar por escrito a decisão do gate; se **GO**, preparar treino supervisionado **somente** com pareamento imagem+rótulo válido; se **NO-GO**, executar o plano alternativo autorizado. Definir o **desfecho primário**.

**Referências:** ROADMAP §5 (Fev/2027), §6 (plano alternativo/desfecho), §7 (contrato de dados), §8.

**Prioridade e tarefas:**

- **Must:**
  1. **Decisão registrada por escrito** + **plano revisado** coerente com o gate.
  2. **Desfecho primário definido** (DA prevalente, MCI bem definido ou fenótipo vascular), com claim aceitável no prazo (§6).
  3. **Escopo travado com o orientador** antes de avançar.
- **Should (se GO):**
  - Primeiros **baselines** e **preparação de ablation** (cru vs máscara vs métricas vs auxiliar) — sem prometer resultados.
- **Should (se NO-GO):**
  - Iniciar o **plano alternativo** (ex.: robustez/segmentação/fenótipos), com entregável metodológico claro.
- **Stretch:** explicabilidade inicial **somente** se houver dado que sustente o desfecho.

**Entregáveis:** decisão formal; plano revisado; desfecho primário; preparação de baselines/ablation ou plano alternativo em execução.

**Aceite verificável:** documento de decisão assinado/registrado; desfecho primário escrito; plano revisado referencia o gate e o ROADMAP.

**Dependências:** resultado do GO/NO-GO da S2.

**Riscos / gate:** viés de caso-controle e overclaim — registrar limitações de desenho desde já (§8). Gate: escopo travado por escrito.

**Alternativa NO-GO / ausência de dados:** executar o **plano alternativo autorizado**; se nem o alternativo estiver autorizado, **parar** e aguardar decisão do orientador.

**Critérios de parada/retorno:** ausência de autorização para o pivot; desfecho primário indefinido; conflito entre claim e dados.

---

### Sprint S4 — Março/2027 (ablation / baselines / explicabilidade, quando o dado permitir)

**Objetivo:** comparar modelos (imagem crua vs máscara vs métricas vs canal auxiliar), baselines clínicos e explicabilidade inicial — **apenas** quando houver dado que sustente o desfecho.

**Referências:** ROADMAP §3 (H2–H5), §5 (Mar/2027), §8 (métricas/explicabilidade), §9.

**Prioridade e tarefas:**

- **Must:**
  1. **Confirmar ou registrar resultado nulo** sobre valor incremental (ΔAUC/ΔAP com IC) — mesmo que o resultado seja "não executável por falta de dado".
  2. Documentar **por que** cada comparação foi ou não executada.
- **Should:**
  - Tabela de **ablation** com IC; baselines clínicos; primeiros **mapas de explicabilidade** (coerência/estabilidade, não causalidade).
- **Stretch:** análise de subgrupos preliminar.

**Entregáveis:** tabela de ablation (ou justificativa de não execução); primeiros mapas de explicabilidade quando aplicável.

**Aceite verificável:** resultados com IC; nulo reportado honestamente; explicabilidade rotulada como **não** prova causal nem diagnóstico.

**Dependências:** S3 (GO + desfecho primário) ou plano alternativo.

**Riscos / gate:** leakage/viés → split por pessoa e validação registrada (§8). Gate: confirmar/registrar nulo.

**Alternativa NO-GO / ausência de dados:** se não houver pareamento, **não** fabricar ablation de DA; executar ablation **metodológica** (segmentação/métricas) dentro do plano alternativo e registrar a limitação.

**Critérios de parada/retorno:** sinais de leakage; impossibilidade de validação mínima; claim ameaçado pelos resultados.

---

### Sprint S5 — Abril/2027 (validação / calibração / confundidores)

**Objetivo:** validação proporcional ao dado disponível: transferência de domínio/validação externa **se possível**, calibração, subgrupos e confundidores.

**Referências:** ROADMAP §5 (Abr/2027), §8 (calibração/fairness/confundidores), §9, §11.

**Prioridade e tarefas:**

- **Must:**
  1. **Relatório de validação** (leakage, calibração, subgrupos) proporcional ao dado.
  2. **Análise de confundidores** (idade, sexo, AMD/drusas, DR, hipertensão, qualidade).
  3. **Ajustar o claim** ao que foi efetivamente provado.
- **Should:** calibração (Brier, reliability) e sensibilidade/especificidade em limiares pré-definidos.
- **Stretch:** validação externa **se** houver mais de uma fonte compatível.

**Entregáveis:** relatório de validação/calibração/subgrupos/confundidores.

**Aceite verificável:** limitações declaradas; se não houver 2ª fonte, **declarar** ausência de validação externa; AUC incremental pequena/nula tratada como **resultado útil**.

**Dependências:** S4.

**Riscos / gate:** confundidores não controlados (médio-alto, §9) → ajuste e análise de sensibilidade. Gate: claim ajustado ao resultado.

**Alternativa NO-GO / ausência de dados:** sem validação externa possível, entregar validação **interna** documentada e declarar a limitação; **não** alegar generalização.

**Critérios de parada/retorno:** resultados que contradigam o claim → revisar com orientador **antes** da redação.

---

### Sprint S6 — Maio/2027 (consolidação / limitações; reader study só condicionado)

**Objetivo:** consolidar resultados e análise crítica de limitações; **reader study apenas se condicionado** (protocolo, ética, especialista e agenda — §8).

**Referências:** ROADMAP §5 (Mai/2027), §8 (reader study), §6 (especialista/reader study), §11.

**Prioridade e tarefas:**

- **Must:**
  1. **Conjunto de resultados e figuras** consolidado.
  2. **Seção de limitações** (desenho, dados, confundidores, ausência de validação externa, etc.).
  3. **Revisão interna de claims vs evidência**.
- **Should:** preparar material para revisão com o orientador.
- **Stretch (fortemente condicionado):** reader study **somente** com protocolo, aprovação ética e agenda de especialista; avaliar **morfologia/confiança/encaminhamento**, **não** diagnóstico de DA por foto.

**Entregáveis:** resultados/figuras; seção de limitações; (se condicionado) protocolo de reader study.

**Aceite verificável:** claims conferem com a evidência; reader study, se não executado, registrado como **trabalho futuro** com motivo.

**Dependências:** S5.

**Riscos / gate:** reader study sem ética/agenda → **cancelar** e registrar (§9). Gate: revisão interna de claims.

**Alternativa NO-GO / ausência de dados:** reader study vira trabalho futuro; consolidar o que existe sem inflar conclusões.

**Critérios de parada/retorno:** impossibilidade de sustentar claim; pressão para overclaim → levar ao orientador.

---

### Sprint S7 — Junho/2027 (redação)

**Objetivo:** redigir o **relatório PIBIC** e resumo/rascunho de artigo **conforme entregáveis acordados** (confirmar formatos/prazos na §6).

**Referências:** ROADMAP §5 (Jun/2027), §6 (entregáveis), §11, §12 (referências a verificar).

**Prioridade e tarefas:**

- **Must:**
  1. **Relatório PIBIC** compatível com a evidência e as limitações.
  2. **Resumo/rascunho** conforme acordado.
- **Should:** checagem de consistência com escopo, fontes e versão do ROADMAP.
- **Stretch:** esboço de artigo completo, se o formato acordado permitir.

**Entregáveis:** relatório + rascunho/resumo.

**Aceite verificável:** relatório cita limitações; referências conferidas (metadados/autoria — §12); claims alinhados ao que foi provado.

**Dependências:** S6; definição de entregáveis/formato (§6).

**Riscos / gate:** inconsistência claim/evidência → checagem antes de finalizar.

**Alternativa NO-GO / ausência de dados:** relatório foca no **resultado metodológico/nulo** e nas limitações; entregar o mínimo acordado.

**Critérios de parada/retorno:** formato/prazo indefinido → confirmar com orientador antes de investir esforço.

---

### Sprint S8 — Julho/2027 (finalização / reprodutibilidade / apresentação)

**Objetivo:** finalizar, documentar reprodutibilidade, preparar apresentação e **encerrar provisoriamente em 31/07/2027** com claim alinhado ao que foi provado.

**Referências:** ROADMAP §5 (Jul/2027), §11 (critérios finais), §12.

**Prioridade e tarefas:**

- **Must:**
  1. **Relatório final**.
  2. **Código/documentação de reprodutibilidade** (ambiente, versões, instruções).
  3. **Material de apresentação**.
  4. **Encerramento com claim alinhado à evidência**.
- **Should:** instruções de reprodução dos experimentos efetivamente executados.
- **Stretch:** empacotamento/arquivamento (ex.: release/zenodo) se acordado.

**Entregáveis:** relatório final; código/doc; apresentação.

**Aceite verificável:** reprodutibilidade documentada; limitações explícitas; nenhum claim de detecção precoce sem suporte.

**Dependências:** S7; confirmação de datas/prazos de vigência (§6).

**Riscos / gate:** datas oficiais ainda não confirmadas → registrar como provisório até confirmação. Gate: encerramento com claim alinhado.

**Alternativa NO-GO / ausência de dados:** encerrar com **resultado metodológico/nulo** e limitações explícitas; reader study/validação clínica como trabalho futuro.

**Critérios de parada/retorno:** divergência entre datas provisórias e oficiais → ajustar cronograma com orientador/coordenação.

---

## 7. Capacidade e renegociação de estimativas

- O ritmo de **4–6 h/semana** vale **apenas** para as duas primeiras semanas (S0) e é **provisório**.
- **Não** se presume que esse ritmo continue depois. As estimativas de S1–S8 são **ordens de grandeza**, não compromissos, e **devem ser renegociadas com o orientador** após a primeira reunião e a cada checkpoint.
- Sob restrição de tempo/compute, cortar nesta ordem: **Stretch → Should**, preservando os **Must** e os **gates**.
- Datas de todos os ciclos são **provisórias** até confirmação da vigência no edital/termo (§6).

## 8. Decisões para a reunião (derivadas da §6 do ROADMAP)

Estas questões **não** são respondidas aqui; são **pauta** para decisão e registro em ata. Cada item deve sair da reunião como **respondido** (com responsável/data) ou **pendente** (com responsável/data de follow-up).

**Bloqueadoras antes de qualquer treino supervisionado:**
1. Datas oficiais e vigência (início, encerramento, prazos, entregas) — confirmar no edital completo/termo, **não** no PDF da proposta.
2. Mudança de título/objetivo/escopo: precisa de autorização? Trâmite, prazo, quem aprova?
3. Pergunta prioritária e desfecho primário: (a) DA precoce/incidente, (b) DA prevalente ou (c) MCI/fenótipos vasculares? Qual claim é aceitável no prazo?
4. Parceiro/coorte e acesso legal: existe pareamento imagem+rótulo? Tamanho, split por paciente, dicionário de variáveis?
5. Plano alternativo autorizado em caso de NO-GO: estudo metodológico/segmentação ou desfecho cognitivo delimitado? Precisa de aprovação formal?
6. CEP/consentimento/LGPD: exige aprovação ética? Quem responde? Dados públicos/pesos dispensam? Como tratar cognição (sensível)?
7. Infraestrutura, compute e licenças: onde executar (GPU/armazenamento), quem custeia, licenças a verificar.
8. Bibliografia: revisão narrativa/exploratória documentada ou sistemática formal? Prazo/formato?

**Decisões durante o trabalho:**
9. Especialista/parceiro e reader study: há especialista/agenda? É esperado ou opcional? Sob quais condições éticas/escopo (morfologia/confiança/encaminhamento — **não** diagnosticar DA por foto)?
10. Entregáveis: código, relatório, resumo, artigo, apresentação — quais são obrigatórios, formato e prazo?
11. Reuniões/checkpoints: frequência (semanal/quinzenal)? Checkpoints formais e onde as decisões ficam registradas?
12. Uso de dados públicos e pesos pré-treinados: restrições de uso/citação/redistribuição.

> **Regra:** nada é registrado como aprovado sem acordo explícito. A ausência de resposta mantém o item como **bloqueadora aberta**.

## 9. O que NÃO é compromisso padrão

Para evitar overclaim de escopo, fica explícito que **não** são compromissos padrão deste plano:

- **Reader study** — só se condicionado a protocolo, aprovação ética, especialista e agenda (§8).
- **Validação clínica** — não é critério de sucesso neste prazo (§11).
- **Aquisição de dados sensíveis** (cognição/diagnóstico) — depende de acesso legal, CEP/consentimento/LGPD e parceria formal (§4, §6).
- **Treinamento supervisionado para DA** — condicionado a pareamento imagem+rótulo válido + autorização + contrato de dados (§4, §6, §7).
- **Dataset auditado, baseline ou modelo** nas duas primeiras semanas — **não** prometidos; baseline é Stretch/condicional na S0.

## 10. Critérios transversais de parada/retorno ao orientador

Interromper a frente e retornar ao orientador **antes** de prosseguir quando ocorrer:

- dúvida sobre **vigência/datas/entregáveis** que afete o cronograma;
- **ausência ou ambiguidade** de acesso legal a dados, CEP/consentimento/LGPD;
- **desfecho primário/claim** indefinido ou em conflito com os dados;
- sinais de **leakage** ou de viés de caso-controle que comprometam a validade;
- tentativa de **overclaim** de detecção precoce;
- **reader study** sem ética/agenda;
- qualquer decisão de **rename/pivot** que exija autorização.

Em todos os casos: **registrar** a parada, o motivo, as pendências, os responsáveis e a data de follow-up.
