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
- [ ] 4. Projeto conceitual (domínio, glossário, contexto, imagem conceitual, casos de uso)
- [ ] 5. Projeto lógico (módulos, dados, fluxos, ADRs)
- [ ] 6. Projeto físico (tecnologias, pastas, infraestrutura, testes)
- [ ] 7. Plano exato apresentado e aprovado pelo criador
- [ ] 8. Implementação em branch curta, commits convencionais
- [ ] 9. Testes e revisão, CI verde
- [ ] 10. Merge na `main`, tag SemVer, release testável (artefato + SHA256 + guia) e changelog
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
- **Imagem conceitual:** como o sistema deve ficar (telas e experiência final), aprovada pelo criador. A implementação deve ficar idêntica a ela: arte real, fonte suave, nada de desenho quadrado/feio por código.
- **Diagramas de caso de uso:** fluxos principais desenhados (ator, objetivo, caminho feliz, alternativas, exceções).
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
│   ├── etapas/          (documentos das 12 etapas)
│   ├── conceito/        (imagem conceitual e casos de uso)
│   ├── entregas/        (documento, capturas e guia de cada entrega)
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
- **O código se documenta:** comentários didáticos no próprio código-fonte, em português, explicando o que está sendo feito e por quê.
- **Documentação completa para leigo:** manual em `docs/manual/`, galeria de telas em `docs/telas/`, README com telas, acesso de teste, limitações, requisitos (funcionais, não funcionais e inversos) e apontamentos para manual e código.
- Pastas bem organizadas: código por módulo, documentação por tipo, raiz limpa, README espelhando as pastas.

## 9. Testes e revisão

- Pirâmide de testes: unitários na base, integração no meio, E2E no topo.
- Cada requisito com ao menos um teste ou verificação correspondente.
- Pull Request com descrição, critério de aceite e CI verde.

## 10. Publicação, versionamento e rollback

- Merge na `main` só com **CI verde + aprovação do criador**.
- SemVer (`MAJOR.MINOR.PATCH`), tag, release e `CHANGELOG.md` atualizado.
- **Release testável:** artefato para o criador testar (por exemplo, ISO bootável sem compactar, só como asset da release com tag) + SHA256 + guia de teste, em toda release. Mostrar captura real antes de publicar.
- Verificar se a mudança afeta o repositório principal do P33V3S e sincronizar o que valer para todos os projetos.
- Se quebrar: rollback imediato por revert ou retorno à última tag boa; correção em branch nova. Nunca reescrever histórico publicado.

## 11. Documentação

- [ ] `README.md` — o que é, objetivo, como rodar
- [ ] `docs/requisitos.md` — elicitação completa
- [ ] `docs/arquitetura.md` — diagramas conceitual, lógico e físico
- [ ] `docs/adr/` — decisões registradas
- [ ] `CHANGELOG.md` — histórico de versões
- [ ] Guia de teste — como baixar o artefato da release, conferir o SHA256 e testar

## 12. Retrospectiva e aprendizado de verdade

1. **Explicar de volta:** resumir, com as próprias palavras, o que foi construído e por quê.
2. **Registrar:** conceitos novos, erros cometidos e como foram corrigidos.
3. **Avaliar o método:** o que funcionou e o que ajustar.
4. **Próximo passo:** nova ideia, melhoria ou aprofundamento.

> Se não dá para explicar, ainda não aprendeu. O projeto só termina quando o aprendizado é demonstrável.

---

*Template vivo: evolui no mesmo arquivo, com versionamento de verdade. 👑*
