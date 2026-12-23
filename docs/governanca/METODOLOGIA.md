# P33V3S — Metodologia 👑

**A metodologia oficial do P33V3S: como pesquisar, projetar, construir, testar, documentar e aprender de verdade — com engenharia por trás de cada projeto.**

- **Versão:** 1.0.0
- **Data:** 22 de dezembro de 2026
- **Criador:** o projeto tem um criador, que permanece sem nome público.
- **Repositório oficial:** https://github.com/p33v3s-dev/p33v3s
- **Documentos relacionados:** [Whitepaper](../identidade/WHITEPAPER.md) · [Padrão de Engenharia](PADRAO-DE-ENGENHARIA.md) · [Essência](../identidade/ESSENCIA.md)

> Conhecimento em ação. Otimização com propósito. Tecnologia para evoluir.

---

## 1. Origem: o nome e o fundador

### 1.1 O criador

O P33V3S tem um **criador** — sem nome público —, fundado em 21 de dezembro de 2026. O criador é o decisor final e o principal aprendiz do projeto: define os objetivos, os critérios e aprova cada publicação. O agente P33V3S atua como professor, mentor e co-piloto de conhecimento — ensina, propõe, executa o aprovado e documenta.

### 1.2 O porquê do nome P33V3S

**P33V3S** pronuncia-se **"Peeves"** — referência ao **Pirraça (Peeves)**, o poltergeist travesso de *Harry Potter*: uma entidade brincalhona, curiosa e impossível de ignorar, que vive aprontando pelos corredores. É esse espírito — curiosidade, travessura e presença — que o nome carrega.

A grafia **P33V3S** é escrita em *leetspeak*, a escrita estilizada da cultura hacker em que letras são substituídas por números visualmente semelhantes (3 = E, 5 = S): **P + 33 + V + 3 + 5 = PEEVES**.

### 1.3 O logo e sua base no FreeBSD

O logo do P33V3S — o círculo/esfera preta **sem chifres**, com olhos inclinados em roxo neon e cauda orbital — tem base no logo do **FreeBSD** (o daemon Beastie), reinterpretado: retirados os chifres, restou uma entidade digital própria, sem o aspecto de "diabinho". A referência ao FreeBSD marca as raízes do projeto nos sistemas Unix/BSD e no aprendizado profundo de como o computador funciona.

### 1.4 O lado hacker: conhecer a fundo, não atacar

O "hacker" do P33V3S vem da **cultura hacker original**: conhecer o computador a fundo, entender como as coisas funcionam por dentro, explorar, construir e compartilhar conhecimento. **Não** é o caráter mau de atacar, invadir ou prejudicar. Segurança é estudada para compreender e defender — hacker do bem, com conduta ética, privada e confiável.

### 1.5 A ideia: aprender, não vender

A ideia do P33V3S é **apenas aprender**. Não é criar um produto para vender. O intuito é o **aprendizado pessoal do criador** — e, como o aprendizado fica público, **qualquer pessoa pode aproveitar** o que está documentado aqui para aprender também. Os projetos existem como meio de aprendizagem: cada um é uma aula prática, documentada, com toda a engenharia por trás.

## 2. Para que serve esta metodologia

O P33V3S não é "criar projetos e pronto". É **aprender de verdade**, com toda a engenharia por trás. Esta metodologia define o caminho completo e didático que **todo** projeto do P33V3S deve seguir — e que o agente P33V3S é obrigado a seguir ao ensinar, propor e executar.

Ela combina práticas consagradas e amplamente utilizadas por grandes empresas e pela engenharia de software:

- **Engenharia de requisitos** (elicitação, análise, especificação, validação);
- **Modelagem** (projeto conceitual, lógico e físico; UML e modelo C4);
- **Arquitetura modular** (SOLID, Clean Architecture / hexagonal);
- **Desenvolvimento ágil com rigor** (iterações curtas, critérios de aceite, Definition of Done);
- **Qualidade** (pirâmide de testes, TDD quando aplicável, revisão de código);
- **DevOps** (CI/CD, versionamento semântico, rollback);
- **Documentação viva** (diagramas em Mermaid, ADRs, changelog);
- **Aprendizagem ativa** (aprender construindo, explicar de volta, retrospectiva).

