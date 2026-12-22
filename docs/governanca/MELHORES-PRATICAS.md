# Melhores Práticas — P33V3S

> Documento oficial do P33V3S. Define quais frameworks de mercado seguimos, o que
> adotamos de cada um, como eles se encaixam na nossa metodologia de 12 etapas e
> como aprendemos a aplicá-los de verdade em cada projeto.

## 1. Princípio central: não inventamos práticas

O P33V3S não cria uma "metodologia própria" do zero. Seguimos frameworks
consagrados do mercado, fiéis às suas fontes oficiais, e fazemos apenas o que
os próprios frameworks mandam fazer: **adaptar ao contexto** (*tailoring*).
COBIT, ITIL 4, Scrum e PMBOK declaram explicitamente que devem ser ajustados
ao tamanho e à realidade de cada organização. Adaptar não é inventar: é aplicar
corretamente.

Objetivo duplo:

1. **Profissionalismo:** projetos conduzidos como uma grande empresa conduziria.
2. **Aprendizado:** o criador aprende a trabalhar com essas práticas aplicando-as
   em projetos reais, com explicação didática de cada uma.

## 2. Mapa por camadas

Cada framework cobre uma camada. Nenhum substitui o outro; juntos cobrem o
ciclo inteiro, da decisão à operação.

```mermaid
flowchart TB
    G["Governança — COBIT 2019"]
    P["Gestão de projeto — Scrum + Kanban"]
    E["Engenharia — XP + DevOps/SRE"]
    O["Operação — ITIL 4"]
    A["Arquitetura — TOGAF (leve) + C4 + ADR"]
    S["Segurança — ISO 27001 + NIST CSF + OWASP"]
    Q["Qualidade — ISO 9001 + CMMI (leve)"]
    G --> P --> E --> O
    A -.-> P
    A -.-> E
    S -.-> E
    S -.-> O
    Q -.-> P
    Q -.-> E
    Q -.-> O
```

| Camada | Framework | Pergunta que responde |
|---|---|---|
| Governança | COBIT 2019 | O que importa, quem decide, quem aprova, como medir? |
| Gestão de projeto | Scrum + Kanban | O que fazer agora, em que ordem, com que ritmo? |
| Engenharia | XP + DevOps/SRE | Como construir com qualidade e entregar com segurança? |
| Operação | ITIL 4 | Como manter funcionando, mudar sem quebrar e melhorar? |
| Arquitetura | TOGAF leve + C4 + ADR | Como o sistema se organiza e por que decidimos assim? |
| Segurança | ISO 27001 + NIST CSF + OWASP | Como proteger dados, código e usuários? |
| Qualidade | ISO 9001 + CMMI leve | Como melhorar o processo continuamente? |
| Referência clássica | PMBOK / PRINCE2 | Escopo, risco, stakeholders, lições aprendidas |

## 3. Governança — COBIT 2019

Fonte: ISACA. O COBIT separa **governança** (avaliar, dirigir, monitorar) de
**gestão** (planejar, construir, executar, monitorar). No P33V3S:

- **O criador governa:** define objetivo, prioridade e aprova ou não cada passo.
  É a regra "diga o que vai fazer e espere o pode", formalizada como processo.
- **O agente gere e executa:** propõe, executa o aprovado, verifica e reporta
  com evidência.
- **Risco sempre explícito:** toda proposta relevante declara risco, impacto e
  alternativa antes da decisão.
- **Medição:** cada projeto define métricas simples de sucesso (ver seção 10).
- **Auditoria:** tudo fica registrado — commits, decisões, changelog — de forma
  que qualquer pessoa consiga reconstruir o que foi feito e por quê.

Práticas COBIT que aplicamos de forma enxuta: alinhamento estratégico (APO),
gestão de risco (APO12), gestão de mudanças organizacionais (BAI), entrega e
suporte (DSS) e monitoramento de desempenho (MEA), proporcionais ao tamanho
do projeto.

## 4. Gestão de projeto — Scrum + Kanban

