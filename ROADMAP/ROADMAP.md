# Roadmap — Detecção Precoce da Doença de Alzheimer com Imagens de Fundoscopia e Redes Neurais

**Versão:** 0.2 (rascunho de trabalho, adaptado a **1 bolsista**)
**Base:** proposta PIBIC 2026–2027 (`Edital Projeto.pdf`) — documento de proposta, **não** o edital integral nem o termo de concessão.
**Escopo do documento:** plano de execução para **1 bolsista**, de **05/12/2026** (data de hoje) até **31/07/2027** (encerramento **provisório**). Sem financiamento presumido. Não é diagnóstico médico nem promessa de produto clínico.

> **Vigência provisória — confirmar:** assumimos provisoriamente encerramento em **31/07/2027**. Ano/dia exatos, início da vigência, prazos de entrega e regras da bolsa **não estão confirmados** e devem ser verificados com orientador/coordenação e no **edital completo/termo de concessão**. A proposta em PDF (`Edital Projeto.pdf`) **não** é fonte do calendário de vigência.

> **Aviso de escopo:** o título atual ("detecção precoce") usa uma linguagem que os dados disponíveis podem não sustentar. Conforme a Fase 0 avance, o projeto pode precisar ser renomeado para **"associação/predição de declínio cognitivo"** (ou "fenótipos vasculares de retina e cognição"). Renomear não é fracasso: é alinhar o claim ao que a evidência permite.

---

## 1. Resumo da ideia e do problema

O projeto investiga se características da retina — sobretudo a vasculatura visível em fundoscopia colorida — carregam informação associada a declínio cognitivo e à doença de Alzheimer (DA). A proposta original combina segmentação vascular, comparação de modelos de aprendizado profundo, explicabilidade e interação com especialistas, com previsão de bases públicas e produção de relatório/artigo.

A proposta foi escrita com ambição maior do que o prazo curto e a força de trabalho de **um bolsista** permitem entregar com segurança. Este roadmap **não remove** o cuidado científico; ele reduz o compromisso a um núcleo verificável: confirmar dados e escopo, documentar a evidência, construir um baseline de segmentação/métricas vasculares e, **somente se houver pareamento imagem + rótulo válido**, treinar um modelo supervisionado para Alzheimer. Reader study e validação clínica deixam de ser compromisso padrão e passam a ser possibilidade condicionada.

O problema central é de **claim**, não só de modelagem. A literatura sugere associação plausível entre vasos retinianos e cognição, mas essa associação é **modesta**, e a evidência de que fundoscopia colorida detecte DA **pré-clínica/incidente** de forma clinicamente validada é **fraca**. Portanto, o projeto precisa separar com rigor:

- **DA prevalente / sintomática** (rótulo diagnóstico existente no momento da imagem), versus
- **predição precoce / incidente** (exige coorte longitudinal com seguimento e rótulo adjudicado).

Os dois cenários exigem dados diferentes e sustentam conclusões diferentes. Confundir um com o outro é o principal risco científico do projeto.

---

## 2. O que sabemos e o que não sabemos

### Sabemos (pesquisa exploratória, não revisão sistemática)
- Há plausibilidade biológica e associação estatística entre parâmetros vasculares retinianos e declínio cognitivo, porém de **efeito modesto**.
- Existem estudos de aprendizado profundo (DL) em fundoscopia para DA **prevalente** (ex.: Tian 2021; Dumitrascu 2024), estudos longitudinais de associação vascular (ex.: Cheung et al., *Brain Communications* 2022) e estudos transversais sobre métricas vasculares e comprometimento cognitivo (ex.: Li et al., *BMC Geriatrics* 2024).
- Segmentar vasos como **imagem de entrada** não provou, por si, ganho de desempenho. Hipótese mais defensável: usar segmentação como **módulo de medição** (CRAE/CRVE, AVR, dimensão fractal, tortuosidade/densidade) e testar **valor incremental** sobre imagem crua e sobre fatores clínicos.
- AUCs altos em desenhos **caso-controle** não demonstram capacidade de triagem precoce (viés de espectro, seleção e prevalência artificial).
- Datasets de retina geral (DRIVE, STARE, CHASE_DB1) servem para **segmentação/validação de vasos**, não como rótulo de DA.

