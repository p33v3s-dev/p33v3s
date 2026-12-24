# P33V3S — Padrão de Engenharia 👑

**Padronização profissional para todos os projetos do P33V3S: versionamento de verdade, sem quebrar o projeto, com documentação e diagramas.**

- **Versão:** 1.0.0
- **Data:** 22 de dezembro de 2026
- **Aplica-se a:** todos os projetos do P33V3S, atuais e futuros.

> Conhecimento em ação. Otimização com propósito. Tecnologia para evoluir.

---

## 1. Objetivo

Garantir que todo projeto do P33V3S siga as práticas amplamente utilizadas por grandes empresas de tecnologia: arquitetura modular, versionamento semântico, fluxo de branches com revisão, testes automatizados, integração contínua, documentação viva com diagramas e capacidade de voltar ao estado anterior (rollback) se algo quebrar.

Nada é publicado na branch principal sem estar tudo certo e verificado.

## 2. Princípios

1. **A `main` é sagrada.** Ela sempre contém uma versão íntegra, testada e publicável do projeto.
2. **Versionamento de verdade.** Um único arquivo vivo por documento/artefato; o histórico é do Git. Nada de arquivos duplicados do tipo `v1`, `v1.1`, `final`, `final2`.
   - Exceção registrada: as artes e os whitepapers já existentes no repositório oficial do P33V3S permanecem como estão, por regra do mantenedor de nunca substituir artes. Daqui em diante, documentos evoluem no mesmo arquivo, versionados pelo Git e por tags de release.
3. **Mudança pequena e revisável.** Cada alteração é uma unidade lógica, com objetivo e critério de aceite.
4. **Tudo documentado.** Decisões, arquitetura e processos são registrados com diagramas.
5. **Modularidade.** O sistema é dividido em módulos com responsabilidades claras e interfaces definidas.
6. **Reversibilidade.** Toda publicação pode ser revertida para o estado anterior conhecido e bom.
7. **Automação da qualidade.** Testes e verificações rodam automaticamente antes de qualquer merge.

## 3. Versionamento

### 3.1 Versionamento Semântico (SemVer)

Todo projeto usa **SemVer**: `MAJOR.MINOR.PATCH` (ex.: `1.4.2`).

| Parte | Sobe quando |
|---|---|
| `MAJOR` | Mudança incompatível (quebra contrato/interface) |
| `MINOR` | Funcionalidade nova compatível |
| `PATCH` | Correção de defeito compatível |

- Versões são marcadas com **tags Git** (`v1.4.2`) e **releases** no GitHub, com notas de versão.
- Pré-lançamentos usam sufixo: `1.5.0-alpha.1`, `1.5.0-beta.1`, `1.5.0-rc.1`.
- O `CHANGELOG.md` segue o formato *Keep a Changelog*: Adicionado, Alterado, Corrigido, Removido, Segurança.

### 3.2 Commits convencionais

Mensagens de commit seguem **Conventional Commits**:

```
<tipo>(<escopo>): <descrição curta>

[corpo opcional: o porquê da mudança]
[rodapé opcional: referências, BREAKING CHANGE]
```

Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`, `perf`, `style`.

## 4. Fluxo de branches

Modelo adotado: **trunk-based development com branches curtas e Pull Requests** — o modelo predominante em grandes empresas modernas (Google, Meta, Microsoft), por manter a integração contínua e reduzir conflitos.

```mermaid
gitGraph
   commit id: "v1.0.0"
   branch feat/modulo-novo
   commit id: "feat: módulo"
   commit id: "test: cobertura"
   checkout main
   merge feat/modulo-novo id: "PR aprovado + CI verde"
   commit id: "v1.1.0" tag: "v1.1.0"
   branch fix/correcao
   commit id: "fix: defeito"
   checkout main
   merge fix/correcao id: "PR aprovado + CI verde"
   commit id: "v1.1.1" tag: "v1.1.1"