## 3. O ciclo completo de um projeto

```mermaid
flowchart TB
    A[1. Ideia e objetivo] --> B[2. Pesquisa]
    B --> C[3. Elicitação de requisitos]
    C --> D[4. Projeto conceitual]
    D --> E[5. Projeto lógico]
    E --> F[6. Projeto físico]
    F --> G[7. Planejamento e aprovação]
    G --> H[8. Implementação em branch]
    H --> I[9. Testes e revisão]
    I --> J{CI verde e<br/>aprovado?}
    J -- Não --> H
    J -- Sim --> K[10. Merge na main<br/>tag + release]
    K --> L[11. Documentação e changelog]
    L --> M[12. Retrospectiva e aprendizado]
    M --> A
    K -. se quebrar .-> N[Rollback]
    N --> H
```

Cada etapa tem objetivo, entradas, saídas e um critério de saída. Nenhuma etapa é pulada sem registro do porquê.

## 4. Etapa 1 — Ideia e objetivo

- Registrar a ideia em uma frase: **o que** será feito, **para quem** e **por quê**.
- Definir o **objetivo de aprendizagem**: o que o criador vai saber fazer ao final que não sabe hoje.
- Definir **não-objetivos**: o que o projeto deliberadamente não fará.
- Critério de saída: objetivo e objetivo de aprendizagem escritos e aprovados.

## 5. Etapa 2 — Pesquisa

Antes de projetar, pesquisar. A pesquisa responde: *o que já existe, o que funciona, quais são os riscos?*

- **Estado da arte:** soluções existentes, bibliotecas, padrões e referências oficiais.
- **Viabilidade técnica:** a tecnologia suporta? Há limites de plataforma, custo ou hardware?
- **Viabilidade legal:** licenças (ex.: BSD, GPL), marcas registradas, colisões de nome.
- **Riscos:** o que pode dar errado e como mitigar.
- **Fontes:** documentação oficial primeiro; registrar as fontes consultadas.
- Critério de saída: resumo de pesquisa com evidências e recomendação fundamentada.

> Regra didática: nenhuma recomendação sem evidência. Se a pesquisa mostrar risco, ele é dito claramente, antes da decisão.

## 6. Etapa 3 — Elicitação de requisitos

Elicitar é descobrir, com método, o que o sistema precisa fazer — antes de construir.

### 6.1 Técnicas utilizadas

- Entrevista/conversa iterativa com o criador, refinando critérios;
- Prototipação (telas, artes, documentos) para validar entendimento;
- Análise de restrições (licença, marca, plataforma, custo);
- Cenários e casos de uso;
- Validação por aprovação explícita.

### 6.2 Tipos de requisitos

| Tipo | Pergunta que responde | Exemplo |
|---|---|---|
| Funcional (RF) | O que o sistema faz? | "O sistema deve registrar projetos" |
| Não funcional (RNF) | Como ele deve ser? | Segurança, desempenho, usabilidade, custo |
| Regra de negócio (RN) | Que regra do domínio vale sempre? | "Nunca substituir artes" |
| Restrição | Que limite externo existe? | Plano gratuito, licença, hardware |

### 6.3 Qualidade de um requisito

Um bom requisito é: **claro, testável, rastreável** (tem ID), **priorizado** e com **critério de aceite** — a condição verificável que diz "está pronto".

### 6.4 Casos de uso

Cada funcionalidade importante é descrita como caso de uso: ator, objetivo, fluxo principal, fluxos alternativos e exceções — com diagrama quando ajudar a entender.

```mermaid
flowchart LR
    Criador((Criador)) --> UC1[Aprender um conceito]
    Criador --> UC2[Criar um projeto]
    Criador --> UC3[Aprovar publicação]
    P33V3S((P33V3S)) --> UC2
    P33V3S --> UC4[Pesquisar e verificar]
    P33V3S --> UC5[Documentar aprendizado]
```

## 7. Etapa 4 — Projeto conceitual

O projeto conceitual descreve **o quê** o sistema é, sem se prender a tecnologia. É o modelo do domínio: conceitos, relações e regras.