### Não sabemos (a verificar — questões explícitas da Fase 0 e da seção 6)
- **Não está confirmada a inexistência** de um dataset público com fundoscopia + rótulo de DA. A revisão exploratória **não confirmou** isso.
- **A originalidade do projeto não está confirmada.**
- Disponibilidade, condições de acesso e qualidade de rótulos de coortes longitudinais com fundus + cognição/diagnóstico adjudicado.
- Se há ganho incremental real das métricas vasculares sobre modelos de imagem crua e sobre covariáveis clínicas.
- Qual o papel de confundidores (idade, sexo, AMD/drusas, retinopatia diabética, hipertensão, qualidade da imagem).

> Regra: nada nesta seção pode virar afirmação de disponibilidade de dado ou de resultado antes de verificação documentada (Fase 0). Marcar tudo que é incerto.

---

## 3. Pergunta e hipóteses testáveis

**Pergunta principal (ajustável após Fase 0):**
> Métricas vasculares extraídas de fundoscopia colorida acrescentam informação sobre o desfecho cognitivo definido, além de covariáveis clínicas e da imagem crua? Só chamar isso de **predição** se houver seguimento longitudinal; com dados transversais, a pergunta é de associação/discriminação.

**Hipóteses testáveis**
- **H1 (mensurável já com dados de retina):** a segmentação vascular produz métricas estáveis e reprodutíveis (CRAE, CRVE, AVR, fractal, tortuosidade) com concordância aceitável entre execuções/qualidade.
- **H2 (valor incremental):** um modelo com métricas vasculares + covariáveis supera, em validação, um modelo só com covariáveis e um modelo só com imagem crua (teste de AUC/AP incremental, com IC).
- **H3 (associação, não diagnóstico):** existe associação entre métricas vasculares e desfecho cognitivo definido (DA prevalente **ou** MCI bem definido), após ajuste de confundidores.
- **H4 (robustez):** o desempenho se mantém sob transferência de domínio/validação externa e não colapsa com variações de qualidade/aquisição.
- **H5 (explicabilidade):** mapas de atribuição são estáveis e coerentes com regiões vasculares, sem servir como prova causal.

**Hipótese explicitamente NÃO assumida:** "o sistema detecta DA pré-clínica em população geral". Só pode ser afirmada com coorte longitudinal adequada — improvável no escopo atual.

---

## 4. Plano de dados

### Tabela de fontes

| Fonte | Tipo de rótulo | Uso no projeto | Limitações |
|---|---|---|---|
| Coortes longitudinais com fundus + cognição/diagnóstico adjudicado (a identificar; auditar candidatas como UK Biobank, AlzEye, AREDS2, MESA e ARIC sem presumir que tenham o pareamento necessário) | Diagnóstico/seguimento cognitivo | Núcleo para H2/H3/H4, se acesso confirmado | Acesso, pareamento de imagens e rótulos incertos; verificar cada coorte e documentar |
| Datasets de retina geral: DRIVE, STARE, CHASE_DB1 | Sem rótulo de DA (máscaras de vasos) | Segmentação e validação de vasos (H1) | Não servem para treinar/rótulo DA |
| Pesos pré-treinados (ex.: RETFound) / SSL em imagens retinianas | Sem rótulo de DA | Inicialização, eficiência de rótulo, transferência | Não substitui validação clínica; checar licença |
| Dados de MCI/declínio cognitivo (a verificar) | Outcome alternativo bem definido | H3 com desfecho MCI explicitamente definido | Definição de MCI varia; não é DA incidente |
| Sintéticos/augmentations | Nenhum (artificiais) | Apenas robustez e equilíbrio de classes | Nunca como substituto de validação clínica |

