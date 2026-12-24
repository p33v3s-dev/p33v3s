# Changelog

Todas as mudanças relevantes do repositório oficial do P33V3S são registradas aqui, no formato [Keep a Changelog](https://keepachangelog.com/pt-BR/), com versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [Não lançado]

## [1.3.1] - 2026-12-24

### Adicionado
- Mapa completo do projeto no padrão de documentação: cada pasta e cada arquivo documentados, README em cada pasta principal e conferência de cobertura total (aprendido no 4UOS).

## [1.3.0] - 2026-12-24

### Adicionado
- Padrão de documentação completa para leigo, aprendido no 4UOS: manual completo fora do código, README com todas as telas, acesso de teste, limitações, o que faz e o que não foi projetado para fazer, requisitos funcionais, não funcionais e inversos, e código comentado passo a passo incluindo conjuntos de comandos que só fazem sentido juntos.

### Corrigido
- Artefato testável: ISO bootável sem compactar, somente como asset da release com tag (nunca pasta de releases nem ISO dentro do repositório).

## [1.2.0] - 2026-12-23

### Adicionado
- Regra de sincronização com o repositório principal: verificar sempre se uma mudança em qualquer projeto afeta o repositório principal e mantê-lo atualizado, sem nada quebrado ou desatualizado (`AGENTS.md`, `METODOLOGIA.md`, `PADRAO-DE-ENGENHARIA.md`, `TEMPLATE-DE-PROJETO.md`).
- Padrões aprendidos em projeto e promovidos para todos: o código se documenta (comentários didáticos no próprio fonte, em português), pastas bem organizadas (código por módulo, documentação por tipo, raiz limpa), projeto conceitual completo (imagem conceitual e diagramas de caso de uso), release testável (artefato para o criador testar + SHA256 + guia de teste) e visual idêntico ao conceito aprovado (arte real, fonte suave, nada de desenho quadrado/feio).

## [1.1.0] - 2026-12-22

### Adicionado
- Animação trabalhando original grande em altíssima qualidade, 1728×1728, com a ponta do rabo completa sem corte e a luz passando pelo rabo inteiro (`assets/animacoes/p33v3s-animacao-trabalhando-original-grande.gif`).
- Melhores práticas gerais e do agente de IA (`MELHORES-PRATICAS.md`, `MELHORES-PRATICAS-AGENTE-IA.md`).
- Política de privacidade, isenção de responsabilidade e privacidade e segurança do agente de IA (`PRIVACIDADE.md`, `ISENCAO-DE-RESPONSABILIDADE.md`, `PRIVACIDADE-E-SEGURANCA-AGENTE-IA.md`).
- Licença BSD 2-Clause, guia de contribuição, política de segurança e skill de nomes de projeto (`LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, `skills/project-naming/SKILL.md`).
- Código de ética do agente de IA (`CODIGO-DE-ETICA.md`).
- Manual de operação, personalidade, identidade e guia de replicação (`AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `REPLICACAO.md`).
- Template de projeto (`TEMPLATE-DE-PROJETO.md`).
- Metodologia e padrão de engenharia (`METODOLOGIA.md`, `PADRAO-DE-ENGENHARIA.md`).
- Whitepaper do projeto conceitual (`WHITEPAPER.md`, `WHITEPAPER-v1.1.md`).
- Artes transparentes e animação do raio transparente claro em `assets/`.

### Alterado
- Repositório reorganizado em pastas, com a raiz limpa (só `README.md`, `LICENSE` e `AGENTS.md`) e documentos e artes agrupados por categoria, sem perder nenhum arquivo.
- Seção “Documentação e identidade” do README reorganizada por categorias.

## [1.0.0] - 2026-12-21

### Adicionado
- Repositório oficial do P33V3S, com README e essência (`ESSENCIA.md`).
- Logo oficial sem chifres, avatar estático, avatar animado e animação trabalhando em `assets/`.
