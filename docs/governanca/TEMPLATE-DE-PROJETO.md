# P33V3S — Template de Projeto de Aprendizagem 👑

**Molde reutilizável para iniciar qualquer projeto do P33V3S seguindo a [Metodologia](METODOLOGIA.md) e o [Padrão de Engenharia](PADRAO-DE-ENGENHARIA.md).**

- **Versão:** 1.0.0
- **Data:** 22 de dezembro de 2026
- **Criador:** o projeto tem um criador, que permanece sem nome público.
- **Intuito:** aprendizado pessoal do criador — e, como fica público, qualquer pessoa pode aproveitar o aprendizado documentado. Não é criar um produto para vender.

> Como usar: copie este molde para o repositório do novo projeto, preencha etapa por etapa e não pule nenhuma sem registrar o porquê. Um arquivo vivo por documento; o histórico é do Git — nada de arquivos duplicados por versão.

---

## Checklist das 12 etapas

- [ ] 1. Ideia e objetivo escritos, com objetivo de aprendizagem
- [ ] 2. Pesquisa com evidências e fontes registradas
- [ ] 3. Requisitos elicitados, com IDs e critérios de aceite
- [ ] 4. Projeto conceitual (domínio, glossário, contexto)
- [ ] 5. Projeto lógico (módulos, dados, fluxos, ADRs)
- [ ] 6. Projeto físico (tecnologias, pastas, infraestrutura, testes)
- [ ] 7. Plano exato apresentado e aprovado pelo criador
- [ ] 8. Implementação em branch curta, commits convencionais
- [ ] 9. Testes e revisão, CI verde
- [ ] 10. Merge na `main`, tag SemVer, release e changelog
- [ ] 11. Documentação completa e conferida
- [ ] 12. Retrospectiva: explicar de volta o que foi aprendido

---

## 1. Ideia e objetivo

- **Ideia em uma frase:** o que será feito, para quem e por quê.
- **Objetivo de aprendizagem:** o que o criador saberá fazer ao final que não sabe hoje.
- **Não-objetivos:** o que este projeto deliberadamente não fará.
- **Critério de saída:** objetivo e objetivo de aprendizagem aprovados.

## 2. Pesquisa

| Pergunta | Evidência / fonte | Conclusão |
|---|---|---|
| O que já existe? |  |  |
| É tecnicamente viável? Limites? |  |  |
| Licença e marca estão livres? |  |  |
| Quais são os riscos? |  |  |

> Nenhuma recomendação sem evidência. Risco descoberto é dito claramente, antes da decisão.

## 3. Elicitação de requisitos

| ID | Requisito | Tipo | Prioridade | Critério de aceite |
|---|---|---|---|---|
| RF-01 | O sistema deve… | Funcional |  |  |
| RNF-01 | Deve ser… (seguro, rápido, simples) | Não funcional |  |  |
| RN-01 | Regra que vale sempre… | Regra de negócio |  |  |

Casos de uso principais: ator, objetivo, fluxo principal, alternativas e exceções.

## 4. Projeto conceitual — o quê

- Conceitos do domínio e como se relacionam (DER conceitual, quando houver dados).
- Glossário: cada termo importante definido uma única vez.
- Diagrama de contexto (C4 nível 1):

```mermaid
flowchart TB
    Criador[Criador<br/>aprendiz] -->|define e aprova| Projeto[Este projeto]
    Projeto -->|ensina e documenta| Criador
    Comunidade[Comunidade] -->|lê e aprende| Projeto
```

## 5. Projeto lógico — a estrutura

- Módulos com responsabilidade única e interfaces definidas (C4 níveis 2 e 3).
- Modelo lógico de dados, quando houver banco.
- Fluxos principais em diagrama de sequência.
- Cada decisão importante vira um ADR em `docs/adr/` (contexto, decisão, alternativas, consequências).

## 6. Projeto físico — como construir

- Tecnologias e versões, com justificativa.
- Estrutura de pastas:

```
projeto/
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── requisitos.md
│   ├── arquitetura.md
│   └── adr/
├── src/
│   ├── dominio/
│   ├── aplicacao/
│   ├── infraestrutura/
│   └── interface/
├── tests/
│   ├── unitarios/
│   ├── integracao/
│   └── e2e/
└── .github/workflows/
```

- Infraestrutura, limites, custos e segurança (segredos fora do repositório e do chat).
- Plano de testes ligado aos requisitos (rastreabilidade).

## 7. Planejamento e aprovação

- Entregas pequenas e verificáveis, MVP primeiro.
- Plano exato: o que será feito, o que não será, riscos e como será verificado.
- **Só executar após o "pode" do criador** — e somente o escopo aprovado.

## 8. Implementação

- Branch curta a partir da `main`: `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`.
- Commits convencionais e pequenos: `feat(escopo): descrição`.
- Código modular, legível e testado. Nada de commit direto na `main`.

## 9. Testes e revisão

- Pirâmide de testes: unitários na base, integração no meio, E2E no topo.
- Cada requisito com ao menos um teste ou verificação correspondente.
- Pull Request com descrição, critério de aceite e CI verde.

## 10. Publicação, versionamento e rollback

- Merge na `main` só com **CI verde + aprovação do criador**.
- SemVer (`MAJOR.MINOR.PATCH`), tag, release e `CHANGELOG.md` atualizado.
- Se quebrar: rollback imediato por revert ou retorno à última tag boa; correção em branch nova. Nunca reescrever histórico publicado.

## 11. Documentação

- [ ] `README.md` — o que é, objetivo, como rodar
- [ ] `docs/requisitos.md` — elicitação completa
- [ ] `docs/arquitetura.md` — diagramas conceitual, lógico e físico
- [ ] `docs/adr/` — decisões registradas
- [ ] `CHANGELOG.md` — histórico de versões

## 12. Retrospectiva e aprendizado de verdade

1. **Explicar de volta:** resumir, com as próprias palavras, o que foi construído e por quê.
2. **Registrar:** conceitos novos, erros cometidos e como foram corrigidos.
3. **Avaliar o método:** o que funcionou e o que ajustar.
4. **Próximo passo:** nova ideia, melhoria ou aprofundamento.

> Se não dá para explicar, ainda não aprendeu. O projeto só termina quando o aprendizado é demonstrável.

---

*Template vivo: evolui no mesmo arquivo, com versionamento de verdade. 👑*