### Estratégias quando não há dataset específico de DA
1. **Buscar coortes longitudinais** com fundus + cognição/diagnóstico adjudicado; verificar acesso, dicionário de variáveis e rótulos antes de qualquer modelagem.
2. **Usar retina geral (DRIVE/STARE/CHASE_DB1)** para segmentação e validação de vasos — não para rótulo de DA.
3. **Aproveitar pesos pré-treinados / SSL** e estudar eficiência de rótulo (label efficiency).
4. **Adotar MCI/desfecho cognitivo bem definido** como outcome alternativo, claramente rotulado como tal.
5. **Sintéticos/augmentations** apenas para robustez.
6. **Transferência de domínio e validação externa** como requisito, não opcional.

> **Sem pareamento pessoa/imagem + rótulo confiável, não há como alegar treinamento supervisionado para DA.** Imagens genéricas de retina **não substituem** rótulos de DA. Não construir dataset clínico sem aprovações, consentimento e parceria formal.

### Anti-padrões (não fazer)
- Anunciar "detecção precoce de Alzheimer" com base em caso-controle ou AUC alto.
- Usar imagem sintética como evidência clínica.
- Treinar "DA" com rótulos fracos/indiretos sem declarar a limitação.
- Convidar especialistas a "diagnosticar DA olhando foto".
- Ignorar confundidores (idade, sexo, AMD/drusas, DR, hipertensão, qualidade).
- Otimizar só AUC sem calibração, leakage e análise de subgrupos.

---

## 5. Cronograma realista — dez/2026 a jul/2027 (1 bolsista)

Prazo curto: são **cerca de 8 meses**, com **um bolsista**. As fases se sobrepõem e o cronograma abaixo é de prioridades, não de entregas garantidas. O **go/no-go antecipado** existe justamente para impedir que o projeto chegue a julho sem uma pergunta respondível.

| Período | Objetivo | Entregável | Decisão / gate |
|---|---|---|---|
| **Dez/2026 (restante, ~4 semanas)** | Fase 0: confirmar escopo/pergunta prioritária e acesso a dados com orientador; matriz de fontes; revisão/documentação exploratória; critérios objetivos do go/no-go | Matriz de fontes (fonte/rótulo/acesso/limitações); nota de escopo/claim; ata da primeira reunião com decisões e bloqueadoras | Bloqueadoras da seção 6 identificadas e endereçadas; nada tratado como aprovado sem registro |
| **Jan/2027** | Fechar decisão de dados; baseline de segmentação e métricas vasculares (DRIVE/STARE/CHASE_DB1) se apropriado; protocolo de validação; se já houver pareamento imagem+rótulo, preparar (não iniciar às cegas) o treino supervisionado | Pipeline de segmentação + métricas (CRAE/CRVE/AVR/fractal/tortuosidade); protocolo de dados/validação | **GO / NO-GO antecipado (fim de janeiro):** sem dado com rótulo confiável ⇒ pivotar formalmente para estudo metodológico/segmentação ou declínio cognitivo bem delimitado. **Não** anunciar DA precoce |
| **Fev/2027** | Formalizar a decisão do gate; iniciar (se GO) treino supervisionado para Alzheimer **somente** com pareamento imagem+rótulo válido; caso NO-GO, executar o plano alternativo autorizado | Decisão registrada + plano revisado; primeiros baselines e preparação de ablation | Escopo travado por escrito com o orientador; desfecho primário definido |
| **Mar/2027** | Comparação de modelos: imagem crua vs máscara vs métricas vs canal auxiliar; baselines clínicos; explicabilidade inicial | Tabela de ablation com IC; primeiros mapas de explicabilidade | Confirmar ou registrar resultado nulo sobre valor incremental |
| **Abr/2027** | Validação proporcional ao dado disponível: transferência de domínio/validação externa se possível; calibração; subgrupos/confundidores | Relatório de validação (leakage, calibração, subgrupos); análise de confundidores | Se AUC incremental pequena/nula ⇒ **isso é resultado útil**; ajustar claim |
| **Mai/2027** | Consolidação de resultados e análise crítica de limitações; reader study **apenas** se condicionado (ver seção 8) | Conjunto de resultados e figuras; seção de limitações | Revisão interna de claims vs evidência |
| **Jun/2027** | Redação do relatório PIBIC e de resumo/rascunho de artigo conforme entregáveis acordados | Relatório + rascunho/resumo | Checagem de consistência com escopo e fontes |
| **Jul/2027** | Finalização, submissão/apresentação e documentação de reprodutibilidade; encerramento provisório em **31/07/2027** | Relatório final, código/documentação, material de apresentação | Encerramento com claim alinhado ao que foi provado |