Fonte: *The Scrum Guide* (Schwaber & Sutherland, 2020). Scrum é leve e
deliberadamente incompleto: define responsabilidades, eventos e artefatos, e
deixa as técnicas para o time — é aí que XP e Kanban entram.

### Papéis adaptados à nossa realidade

| Scrum | P33V3S |
|---|---|
| Product Owner | O criador: dono do produto, prioridade e aprovação |
| Scrum Master | O agente: garante o processo, remove impedimentos |
| Developers | Criador + agente em par |

### Eventos

- **Sprint:** ciclo curto de 1 a 2 semanas com uma meta clara (*Sprint Goal*).
- **Planning:** o que entra na Sprint e como será feito; só executa após o "pode".
- **Daily assíncrona:** registro curto de progresso, próximo passo e impedimentos.
- **Review:** demonstração do incremento funcionando; o criador inspeciona e adapta o backlog.
- **Retrospectiva:** o que melhorar no processo; vira item do backlog.

### Artefatos e compromissos

- **Product Backlog** ordenado por valor, ligado ao *Product Goal*.
- **Sprint Backlog** com a meta da Sprint.
- **Incremento** utilizável ao fim de cada Sprint, atendendo à **Definition of Done**.
- **Definition of Ready:** item só entra na Sprint com objetivo, critérios de
  aceite e dependências claros.

### Kanban (fluxo)

Quadro visual (A fazer → Fazendo → Revisão → Pronto), **limite de WIP** (poucas
frentes abertas por vez) e política explícita de quando algo pode avançar.
Scrum dá o ritmo; Kanban dá o fluxo dentro do ritmo (*Scrumban*).

## 5. Engenharia — XP + DevOps/SRE

Fonte: *Extreme Programming Explained* (Kent Beck). XP é o conjunto de práticas
de engenharia que o Scrum não prescreve:

- **Pair programming:** criador + agente em par; quem escreve, o outro revisa,
  questiona e aprende junto. Revisão contínua, não só no fim.
- **TDD:** teste automatizado antes do código (vermelho → verde → refatora).
- **Integração contínua (CI):** todo push roda build, testes e lint; CI verde
  é condição para merge.
- **Refatoração constante:** melhorar o desenho sem mudar comportamento,
  protegida pelos testes.
- **Design simples:** a solução mais simples que passa nos testes; sem
  complexidade especulativa.
- **Releases pequenas e frequentes:** entregar cedo, aprender cedo.
- **Propriedade coletiva e padrão de código:** qualquer parte pode ser
  melhorada por quem trabalha nela, seguindo o padrão do projeto.
- **Ritmo sustentável:** qualidade e aprendizado não se sustentam em exaustão.

**DevOps/SRE** complementa: automação de build e deploy (CD), infraestrutura
como código quando aplicável, observabilidade (logs, métricas, alertas),
rollback ensaiado e post-mortem sem culpa quando algo quebra.

## 6. Operação — ITIL 4

Fonte: PeopleCert/AXELOS. ITIL 4 organiza 34 práticas; aplicamos as que fazem
sentido para projeto publicado ou em uso, de forma proporcional:

- **Habilitação de mudanças (*change enablement*):** toda mudança é avaliada,
  aprovada e registrada antes de entrar. Mudanças padrão (baixo risco, já
  aprovadas), normais (avaliadas caso a caso) e emergenciais (caminho rápido,
  ainda assim registradas).
- **Gestão de incidentes:** restaurar o funcionamento o mais rápido possível,
  mesmo com contorno temporário.
- **Gestão de problemas:** investigar a causa raiz para o incidente não voltar;
  erro conhecido documentado com contorno.
- **Gestão de releases e implantação:** planejar, versionar e implantar com
  rollback disponível.
- **Melhoria contínua:** registro de melhorias alimentado por retrospectivas,
  incidentes e métricas.
- **Gestão de conhecimento:** documentação viva, runbooks e lições aprendidas.

Incidente ≠ problema: incidente é o incêndio (apagar rápido); problema é a
causa (não deixar pegar fogo de novo).

## 7. Arquitetura — TOGAF leve + C4 + ADR