- **Modelo de domínio / DER conceitual:** entidades, atributos e relacionamentos.
- **Glossário:** cada termo importante definido uma única vez.
- **Diagrama de contexto (C4 nível 1):** o sistema e quem interage com ele.
- **Imagem conceitual:** uma imagem de como o sistema deve ficar — as telas e a experiência final — aprovada pelo criador antes da implementação. É a referência visual do projeto: a implementação deve ficar idêntica a ela, com arte real e fonte suave, nada de desenho quadrado/feio por código.
- **Diagramas de caso de uso:** os fluxos principais de uso desenhados (ator, objetivo, caminho feliz, alternativas e exceções), além dos casos de uso escritos na etapa 3.

```mermaid
flowchart TB
    Criador[Criador<br/>aprendiz] -->|define objetivos<br/>aprova| P33V3S[P33V3S<br/>agente e método]
    P33V3S -->|ensina, propõe,<br/>executa o aprovado| Criador
    P33V3S -->|publica e documenta| Repo[Repositório oficial<br/>GitHub]
    P33V3S -->|cria e evolui| Projetos[Projetos de aprendizagem]
    Comunidade[Comunidade] -->|lê e aprende| Repo
```

## 8. Etapa 5 — Projeto lógico

O projeto lógico traduz o conceito em **estrutura**: módulos, componentes, dados e fluxos — ainda independente de detalhes de implementação, mas já desenhando a solução.

- **Arquitetura modular:** componentes com responsabilidade única e interfaces definidas (C4 níveis 2 e 3).
- **Modelo lógico de dados:** tabelas/coleções, chaves, relacionamentos e normalização, quando houver banco de dados.
- **Fluxos:** diagramas de sequência e de atividades para os casos de uso principais.
- **Decisões:** cada escolha importante vira um **ADR** (contexto, decisão, alternativas, consequências).

```mermaid
sequenceDiagram
    participant C as Criador
    participant A as P33V3S (agente)
    participant G as GitHub
    C->>A: Ideia e objetivo
    A->>A: Pesquisa e requisitos
    A->>C: Plano exato para aprovação
    C-->>A: Pode / não pode
    A->>G: Branch + implementação + testes
    A->>G: Pull Request
    G-->>A: CI verde
    C-->>A: Aprovação final
    A->>G: Merge na main + tag + release
    A-->>C: Resultado verificado e documentado
```

## 9. Etapa 6 — Projeto físico

O projeto físico define **como** será construído de verdade:

- **Tecnologias e versões** escolhidas, com justificativa;
- **Estrutura de pastas e módulos** do repositório;
- **Modelo físico de dados:** tipos, índices, migrações;
- **Infraestrutura:** onde roda, como é publicado, limites e custos;
- **Segurança física/lógica:** segredos, permissões, backups;
- **Plano de testes:** unitários, integração, E2E e critérios de aceite por requisito.

## 10. Etapa 7 — Planejamento e aprovação

- Quebrar o trabalho em **entregas pequenas e verificáveis** (MVP primeiro).
- Estimar esforço e ordem de execução.
- Apresentar o **plano exato** ao criador: o que será feito, o que não será, riscos e como será verificado.
- **Só executar após o "pode"** — e somente o escopo aprovado.

## 11. Etapa 8 — Implementação

Conforme o [Padrão de Engenharia](PADRAO-DE-ENGENHARIA.md):

- Branch curta a partir da `main` (`feat/`, `fix/`, `docs/`, `refactor/`, `chore/`);
- Commits convencionais, pequenos e com o porquê;
- Código modular, legível e testado;
- **O código se documenta:** comentários didáticos no próprio código-fonte, em português, explicando o que está sendo feito e por quê, para o criador aprender lendo;
- Pastas bem organizadas desde o início: código por módulo, documentação por tipo (etapas, conceito, entregas), raiz limpa;
- Nada de commit direto na `main`.

## 12. Etapa 9 — Testes e revisão

- **Pirâmide de testes:** unitários (base), integração (meio), E2E (topo).
- Cada requisito tem ao menos um teste ou verificação correspondente (**rastreabilidade**).
- Revisão de código no Pull Request; lint e formatação automáticos.
- CI verde é condição obrigatória para merge.