> O cronograma preserva a lógica da proposta (bases públicas → segmentação → comparação → explicabilidade → especialistas → relatório/artigo), mas **comprime** o que não cabe em um bolsista e cria um **gate antecipado**. Reader study e validação clínica **não** são compromissos padrão neste prazo; aparecem apenas como possibilidade condicionada a orientador, parceiros, aprovação ética e agenda.

---

## 6. Dúvidas para confirmar com o orientador

> **Seção destacada.** Nenhum item abaixo deve ser respondido por suposição. Levar esta lista para a primeira reunião, registrar as respostas em ata e atualizar o roadmap. A proposta em PDF **não** responde a estas questões; o **edital completo/termo de concessão** precisa ser consultado para as regras da bolsa (vigência, entregas obrigatórias, eventuais restrições).

### Bloqueadoras antes de qualquer treino supervisionado

- [ ] **Datas oficiais e vigência:** data de início, data de encerramento da bolsa, prazos e entregas obrigatórias. Confirmar no edital completo/termo de concessão (não no PDF da proposta). A data de 31/07/2027 é apenas provisória.
- [ ] **Mudança de título/objetivo/escopo:** alterar o título ou reduzir o objetivo exige autorização? Qual o trâmite e o prazo? Quem aprova?
- [ ] **Pergunta prioritária:** o foco é (a) DA precoce/incidente, (b) DA prevalente ou (c) MCI/fenótipos vasculares? Qual desfecho primário e qual claim são aceitáveis no prazo?
- [ ] **Parceiro/coorte e acesso legal:** existe parceiro/coorte com imagens vinculadas a rótulos clínicos/cognitivos? Há acesso legal documentado? Qual o tamanho aproximado da amostra, como é a divisão por paciente e onde está o dicionário de variáveis?
- [ ] **Plano alternativo autorizado:** se esse dado não existir ou não for acessível, qual alternativa está autorizada — estudo metodológico de segmentação/fenótipos vasculares ou desfecho de declínio cognitivo bem delimitado? Isso também precisa de aprovação formal?
- [ ] **CEP/consentimento/LGPD:** o trabalho exige aprovação ética? Quem responde pelo protocolo? Dados públicos e pesos pré-treinados dispensam CEP? Como tratar dados sensíveis de cognição?
- [ ] **Infraestrutura, compute e licenças:** onde o trabalho será executado (GPU, armazenamento), quem custeia e quais licenças de datasets/pesos precisam ser verificadas?
- [ ] **Bibliografia/revisão:** qual profundidade é esperada — revisão narrativa/exploratória documentada ou revisão sistemática formal? Há prazo e formato definidos?

### Decisões durante o trabalho

- [ ] **Especialista/parceiro e reader study:** há especialista disponível e agenda realista? Reader study é esperado ou opcional? Se sim, sob quais condições éticas e de escopo (avaliar morfologia/confiança/encaminhamento — **não** diagnosticar DA por foto)?
- [ ] **Entregáveis esperados:** código, relatório, resumo, artigo, apresentação — quais são obrigatórios, em que formato e até quando?
- [ ] **Reuniões e checkpoints:** qual a frequência (semanal, quinzenal)? Quais são os checkpoints formais e onde as decisões ficam registradas?
- [ ] **Uso de dados públicos e pesos pré-treinados:** há restrições de uso, citação ou redistribuição a observar?