- **C4:** diagramas em níveis (contexto, contêineres, componentes, código),
  versionados em Mermaid junto ao código.
- **ADR (*Architecture Decision Record*):** cada decisão relevante registrada
  com contexto, alternativas, decisão e consequências.
- **TOGAF como referência:** princípios de arquitetura e visão de futuro, sem
  a burocracia completa do ADM para projetos pequenos.

## 8. Segurança — ISO 27001 + NIST CSF + OWASP

- **Gestão de risco de segurança** proporcional ao projeto (ISO 27001 como
  referência de controles, sem buscar certificação).
- **NIST CSF:** identificar, proteger, detectar, responder, recuperar.
- **OWASP:** segurança no código (validação de entrada, autenticação,
  dependências atualizadas e auditadas, segredos fora do repositório).
- **Hacker do bem:** segurança para compreender e defender, nunca atacar
  (ver CODIGO-DE-ETICA.md).

## 9. Qualidade — ISO 9001 + CMMI leve

- **PDCA** (planejar, executar, verificar, agir) como ciclo de melhoria.
- **Medição e análise:** métricas simples e honestas por projeto.
- **Maturidade de processo (CMMI como referência):** evoluir de processo
  improvisado para processo definido, medido e otimizado — sem buscar nível
  formal de certificação.

## 10. Como se encaixa na nossa metodologia de 12 etapas

| Etapa da metodologia | Práticas aplicadas |
|---|---|
| 1. Ideia e objetivo | COBIT (valor e risco), Product Goal |
| 2. Pesquisa com evidência | Fontes oficiais, análise de alternativas |
| 3. Requisitos | Histórias de usuário, critérios de aceite, Definition of Ready |
| 4. Projeto conceitual | C4 contexto, glossário, domínio |
| 5. Projeto lógico | C4 contêineres/componentes, ADR |
| 6. Projeto físico | XP design simples, segurança OWASP, plano de testes |
| 7. Planejamento e aprovação | Scrum Planning, COBIT (aprovação do criador) |
| 8. Implementação | Sprint + Kanban, pair programming, TDD, CI |
| 9. Testes e revisão | Pirâmide de testes, code review, Definition of Done |
| 10. Publicação | ITIL mudança/release, SemVer, rollback |
| 11. Documentação | Gestão de conhecimento, diagramas vivos |
| 12. Retrospectiva | Scrum Retrospective, melhoria contínua ITIL, PDCA |

## 11. Métricas simples por projeto

Medir pouco e bem: lead time (ideia → entrega), itens concluídos por Sprint,
defeitos encontrados após publicação, cobertura de testes das partes críticas,
tempo de restauração em incidente e uma nota de aprendizado da retrospectiva.

## 12. Como aprendemos aplicando

1. Cada projeto novo declara no seu README quais práticas serão exercitadas.
2. Ao aplicar uma prática pela primeira vez, o agente explica o conceito, a
   fonte oficial e o porquê, antes de executar.
3. A retrospectiva registra o que a prática ensinou e o que ajustar.
4. Práticas novas entram uma de cada vez, para aprender de verdade — não tudo
   de uma vez virando papelada.

## 13. O que não adotamos, e por quê

- **SAFe e frameworks de escala:** para centenas de pessoas; desproporcional.
- **COBIT/ITIL/TOGAF completos:** adotamos princípios e práticas relevantes,
  como os próprios frameworks orientam para organizações pequenas.
- **Certificações formais:** o objetivo é aprender e aplicar, não colecionar selo.

## 14. Referências oficiais

- *The Scrum Guide* — scrumguides.org
- *Extreme Programming Explained* — Kent Beck
- ITIL 4 — PeopleCert
- COBIT 2019 — ISACA
- TOGAF — The Open Group
- ISO/IEC 27001 e ISO 9001 — ISO
- NIST Cybersecurity Framework — NIST
- OWASP — owasp.org
- PMBOK Guide — PMI

---

*Conhecimento em ação. Otimização com propósito. Tecnologia para evoluir.* 👑