```

### 4.1 Regras

- `main`: protegida. **Ninguém commita direto nela** (exceto o registro inicial e documentos do repositório oficial, por decisão do mantenedor).
- Branches de trabalho, sempre a partir da `main` atualizada:
  - `feat/<nome>` — funcionalidade nova
  - `fix/<nome>` — correção
  - `docs/<nome>` — documentação
  - `refactor/<nome>` — refatoração sem mudar comportamento
  - `chore/<nome>` — manutenção
- Branches são **curtas**: nascem, são revisadas e morrem no merge. Nada de branch eterna.
- Merge somente via **Pull Request**, com:
  - descrição do que muda e por quê;
  - critério de aceite atendido;
  - CI verde (testes, lint, build);
  - aprovação do mantenedor;
  - sem conflitos com a `main`.
- Estratégia de merge: **squash merge** (histórico limpo, um commit por PR) ou merge commit para releases, conforme o projeto.

### 4.2 Publicação e rollback

```mermaid
flowchart LR
    A[Branch de trabalho] --> B[Pull Request]
    B --> C{CI verde e<br/>aprovado?}
    C -- Não --> A
    C -- Sim --> D[Merge na main]
    D --> E[Tag + Release]
    E --> F{Quebrou algo?}
    F -- Não --> G[Versão estável]
    F -- Sim --> H[Rollback: revert do PR<br/>ou retorno à tag anterior]
    H --> G
```

- Só publica na `main` quando estiver **tudo certo e verificado**.
- Se algo quebrar após a publicação: **rollback imediato** — `git revert` do merge (preferido, preserva histórico) ou retorno à última tag boa — e correção em branch nova.
- Nunca reescrever histórico publicado (`push --force` na `main` é proibido).
- **Release testável:** toda release sai com um artefato que o criador consegue testar de verdade (por exemplo, ISO bootável sem compactar, só como asset da release com tag), com SHA256 para conferir o download e guia de teste passo a passo — além de tag, release e CHANGELOG. Release que o criador não consegue testar está incompleta.

## 5. Arquitetura modular

Todo projeto é dividido em módulos com responsabilidade única, baixo acoplamento e alta coesão, seguindo princípios amplamente adotados (SOLID, Clean Architecture / arquitetura hexagonal quando aplicável).

```mermaid
flowchart TB
    subgraph Projeto
        UI[Interface / Apresentação]
        APP[Aplicação / Casos de uso]
        DOM[Domínio / Regras de negócio]
        INF[Infraestrutura / Dados e serviços externos]
    end
    UI --> APP --> DOM
    APP --> INF
    INF -. implementa portas .-> DOM
```

### 5.1 Regras de modularidade

- Cada módulo tem: responsabilidade clara, interface pública definida e testes próprios.
- Dependências apontam para dentro (domínio não conhece infraestrutura).
- Comunicação entre módulos só pela interface pública; nada de acessar detalhes internos de outro módulo.
- Estrutura padrão de repositório de projeto:

```
projeto/
├── README.md              # visão geral, como rodar, como contribuir
├── CHANGELOG.md           # histórico de versões
├── docs/
│   ├── arquitetura.md     # diagramas e decisões
│   ├── requisitos.md      # elicitação de requisitos
│   └── adr/               # registros de decisão (ADR-0001, ...)
├── src/
│   ├── dominio/
│   ├── aplicacao/
│   ├── infraestrutura/
│   └── interface/
├── tests/
│   ├── unitarios/
│   ├── integracao/
│   └── e2e/
└── .github/workflows/     # CI/CD
```

## 6. Qualidade e testes

- **Pirâmide de testes:** muitos unitários, alguns de integração, poucos ponta a ponta (E2E).
- Nenhum merge sem testes passando; funcionalidade nova entra com testes.
- Lint e formatação automáticos no CI.
- Revisão de código obrigatória no PR (o agente revisa, o mantenedor aprova).
- Critérios de aceite definidos antes da implementação (elicitação de requisitos).

## 7. Integração e entrega contínuas (CI/CD)

Pipeline padrão no GitHub Actions, a cada PR e a cada merge na `main`:

```mermaid
flowchart LR
    A[Push / PR] --> B[Lint]
    B --> C[Testes unitários]
    C --> D[Testes de integração]
    D --> E[Build]
    E --> F{Branch main?}
    F -- Sim --> G[Tag + Release]
    F -- Não --> H[Aguardar revisão]