**Ação concreta para a primeira reunião com o orientador:** levar este roadmap, percorrer as bloqueadoras acima, resolver o que for possível e **registrar as decisões em ata**, atualizando a versão do documento. Não registrar como aprovado nada que não tenha sido explicitamente acordado.

---

## 7. Plano de trabalho do bolsista (1 pessoa)

Com um único bolsista, as frentes são **sequenciais e priorizadas**, não paralelas. O bolsista executa e o orientador valida nos checkpoints.

1. **Fase 0 e decisão (dez/2026–jan/2027):** conduzir a matriz de fontes, a revisão/documentação exploratória, a verificação de acesso e a nota de escopo/claim; preparar e registrar a reunião de decisão.
2. **Dados e segmentação (jan–fev/2027):** montar pipeline de segmentação vascular, extrair e controlar a qualidade das métricas (H1); documentar protocolo de dados e validação.
3. **Modelagem (fev–mar/2027):** baselines clínicos e de imagem; ablation cru vs máscara vs métricas vs auxiliar; explicabilidade inicial (H2–H5), **apenas** se houver dado que sustente o desfecho.
4. **Validação e análise (abr–mai/2027):** calibração, subgrupos, confundidores e, se possível, transferência de domínio; análise crítica de limitações.
5. **Redação e encerramento (jun–jul/2027):** relatório PIBIC, resumo/artigo conforme acordado, reprodutibilidade e apresentação.

**Pontos de controle com o orientador:**
- Contrato de dados comum (o que é rótulo, o que é covariável, o que é proibido usar como feature), acordado antes de qualquer treino.
- Revisão antes do gate de janeiro/fevereiro e antes da redação final.
- O bolsista concentra a execução; parcerias externas só entram se formalizadas (ver seção 6).

---

## 8. Protocolo de validação, métricas e integridade

- **Separação de dados:** split por **indivíduo/pessoa**, nunca por imagem, para evitar leakage. Rótulo e covariáveis definidos antes do treino.
- **Métricas:** AUC e AUPRC com intervalos de confiança; **calibração** (Brier, reliability); sensibilidade/especificidade em limiares pré-definidos; **teste de valor incremental** (ΔAUC/ΔAP com IC) entre modelos aninhados — quando o dado permitir.
- **Validação externa / transferência de domínio** como requisito quando houver mais de uma fonte; se não houver, declarar a limitação.
- **Fairness/subgrupos:** idade, sexo, qualidade de imagem, comorbidades (AMD/drusas, DR, hipertensão).
- **Confundidores:** ajuste explícito e análise de sensibilidade; drusas/AMD como hipótese exploratória.
- **Explicabilidade:** mapas de atribuição para coerência e estabilidade — **não** como prova causal nem diagnóstico.
- **Reader study (somente se condicionado):** avaliar morfologia, confiança e encaminhamento; **não** pedir diagnóstico de DA por foto; exige protocolo, aprovação ética e agenda de especialista. Sem essas condições, **não executar** e registrar como trabalho futuro.
- **Resultado nulo é resultado:** AUC incremental pequena/nula deve ser reportada como achado, não escondida.
- **Desempenho de caso-controle não comprova detecção precoce:** o desenho limita o claim, independentemente do AUC.

---