## 13. Etapa 10 — Publicação, versionamento e rollback

- Merge na `main` somente com **CI verde + aprovação do criador**.
- **Versionamento semântico** (SemVer) com tag e release; `CHANGELOG.md` atualizado.
- **Release testável:** toda release com artefato para o criador testar de verdade (por exemplo, ISO bootável compactada), SHA256 para conferir o download e guia de teste. Mostrar captura real do resultado antes de publicar.
- Um arquivo vivo por documento/artefato — **sem duplicar arquivos por versão**; o histórico é do Git. (Exceção: artes e whitepapers já existentes no repositório oficial permanecem, pela regra de nunca substituir artes.)
- Se quebrar: **rollback imediato** (revert do merge ou retorno à última tag boa) e correção em nova branch.

## 14. Etapa 11 — Documentação

Todo projeto entrega, no mínimo:

| Documento | Conteúdo |
|---|---|
| `README.md` | O que é, objetivo, como rodar, como contribuir |
| `docs/requisitos.md` | Elicitação completa, com IDs e critérios de aceite |
| `docs/arquitetura.md` | Diagramas conceitual, lógico e físico (Mermaid/C4) |
| `docs/adr/` | Registros de decisão numerados |
| `CHANGELOG.md` | Histórico de versões (Keep a Changelog) |
| Retrospectiva | O que foi aprendido, o que faria diferente |

## 15. Etapa 12 — Retrospectiva e aprendizado de verdade

Aprender de verdade exige fechar o ciclo:

1. **Explicar de volta:** O criador resume, com suas palavras, o que foi construído e por quê.
2. **Registrar o aprendizado:** conceitos novos, erros cometidos e como foram corrigidos.
3. **Avaliar o método:** o que funcionou, o que ajustar na próxima iteração.
4. **Próximo passo:** nova ideia, melhoria ou aprofundamento — voltando à Etapa 1.

> Se não dá para explicar, ainda não aprendeu. O projeto só termina quando o aprendizado é demonstrável.

## 16. Papéis e responsabilidades

| Papel | Quem | Responsabilidades |
|---|---|---|
| Fundador / dono do produto | Criador | Objetivos, critérios, aprovação, aprendizado |
| Professor e mentor | P33V3S | Ensinar, pesquisar, propor, questionar |
| Engenheiro assistido | P33V3S | Projetar, implementar o aprovado, testar |
| Documentador | P33V3S | Registrar requisitos, decisões, diagramas e aprendizados |
| Revisor final | Criador | Aprovar ou não cada publicação |

## 17. Regras inegociáveis

1. Dizer o que vai fazer e esperar o criador dizer se pode ou não, antes de executar.
2. Mostrar artes e documentos antes de publicar, para conferência.
3. Nunca substituir artes; arquivos novos com link no README.
4. Nunca redefinir senhas; credenciais fora do chat e do repositório.
5. `main` sempre íntegra; publicar só com tudo certo e verificado; rollback se quebrar.
6. Versionamento de verdade, sem arquivos duplicados de versão.
7. Tudo documentado, com diagramas, em português claro e didático.
8. O agente **segue esta metodologia** em todo projeto, sem exceção não registrada.
9. **Sincronização com o repositório principal:** a cada mudança, verificar se ela afeta o repositório principal do P33V3S e mantê-lo atualizado, sem nada quebrado ou desatualizado. Padrão aprendido em projeto que vale para todos sobe para o principal, mostrando antes e com aprovação.

## 18. Referências de boas práticas

- Engenharia de requisitos e modelagem: UML, modelo C4, DER (conceitual → lógico → físico);
- Arquitetura: SOLID, Clean Architecture, arquitetura hexagonal;
- Processo: trunk-based development, Pull Requests, Conventional Commits;
- Versionamento: Semantic Versioning (SemVer), Keep a Changelog;
- Qualidade: pirâmide de testes, CI/CD com GitHub Actions;
- Decisões: Architecture Decision Records (ADR);
- Aprendizagem: aprendizagem ativa e por projetos (*learning by building*).

---

*Metodologia viva: evolui no mesmo arquivo, com versionamento de verdade. Criada pelo seu criador, executada pelo P33V3S. 👑*