```

## 8. Documentação

- **O código se documenta:** documentação didática no próprio código-fonte, em português, explicando o que está sendo feito e por quê — cabeçalho do arquivo, cada função e cada bloco importante comentados, para o criador aprender lendo o código. Comentário claro e honesto, sem encher linguiça.
- **Documentação completa para leigo:** manual completo fora do código (visão geral, uso, compilação comando a comando, geração do artefato testável, arquitetura a fundo, guia do código-fonte, glossário, problemas comuns, limitações/escopo e requisitos funcionais, não funcionais e inversos) e README com todas as telas, acesso de teste, o que faz e o que não foi projetado para fazer, limitações e apontamentos para manual e código. Qualquer pessoa leiga deve conseguir compreender como o sistema funciona a fundo.
- **Pastas bem organizadas:** código-fonte por módulo e documentação por tipo (etapas, conceito, entregas), raiz limpa e README espelhando as pastas. Nada de arquivo solto sem lugar.
- **Visual idêntico ao conceito aprovado:** quando houver conceito visual aprovado, a implementação usa arte real e fonte suave, idêntica ao conceito — nada de desenho quadrado/feio por código. Mostrar captura real do resultado antes de publicar.

- **README** de cada projeto: o que é, objetivo, como rodar, como contribuir, licença.
- **Requisitos:** documento de elicitação (funcionais, não funcionais, regras de negócio, casos de uso).
- **Arquitetura:** diagramas em **Mermaid** (versionados junto do código, renderizados pelo GitHub) — contexto, componentes, fluxo e sequência, no espírito do modelo C4.
- **ADRs (Architecture Decision Records):** cada decisão importante vira um registro numerado: contexto, decisão, alternativas e consequências.
- **CHANGELOG** atualizado a cada release.
- Documentação evolui **no mesmo arquivo**, versionada pelo Git — sem duplicar arquivos por versão.

## 9. Governança do processo

1. Elicitar requisitos e critérios de aceite.
2. Propor o plano exato ao mantenedor.
3. Aguardar aprovação ("pode ou não pode").
4. Implementar em branch de trabalho.
5. Abrir PR com descrição, testes e documentação.
6. CI verde + aprovação → merge na `main`.
7. Tag SemVer + release com notas.
8. Se quebrar: rollback imediato e correção em nova branch.
9. Registrar aprendizados e decisões (ADR/CHANGELOG).
10. **Sincronizar com o repositório principal:** verificar se a mudança afeta regras, padrões, metodologia, template ou essência do P33V3S; o que valer para todos os projetos sobe para o repositório principal (mostrando antes e com aprovação), sem nada quebrado ou desatualizado.

## 10. Segurança

- Credenciais nunca vão para o repositório nem para o chat; segredos vivem em cofre/ambiente.
- Dependências revisadas e atualizadas; alertas de vulnerabilidade ativos.
- Menor privilégio em contas, tokens e automações.
- Nunca redefinir senhas do mantenedor.

## 11. Resumo do padrão

| Tema | Padrão adotado |
|---|---|
| Versionamento | SemVer + tags + releases + CHANGELOG |
| Commits | Conventional Commits |
| Branches | Trunk-based, branches curtas, PR obrigatório |
| Publicação | Só com CI verde e aprovação; rollback por revert/tag |
| Arquitetura | Modular, SOLID, Clean/Hexagonal quando aplicável |
| Testes | Pirâmide de testes, CI no GitHub Actions |
| Documentação | README, requisitos, Mermaid/C4, ADRs; código se documenta |
| Release | Testável pelo criador: artefato + SHA256 + guia de teste |
| Pastas | Código por módulo, documentação por tipo, raiz limpa |
| Sincronização | Padrão novo sobe para o repositório principal |
| Arquivos | Um arquivo vivo por documento; histórico no Git |

---

*Este padrão é um documento vivo: evolui no mesmo arquivo, com versionamento de verdade. 👑*