## 9. Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Não existir/obter coorte com rótulo confiável | Alto | Gate antecipado (fim de jan/fev); pivotar para estudo metodológico de fenótipos vasculares/robustez ou declínio cognitivo bem definido |
| Claim de "detecção precoce" não sustentável | Alto | Renomear tema conforme dados; separar DA prevalente de predição precoce |
| Leakage / viés de caso-controle | Alto | Split por indivíduo; validação externa quando possível; reportar limitações de desenho |
| Confundidores não controlados | Médio-Alto | Ajuste e análise de sensibilidade; subgrupos |
| Segmentação sem ganho | Médio | Testar valor incremental; reportar nulo honestamente |
| Reader study sem ética/agenda | Médio | Só executar com protocolo, aprovação e especialista; caso contrário, cancelar |
| Falta de financiamento/compute | Médio | Priorizar modelos leves, pesos pré-treinados, eficiência de rótulo |
| Originalidade não confirmada | Médio | Fase 0 verifica estado da arte; ajustar contribuição |
| Prazo curto com 1 bolsista | Alto | Priorização sequencial, gate antecipado e escopo reduzido negociado com o orientador |

---

## 10. Ações concretas para as próximas 2 semanas

1. **Agendar a primeira reunião com o orientador** e levar este roadmap; percorrer a seção 6 e registrar decisões em ata.
2. Montar **matriz de fontes** (fonte / tipo de rótulo / acesso / limitações) e registrar o que está **verificado** vs **a verificar**.
3. Buscar e documentar **coortes** com fundus + cognição/diagnóstico adjudicado; anotar requisitos de acesso e pareamento por paciente.
4. Confirmar (com fonte) se existe ou não dataset público de DA + fundoscopia — **não presumir**; registrar que imagem genérica não substitui rótulo de DA.
5. Baixar e inspecionar **DRIVE/STARE/CHASE_DB1**; rodar um baseline de segmentação e extrair métricas (H1).
6. Escrever o **protocolo de dados e validação** (rótulo, covariáveis, split por pessoa, métricas) e os critérios objetivos do **go/no-go**.
7. Redigir **nota de decisão de claim**: "detecção precoce" vs "associação/predição de declínio cognitivo", com critérios objetivos de rename.

---

## 11. Critérios de sucesso (proporcionais ao prazo e aos dados)

- **Fim de jan/fev:** decisão de dados documentada e justificada; pergunta/claim ajustados ao que os dados permitem; plano alternativo acordado se não houver rótulo válido.
- **Se houver dados de retina:** baseline de segmentação e métricas vasculares reprodutíveis (H1), com controle de qualidade documentado.
- **Se houver pareamento imagem+rótulo válido:** ablation proporcional ao prazo (cru vs máscara vs métricas vs auxiliar) com IC, calibração e análise de confundidores; resultado nulo é aceitável e deve ser reportado.
- **Ao final:** relatório compatível com a evidência, limitações explícitas e reprodutibilidade documentada; leitura crítica de que desempenho de caso-controle **não** comprova detecção precoce.
- **Sucesso científico mínimo:** resultado claro — inclusive **nulo** — sobre o valor incremental das métricas vasculares, **sem overclaim** de diagnóstico precoce. Reader study e validação clínica **não** são critérios de sucesso neste prazo.

---

## 12. Referências curtas (verificar antes de citar)

- Cheung et al. Associação longitudinal entre vasculatura retiniana e cognição. *Brain Communications*, 2022. DOI: [10.1093/braincomms/fcac212](https://doi.org/10.1093/braincomms/fcac212)
- Li et al. Vasos retinianos e declínio cognitivo. *BMC Geriatrics*, 2024. DOI: [10.1186/s12877-023-04593-8](https://doi.org/10.1186/s12877-023-04593-8)
- Tian et al. DL em fundoscopia para DA prevalente, 2021. DOI: [10.1038/s41598-020-80312-2](https://doi.org/10.1038/s41598-020-80312-2) *(confirmar metadados/autoria antes de citar)*
- Dumitrascu et al. DL em fundoscopia para DA, 2024. DOI: [10.1016/j.mcpdig.2024.08.005](https://doi.org/10.1016/j.mcpdig.2024.08.005) *(confirmar metadados/autoria antes de citar)*

> Confirme metadados e autoria antes de citar no relatório final. Nenhuma fonte aqui deve ser lida como validação clínica de triagem precoce.
