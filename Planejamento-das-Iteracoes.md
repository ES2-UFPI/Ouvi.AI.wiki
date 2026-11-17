Planejamento das iterações do **Ouvi.AI**. Sprints de duas semanas (o 1º começa em 15/10/2026); estimativas em pontos com Planning Poker (escala de Fibonacci: 1, 2, 3, 5, 8, 13). As issues dos sprints futuros são abertas no Sprint Planning de cada sprint.

# Atalhos
- [1ª Iteração](#1ª-iteração) (15/10 a 27/10)
- [2ª Iteração](#2ª-iteração) (05/11 a 17/11)
- [Sprint Review da 2ª Iteração](#sprint-review)
- [Testes por membro](#testes-por-membro)
- [Decisões que mudaram em relação ao planejamento](#decisões-que-mudaram-em-relação-ao-planejamento)
- [Backlog remanescente](#backlog-remanescente)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | --- |
| 15/10/2026 | 0.1 | Sprint 1: Planejamento | [Allyson Kawã](https://github.com/Devallyson) |
| 15/10/2026 | 0.2 | Planejamento das iterações 2, 3 e 4 | [Allyson Kawã](https://github.com/Devallyson) |
| 20/10/2026 | 0.3 | Sprint 1: atualiza tarefas finalizadas | [Allyson Kawã](https://github.com/Devallyson) |
| 27/10/2026 | 0.4 | Sprint 1: atualiza tarefas finalizadas (#26 a #36) e registra as tarefas adiantadas da 2ª Iteração (#58 a #67) | [Allyson Kawã](https://github.com/Devallyson) |
| 27/10/2026 | 0.5 | Sprint 1: avaliação da equipe | [Allyson Kawã](https://github.com/Devallyson) |
| 03/11/2026 | 0.6 | Sprint 2: planejamento da 2ª Iteração (05/11 a 17/11): novo líder, itens do backlog, atividades, estimativas e testes com integração contínua; remove do planejamento as iterações 3 e 4 | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |
| 04/11/2026 | 0.7 | Sprint 2: marca as tarefas de testes e integração contínua como finalizadas ([PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116)) | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |
| 12/11/2026 | 0.8 | Sprint 2: liga cada tarefa ao PR que a implementa, marca #88 e #89 como finalizadas e registra as decisões que mudaram em relação ao planejamento ([#89](https://github.com/ES2-UFPI/Ouvi.AI/issues/89)) | [Allyson Kawã](https://github.com/Devallyson) |
| 17/11/2026 | 0.9 | Sprint 2: marca as tarefas finalizadas (#81, #97 a #115), registra o Sprint Review, a release v0.2.0 e a avaliação da equipe | [Allyson Kawã](https://github.com/Devallyson) |
| 17/11/2026 | 0.10 | Sprint 2: quadro de testes por membro | [Allyson Kawã](https://github.com/Devallyson) |

# Papéis da equipe
| Papel | Nome |
|:---|:---|
| Dono do Produto, Desenvolvedor e Revisor | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |
| Desenvolvedor e Revisor | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |
| Desenvolvedor e Revisor | [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) |

A liderança muda a cada sprint (ver "Informações do Sprint" de cada iteração).

***

# 1ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 15/10/2026 |
| Data de Término | 27/10/2026 |
| Total de Pontos | 52 |
| Duração | 13 dias |
| Líder | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |
| Milestone | [Sprint 1](https://github.com/ES2-UFPI/Ouvi.AI/milestone/1) |

## Itens do Backlog Selecionados
| Prioridade | Item do Backlog | Por que agora |
|:---|:---|:---|
| 1 | [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Sem ambiente padronizado a equipe não consegue desenvolver. |
| 2 | [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | O usuário precisa de conta para guardar seus filtros. |
| 3 | [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | É o diferencial do produto: o usuário escolhe o que muda de idioma. |

## História Planejada do Sprint

| Backlog Item | Atividade | Issues | Pontos | Finalizada |
|:---|:---|:---|:---|:---|
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Criar Dockerfile da API | [#19](https://github.com/ES2-UFPI/Ouvi.AI/issues/19) | 2 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Criar docker-compose com API, PostgreSQL e MinIO | [#20](https://github.com/ES2-UFPI/Ouvi.AI/issues/20) | 3 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Criar .env.example e incluir .env no .gitignore | [#21](https://github.com/ES2-UFPI/Ouvi.AI/issues/21) | 1 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Criar esqueleto FastAPI com módulos e rota /health | [#22](https://github.com/ES2-UFPI/Ouvi.AI/issues/22) | 2 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Configurar SQLAlchemy, Alembic e Settings | [#23](https://github.com/ES2-UFPI/Ouvi.AI/issues/23) | 3 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Criar projeto Vite + React + TypeScript + Tailwind | [#24](https://github.com/ES2-UFPI/Ouvi.AI/issues/24) | 2 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Escrever README de execução local | [#25](https://github.com/ES2-UFPI/Ouvi.AI/issues/25) | 1 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Criar modelo User, migração e UserRepository | [#26](https://github.com/ES2-UFPI/Ouvi.AI/issues/26) | 2 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Implementar POST /auth/register com hash argon2 | [#27](https://github.com/ES2-UFPI/Ouvi.AI/issues/27) | 3 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Implementar POST /auth/login e /auth/refresh com JWT | [#28](https://github.com/ES2-UFPI/Ouvi.AI/issues/28) | 5 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Criar dependência get_current_user para rotas protegidas | [#29](https://github.com/ES2-UFPI/Ouvi.AI/issues/29) | 2 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Criar telas de login e cadastro | [#30](https://github.com/ES2-UFPI/Ouvi.AI/issues/30) | 5 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Guardar o token e criar rota protegida com redirecionamento | [#31](https://github.com/ES2-UFPI/Ouvi.AI/issues/31) | 3 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Criar modelo ListeningFilter com regras em JSONB e migração | [#32](https://github.com/ES2-UFPI/Ouvi.AI/issues/32) | 3 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Implementar CRUD de filtros em /filters | [#33](https://github.com/ES2-UFPI/Ouvi.AI/issues/33) | 5 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Implementar GET /stories com lista simples de histórias | [#34](https://github.com/ES2-UFPI/Ouvi.AI/issues/34) | 2 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Criar tela do Filtro de Audição | [#35](https://github.com/ES2-UFPI/Ouvi.AI/issues/35) | 5 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Salvar e carregar o filtro pela API | [#36](https://github.com/ES2-UFPI/Ouvi.AI/issues/36) | 3 | <ul><li>[x] </li></ul> |

## Tarefas adiantadas da 2ª Iteração
Com as tarefas do Sprint 1 concluídas antes do prazo, a equipe adiantou tarefas da 2ª Iteração. Elas não entram nos 52 pontos do Sprint 1.

| Backlog Item | Atividade | Issues | Responsável | Finalizada |
|:---|:---|:---|:---|:---|
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Criar interface ObjectStorage e adaptador S3Storage (MinIO) | [#58](https://github.com/ES2-UFPI/Ouvi.AI/issues/58) | [Allyson](https://github.com/Devallyson) | <ul><li>[x] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Criar player de áudio com play/pausa, avanço/retorno de 15 s e velocidade | [#59](https://github.com/ES2-UFPI/Ouvi.AI/issues/59) | [Arielly](https://github.com/AriellyCris) | <ul><li>[x] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Implementar endpoint de streaming de áudio com suporte a HTTP Range | [#60](https://github.com/ES2-UFPI/Ouvi.AI/issues/60) | [Allyson](https://github.com/Devallyson) | <ul><li>[x] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Criar o botão "Ouvir" no filtro e a página do player | [#61](https://github.com/ES2-UFPI/Ouvi.AI/issues/61) | [Arielly](https://github.com/AriellyCris) | <ul><li>[x] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Configurar Vitest e testar o player | [#62](https://github.com/ES2-UFPI/Ouvi.AI/issues/62) | [Arielly](https://github.com/AriellyCris) | <ul><li>[x] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Criar modelos Segment e Annotation, estender Story e criar migração | [#63](https://github.com/ES2-UFPI/Ouvi.AI/issues/63) | [Jeovando](https://github.com/JeovandoJr) | <ul><li>[x] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Cadastrar histórias bilíngues segmentadas em frases (seed) | [#64](https://github.com/ES2-UFPI/Ouvi.AI/issues/64) | [Jeovando](https://github.com/JeovandoJr) | <ul><li>[x] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Implementar detector de phrasal verbs com spaCy como Strategy | [#65](https://github.com/ES2-UFPI/Ouvi.AI/issues/65) | [Jeovando](https://github.com/JeovandoJr) | <ul><li>[x] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Criar TextAnnotator, alinhamento PT/EN e comando de anotação | [#66](https://github.com/ES2-UFPI/Ouvi.AI/issues/66) | [Jeovando](https://github.com/JeovandoJr) | <ul><li>[x] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Implementar GET /stories/{id}/segments com os trechos candidatos | [#67](https://github.com/ES2-UFPI/Ouvi.AI/issues/67) | [Jeovando](https://github.com/JeovandoJr) | <ul><li>[x] </li></ul> |


## Avaliação do Desempenho
Cada integrante tem 1 ponto; o total da equipe é 3 pontos (3 integrantes). Todos trabalharam de forma equilibrada, por isso a pontuação é igual.

| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| [Allyson Kawã Santos da Silva](https://github.com/Devallyson) | Líder do Sprint: conduziu o planejamento, as dailies e a documentação da iteração na wiki. Backend: modelo User e UserRepository ([#26](https://github.com/ES2-UFPI/Ouvi.AI/issues/26)), modelo ListeningFilter com regras em JSONB ([#32](https://github.com/ES2-UFPI/Ouvi.AI/issues/32)) e CRUD de filtros em /filters ([#33](https://github.com/ES2-UFPI/Ouvi.AI/issues/33)). Adiantou da 2ª Iteração a interface ObjectStorage com MinIO ([#58](https://github.com/ES2-UFPI/Ouvi.AI/issues/58)) e o streaming de áudio com URL assinada e HTTP Range ([#60](https://github.com/ES2-UFPI/Ouvi.AI/issues/60)). Criou o workflow que fecha as issues no merge. 10 revisões de PR. | 1 |
| [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) | Dono do Produto. Backend: Dockerfile da API ([#19](https://github.com/ES2-UFPI/Ouvi.AI/issues/19)), esqueleto FastAPI ([#22](https://github.com/ES2-UFPI/Ouvi.AI/issues/22)), SQLAlchemy, Alembic e Settings ([#23](https://github.com/ES2-UFPI/Ouvi.AI/issues/23)), cadastro, login/refresh com JWT e get_current_user ([#27](https://github.com/ES2-UFPI/Ouvi.AI/issues/27), [#28](https://github.com/ES2-UFPI/Ouvi.AI/issues/28), [#29](https://github.com/ES2-UFPI/Ouvi.AI/issues/29)) e GET /stories ([#34](https://github.com/ES2-UFPI/Ouvi.AI/issues/34)). Adiantou da 2ª Iteração todo o processamento de texto: modelos Segment e Annotation, seed das histórias, detector de phrasal verbs com spaCy, TextAnnotator com alinhamento PT/EN e GET /stories/{id}/segments ([#63](https://github.com/ES2-UFPI/Ouvi.AI/issues/63) a [#67](https://github.com/ES2-UFPI/Ouvi.AI/issues/67)). Fez o merge na main e a release v0.1.0 com as release notes. 13 revisões de PR. | 1 |
| [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) | Infraestrutura e frontend: docker-compose ([#20](https://github.com/ES2-UFPI/Ouvi.AI/issues/20)), .env.example ([#21](https://github.com/ES2-UFPI/Ouvi.AI/issues/21)), projeto Vite + React + TypeScript + Tailwind ([#24](https://github.com/ES2-UFPI/Ouvi.AI/issues/24)), README ([#25](https://github.com/ES2-UFPI/Ouvi.AI/issues/25)), telas de login e cadastro ([#30](https://github.com/ES2-UFPI/Ouvi.AI/issues/30)), token e rota protegida ([#31](https://github.com/ES2-UFPI/Ouvi.AI/issues/31)), tela do Filtro de Audição ([#35](https://github.com/ES2-UFPI/Ouvi.AI/issues/35)) e integração do filtro com a API ([#36](https://github.com/ES2-UFPI/Ouvi.AI/issues/36)). Adiantou da 2ª Iteração o player de áudio, a página do player com o botão "Ouvir" e os testes com Vitest ([#59](https://github.com/ES2-UFPI/Ouvi.AI/issues/59), [#61](https://github.com/ES2-UFPI/Ouvi.AI/issues/61), [#62](https://github.com/ES2-UFPI/Ouvi.AI/issues/62)). 5 revisões de PR. | 1 |




# 2ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 05/11/2026 |
| Data de Término | 17/11/2026 |
| Total de Pontos | 93 |
| Duração | 13 dias |
| Líder | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |

## Itens do Backlog Selecionados
As histórias US05 (Player) e US06 (Processamento de Texto), previstas para esta iteração, foram concluídas na 1ª Iteração como tarefas adiantadas. O foco da 2ª Iteração passa a ser o áudio bilíngue, que entrega o valor central do produto.

| Prioridade | Item do Backlog | Por que agora |
|:---|:---|:---|
| 1 | [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Primeira entrega do valor central: história em português com phrasal verbs em inglês, na mesma voz. |
| 2 | [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Reduz o custo de TTS e o tempo para começar a tocar: frases iguais não são geradas de novo. |
| 3 | [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | O usuário continua de onde parou e vê as histórias em andamento na tela inicial. |
| 4 | Testes e integração contínua ([US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3), [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) e [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5)) | Requisito da disciplina: testes para as funcionalidades implementadas e CI a cada PR. |

## Estimativa (Planning Poker)
Os pontos seguem a escala de Fibonacci (1, 2, 3, 5, 8, 13) e medem o esforço relativo, considerando complexidade, risco e incerteza. As tarefas da 1ª Iteração servem de referência:

| Pontos | Referência |
|:---|:---|
| 2 | [#26 Modelo User, migração e repositório](https://github.com/ES2-UFPI/Ouvi.AI/issues/26) |
| 3 | [#32 Modelo ListeningFilter com regras em JSONB](https://github.com/ES2-UFPI/Ouvi.AI/issues/32) |
| 5 | [#28 Login e refresh com JWT](https://github.com/ES2-UFPI/Ouvi.AI/issues/28) |
| 8 | Sem referência na 1ª Iteração: maior tarefa da iteração (player com playlist de áudio gerado frase a frase) |

A velocidade da 1ª Iteração foi de cerca de 80 pontos (52 planejados e 27 adiantados). Esta iteração planeja 93 pontos, dos quais 18 são de testes e integração contínua, que ficam prontas no início do sprint.

## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Finalizada |
|:---|:---|:---|:---|:---|
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Criar interface TTSProvider, FakeTTSProvider (com tons audíveis) e fábrica por configuração | [#80](https://github.com/ES2-UFPI/Ouvi.AI/issues/80) · [PR #118](https://github.com/ES2-UFPI/Ouvi.AI/pull/118) | 2 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Implementar adaptador de TTS real (Azure) com troca de idioma por SSML e prova de conceito | [#81](https://github.com/ES2-UFPI/Ouvi.AI/issues/81) · [PR #128](https://github.com/ES2-UFPI/Ouvi.AI/pull/128) | 5 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Criar AudioComposer com SwapStrategy de phrasal verbs e geração de SSML | [#82](https://github.com/ES2-UFPI/Ouvi.AI/issues/82) · [PR #123](https://github.com/ES2-UFPI/Ouvi.AI/pull/123) | 5 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Implementar a prévia do texto com as trocas (sem gerar áudio) | [#83](https://github.com/ES2-UFPI/Ouvi.AI/issues/83) · [PR #124](https://github.com/ES2-UFPI/Ouvi.AI/pull/124) | 3 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Criar modelo AudioAsset, migração e repositório | [#84](https://github.com/ES2-UFPI/Ouvi.AI/issues/84) · [PR #119](https://github.com/ES2-UFPI/Ouvi.AI/pull/119) | 2 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Implementar AudioGenerationFacade (pipeline NLP → TTS → armazenamento) | [#85](https://github.com/ES2-UFPI/Ouvi.AI/issues/85) · [PR #126](https://github.com/ES2-UFPI/Ouvi.AI/pull/126) | 5 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Implementar endpoints de geração, status e áudio por segmento | [#86](https://github.com/ES2-UFPI/Ouvi.AI/issues/86) · [PR #127](https://github.com/ES2-UFPI/Ouvi.AI/pull/127) | 5 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Tocar o áudio bilíngue no player destacando os trechos trocados | [#87](https://github.com/ES2-UFPI/Ouvi.AI/issues/87) · [PR #117](https://github.com/ES2-UFPI/Ouvi.AI/pull/117) · [PR #129](https://github.com/ES2-UFPI/Ouvi.AI/pull/129) | 8 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Escrever testes do pipeline NLP → TTS e da API de áudio | [#88](https://github.com/ES2-UFPI/Ouvi.AI/issues/88) · [PR #133](https://github.com/ES2-UFPI/Ouvi.AI/pull/133) | 3 | <ul><li>[x] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Documentar o pipeline de áudio na wiki e no README | [#89](https://github.com/ES2-UFPI/Ouvi.AI/issues/89) · [PR #134](https://github.com/ES2-UFPI/Ouvi.AI/pull/134) | 2 | <ul><li>[x] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Criar a chave de cache e a tabela AudioBlob | [#90](https://github.com/ES2-UFPI/Ouvi.AI/issues/90) · [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) | 3 | <ul><li>[x] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Reaproveitar o cache antes de chamar o TTS | [#91](https://github.com/ES2-UFPI/Ouvi.AI/issues/91) · [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) | 5 | <ul><li>[x] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Registrar e mostrar as métricas do cache | [#92](https://github.com/ES2-UFPI/Ouvi.AI/issues/92) · [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) | 3 | <ul><li>[x] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Criar o comando de limpeza do cache | [#93](https://github.com/ES2-UFPI/Ouvi.AI/issues/93) · [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) | 3 | <ul><li>[x] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Escrever os testes do cache | [#94](https://github.com/ES2-UFPI/Ouvi.AI/issues/94) · [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) | 3 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Criar o modelo PlaybackProgress, a migração e o repositório | [#95](https://github.com/ES2-UFPI/Ouvi.AI/issues/95) · [PR #122](https://github.com/ES2-UFPI/Ouvi.AI/pull/122) | 2 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Implementar os endpoints de progresso | [#96](https://github.com/ES2-UFPI/Ouvi.AI/issues/96) · [PR #125](https://github.com/ES2-UFPI/Ouvi.AI/pull/125) | 3 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Salvar a posição durante a reprodução (front) | [#97](https://github.com/ES2-UFPI/Ouvi.AI/issues/97) · [PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139) | 3 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Retomar de onde parou (front) | [#98](https://github.com/ES2-UFPI/Ouvi.AI/issues/98) · [PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139) | 3 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Criar a seção "Continuar ouvindo" na tela inicial | [#99](https://github.com/ES2-UFPI/Ouvi.AI/issues/99) · [PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139) | 5 | <ul><li>[x] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Escrever os testes do progresso | [#100](https://github.com/ES2-UFPI/Ouvi.AI/issues/100) · [PR #122](https://github.com/ES2-UFPI/Ouvi.AI/pull/122) · [PR #125](https://github.com/ES2-UFPI/Ouvi.AI/pull/125) | 2 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Configurar integração contínua com GitHub Actions (backend e frontend) | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 3 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Escrever os testes de autenticação, conta e segurança (US02) | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 3 | <ul><li>[x] </li></ul> |
| [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | Escrever os testes de filtros, histórias e saúde da API (US04) | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 3 | <ul><li>[x] </li></ul> |
| [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | Escrever os testes do front-end: login, cadastro, rota protegida, cliente de API e player | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 5 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Medir a cobertura de testes e exigir o mínimo de 80% na CI | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 2 | <ul><li>[x] </li></ul> |
| [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | Documentar o fluxo de testes, TDD e CI (README e wiki) | [PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116) | 2 | <ul><li>[x] </li></ul> |

**Pontos por membro:** Allyson 32 · Jeovando 31 · Arielly 30 · **Total 93**

## Tarefas candidatas a adiantar
Se a equipe terminasse o planejado antes do prazo, estas tarefas poderiam ser adiantadas. Elas **não** entram nos 93 pontos da iteração. **Todas foram concluídas nesta iteração** (57 pontos a mais), o que adianta as histórias US10 e US11 da próxima iteração.

| Backlog Item | Atividade | Issues | Pontos | Finalizada |
|:---|:---|:---|:---|:---|
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Estender o contrato do filtro (palavras difíceis, nível e combinações válidas) | [#101](https://github.com/ES2-UFPI/Ouvi.AI/issues/101) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 3 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Criar o detector de palavras difíceis por frequência (Strategy) | [#102](https://github.com/ES2-UFPI/Ouvi.AI/issues/102) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 5 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Criar o dicionário português de palavras difíceis e o alinhamento | [#103](https://github.com/ES2-UFPI/Ouvi.AI/issues/103) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 5 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Anotar por tipo e evitar sobreposição entre tipos | [#104](https://github.com/ES2-UFPI/Ouvi.AI/issues/104) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 3 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Compor áudio com idioma base inglês (palavras difíceis em português) | [#105](https://github.com/ES2-UFPI/Ouvi.AI/issues/105) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 5 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Escolher a voz e validar o TTS com idioma base inglês | [#106](https://github.com/ES2-UFPI/Ouvi.AI/issues/106) · [PR #138](https://github.com/ES2-UFPI/Ouvi.AI/pull/138) | 3 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Adicionar "palavras difíceis" e o nível ao Filtro de Audição (front) | [#107](https://github.com/ES2-UFPI/Ouvi.AI/issues/107) · [PR #132](https://github.com/ES2-UFPI/Ouvi.AI/pull/132) | 3 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Destacar as trocas no player com idioma base inglês (front) | [#108](https://github.com/ES2-UFPI/Ouvi.AI/issues/108) · [PR #132](https://github.com/ES2-UFPI/Ouvi.AI/pull/132) | 3 | <ul><li>[x] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Escrever os testes do detector e do compositor em inglês | [#109](https://github.com/ES2-UFPI/Ouvi.AI/issues/109) · [PR #131](https://github.com/ES2-UFPI/Ouvi.AI/pull/131) | 3 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Criar a estratégia de vocabulário avançado (português com palavras em inglês) | [#110](https://github.com/ES2-UFPI/Ouvi.AI/issues/110) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) | 5 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Criar a curva de densidade crescente e o campo de progressão no filtro | [#111](https://github.com/ES2-UFPI/Ouvi.AI/issues/111) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) | 5 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Integrar a curva ao compositor e à geração de áudio | [#112](https://github.com/ES2-UFPI/Ouvi.AI/issues/112) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) | 3 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Adicionar "vocabulário avançado" e densidade crescente ao Filtro (front) | [#113](https://github.com/ES2-UFPI/Ouvi.AI/issues/113) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) | 5 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Mostrar o indicador de densidade no player (front) | [#114](https://github.com/ES2-UFPI/Ouvi.AI/issues/114) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) | 3 | <ul><li>[x] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Escrever os testes da curva e do Cenário C | [#115](https://github.com/ES2-UFPI/Ouvi.AI/issues/115) · [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) · [PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139) | 3 | <ul><li>[x] </li></ul> |



## Testes e Integração Contínua
Os testes e a integração contínua fazem parte desta iteração (ver [Testes e Integração Contínua](Testes-e-Integracao-Continua)):
- **Integração contínua:** o workflow `ci.yml` roda no GitHub Actions a cada pull request e a cada push na `develop` e na `main`: backend (PostgreSQL, migrações e pytest) e frontend (lint, build e Vitest).
- **Cobertura:** a CI falha se a cobertura do backend ficar abaixo de 80% (medida atual: 92%).
- **Testes das funcionalidades já implementadas:** autenticação, filtros, histórias, segurança, cliente de API, telas de login e cadastro, rota protegida e player.
- **TDD nas novas funcionalidades:** cada critério de aceite das issues desta iteração começa por um teste que falha (vermelho), recebe o código mínimo para passar (verde) e termina com refatoração. Um PR só é mergeado com a CI verde.

## Riscos
| Risco | Mitigação |
|:---|:---|
| O fornecedor de TTS exige conta e chave antes da issue de adaptador real. | Criar a conta no primeiro dia. O pipeline todo roda com o provedor falso (tons audíveis), sem depender da chave. |
| Front e back divergirem nos contratos (aconteceu na 1ª Iteração). | Cada par back-front começa por um PR de contrato (schemas e rotas com dados fixos) mergeado antes do front. |
| Geração de áudio em segundo plano interrompida por reinício da API. | Recuperar frases presas em `generating` no início de cada geração. |
| Muitas tarefas em paralelo gerando conflitos. | Uma branch e um PR por issue, revisão cruzada e CI verde antes do merge. |

## Decisões que mudaram em relação ao planejamento
As decisões do pipeline de áudio (geração em segundo plano, áudio por frase, URL assinada, prévia no back-end, seleção determinística, cache global e provedor falso como padrão) estão detalhadas em [Pipeline de Áudio](Pipeline-de-Audio#decisões-que-mudaram-em-relação-ao-planejamento). Além delas:

| Decisão | Planejado | Como ficou | Motivo |
|:---|:---|:---|:---|
| Posição do progresso | Salvar e retomar a posição da reprodução | A posição é **frase + deslocamento** (`segment_position` + `offset_ms`), e não o tempo total do arquivo ([#95](https://github.com/ES2-UFPI/Ouvi.AI/issues/95)) | Cada filtro gera um áudio de duração diferente: "minuto 3" não significa a mesma coisa com outro filtro, mas "frase 12, 1,5 s depois do começo dela" vale para qualquer filtro. |
| Fornecedor de TTS | Adaptadores para Azure, OpenAI e ElevenLabs | Só o `AzureTTSAdapter` ([PR #128](https://github.com/ES2-UFPI/Ouvi.AI/pull/128)), com voz multilíngue e troca de idioma por `<lang xml:lang>` no SSML; a prova de conceito com a chave real confirmou a escolha ([#81](https://github.com/ES2-UFPI/Ouvi.AI/issues/81), resultado em [Pipeline de Áudio](Pipeline-de-Audio#prova-de-conceito-do-tts-real-81)) | O Cenário A pede a troca de idioma na mesma voz, e o `<lang>` do SSML faz isso numa única chamada. Novos fornecedores entram na fábrica com uma linha. |
| Chave do áudio gerado | Hash do texto composto + voz | O `AudioAsset` é único por frase + `rules_hash` (SHA-256 das regras do filtro) + voz ([#84](https://github.com/ES2-UFPI/Ouvi.AI/issues/84)); o arquivo em si fica no cache `AudioBlob`, pela chave do SSML ([#90](https://github.com/ES2-UFPI/Ouvi.AI/issues/90)) | O áudio depende das regras, e não do filtro: dois filtros com as mesmas regras reaproveitam o mesmo áudio. |

## Sprint Review

**Release:** [v0.2.0](https://github.com/ES2-UFPI/Ouvi.AI/releases/tag/v0.2.0) · **Quadro:** [Ouvi.AI (Projects)](https://github.com/orgs/ES2-UFPI/projects/133)

### Planejado
- 93 pontos: US07 (áudio bilíngue, Cenário A), US08 (cache de áudio), US09 (retomar a posição) e testes com integração contínua para o que já existia.
- Candidatas a adiantar, fora dos 93 pontos: US10 (Cenário B) e US11 (Cenário C).

### Implementado
- **Tudo o que foi planejado (93 pontos) e as candidatas a adiantar (57 pontos), num total de 150 pontos.** As histórias US07, US08, US09, US10 e US11 foram concluídas.
- Itens para demonstrar, do mais importante ao menos importante:
  1. **Áudio bilíngue com a mesma voz (US07):** história em português com os phrasal verbs falados em inglês, gerada pelo Azure TTS com troca de idioma no SSML, e o player destacando os trechos trocados.
  2. **Palavras difíceis com idioma base inglês (US10)** e **vocabulário avançado com densidade crescente (US11):** os três cenários do Filtro de Audição.
  3. **Continuar ouvindo (US09):** o player salva a posição sozinho e a tela inicial mostra as histórias em andamento.
  4. **Cache de áudio (US08):** frases iguais não são geradas de novo; métricas de acerto do cache e comando de limpeza.
  5. **Testes e integração contínua:** CI no GitHub Actions a cada PR, com cobertura mínima de 80% no backend.
- Além do planejado: áudio único da história inteira (barra de progresso única) e comando que pré-gera o áudio de todas as histórias em todos os cenários ([PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139)).

### Feedback do Sprint Review
- ... (preencher após a apresentação em sala)

## Avaliação do Desempenho
Cada integrante tem 1 ponto; o total da equipe é 3 pontos (3 integrantes). Todos trabalharam de forma equilibrada, por isso a pontuação é igual.

| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) | Líder do Sprint e Dono do Produto: conduziu o planejamento da iteração, as estimativas e as dailies. Integração contínua e testes das funcionalidades já implementadas ([PR #116](https://github.com/ES2-UFPI/Ouvi.AI/pull/116)). Backend: interface TTSProvider com provedor falso e fábrica ([#80](https://github.com/ES2-UFPI/Ouvi.AI/issues/80)), AudioComposer com SwapStrategy e SSML ([#82](https://github.com/ES2-UFPI/Ouvi.AI/issues/82)), prévia do texto com as trocas ([#83](https://github.com/ES2-UFPI/Ouvi.AI/issues/83)), testes do pipeline de áudio ([#88](https://github.com/ES2-UFPI/Ouvi.AI/issues/88)) e voz do TTS pelo idioma base ([#106](https://github.com/ES2-UFPI/Ouvi.AI/issues/106)). Frontend: Continuar ouvindo e retomada da posição ([#97](https://github.com/ES2-UFPI/Ouvi.AI/issues/97) a [#99](https://github.com/ES2-UFPI/Ouvi.AI/issues/99)) e áudio único da história ([PR #139](https://github.com/ES2-UFPI/Ouvi.AI/pull/139)). Documentou o pipeline de áudio na wiki ([#89](https://github.com/ES2-UFPI/Ouvi.AI/issues/89)). 8 revisões de PR. | 1 |
| [Allyson Kawã Santos da Silva](https://github.com/Devallyson) | Backend: modelo AudioAsset ([#84](https://github.com/ES2-UFPI/Ouvi.AI/issues/84)), AudioGenerationFacade ([#85](https://github.com/ES2-UFPI/Ouvi.AI/issues/85)), endpoints de geração, status e áudio por segmento ([#86](https://github.com/ES2-UFPI/Ouvi.AI/issues/86)), adaptador Azure TTS e prova de conceito ([#81](https://github.com/ES2-UFPI/Ouvi.AI/issues/81)), cache de áudio ([#90](https://github.com/ES2-UFPI/Ouvi.AI/issues/90) a [#94](https://github.com/ES2-UFPI/Ouvi.AI/issues/94)), progresso de reprodução ([#95](https://github.com/ES2-UFPI/Ouvi.AI/issues/95), [#96](https://github.com/ES2-UFPI/Ouvi.AI/issues/96), [#100](https://github.com/ES2-UFPI/Ouvi.AI/issues/100)). Adiantou as histórias US10 e US11 inteiras ([#101](https://github.com/ES2-UFPI/Ouvi.AI/issues/101) a [#115](https://github.com/ES2-UFPI/Ouvi.AI/issues/115)), com back e front. Documentou a proteção das branches e fez a release v0.2.0. 5 revisões de PR. | 1 |
| [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) | Frontend: texto da história com os trechos trocados no player ([#87](https://github.com/ES2-UFPI/Ouvi.AI/issues/87), [PR #117](https://github.com/ES2-UFPI/Ouvi.AI/pull/117)). Principal revisora da iteração: 15 revisões de PR, cobrindo o pipeline de áudio, o cache, o progresso e os cenários B e C. | 1 |

## Testes por membro
Indícios de que cada integrante escreveu testes ao desenvolver atividades desta iteração. Todos os PRs passam pela integração contínua ([GitHub Actions](https://github.com/ES2-UFPI/Ouvi.AI/actions)): backend com pytest e cobertura mínima de 80% (atual: 96%) e frontend com lint, build e Vitest. Ao fim da iteração: 1014 testes no backend e 172 no frontend.

| Membro | Issue | Testes escritos | PR |
|:---|:---|:---|:---|
| [Allyson Kawã Santos da Silva](https://github.com/Devallyson) | [#94](https://github.com/ES2-UFPI/Ouvi.AI/issues/94) Escrever os testes do cache | [`test_audio_cache.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_cache.py), [`test_audio_cache_commands.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_cache_commands.py), [`test_audio_cache_generation.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_cache_generation.py) | [PR #130](https://github.com/ES2-UFPI/Ouvi.AI/pull/130) |
| [Allyson Kawã Santos da Silva](https://github.com/Devallyson) | [#115](https://github.com/ES2-UFPI/Ouvi.AI/issues/115) Escrever os testes da curva e do Cenário C | [`test_density_curve.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_density_curve.py), [`test_scenario_c.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_scenario_c.py) | [PR #136](https://github.com/ES2-UFPI/Ouvi.AI/pull/136) |
| [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) | [#88](https://github.com/ES2-UFPI/Ouvi.AI/issues/88) Escrever testes do pipeline NLP → TTS e da API de áudio | [`test_audio_pipeline.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_pipeline.py), [`test_audio_assets.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_assets.py) | [PR #133](https://github.com/ES2-UFPI/Ouvi.AI/pull/133) |
| [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) | [#106](https://github.com/ES2-UFPI/Ouvi.AI/issues/106) Escolher a voz e validar o TTS com idioma base inglês | [`test_audio_voices.py`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/backend/tests/test_audio_voices.py) | [PR #138](https://github.com/ES2-UFPI/Ouvi.AI/pull/138) |
| [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) | [#87](https://github.com/ES2-UFPI/Ouvi.AI/issues/87) Tocar o áudio bilíngue no player destacando os trechos trocados | [`buildParts.test.ts`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/frontend/src/features/player/buildParts.test.ts), [`swaps.test.ts`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/frontend/src/features/player/swaps.test.ts), [`BilingualText.test.tsx`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/frontend/src/features/player/components/BilingualText.test.tsx) | [PR #117](https://github.com/ES2-UFPI/Ouvi.AI/pull/117) |
