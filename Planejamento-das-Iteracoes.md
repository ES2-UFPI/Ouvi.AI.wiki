Planejamento das iterações do **Ouvi.AI**. Sprints de duas semanas (o 1º começa em 15/10/2026); estimativas em pontos com Planning Poker (escala de Fibonacci: 1, 2, 3, 5, 8, 13). As issues dos sprints futuros são abertas no Sprint Planning de cada sprint.

# Atalhos
- [1ª Iteração](#1ª-iteração) (15/10 a 27/10)
- [2ª Iteração](#2ª-iteração) (28/10 a 10/11)
- [3ª Iteração](#3ª-iteração) (11/11 a 24/11)
- [4ª Iteração](#4ª-iteração) (25/11 a 08/12)
- [Backlog remanescente](#backlog-remanescente)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | --- |
| 15/10/2026 | 0.1 | Sprint 1: Planejamento | [Allyson Kawã](https://github.com/Devallyson) |
| 15/10/2026 | 0.2 | Planejamento das iterações 2, 3 e 4 | [Allyson Kawã](https://github.com/Devallyson) |
| 20/10/2026 | 0.3 | Sprint 1: atualiza tarefas finalizadas | [Allyson Kawã](https://github.com/Devallyson) |
| 27/10/2026 | 0.4 | Sprint 1: atualiza tarefas finalizadas (#26 a #36) e registra as tarefas adiantadas da 2ª Iteração (#58 a #67) | [Allyson Kawã](https://github.com/Devallyson) |
| 28/10/2026 | 0.5 | Sprint 1: avaliação da equipe | [Allyson Kawã](https://github.com/Devallyson) |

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

## Sprint Review

### Planejado

- ...

### Implementado

- ...

## Sprint Retrospective

### Problemas

- ...

### Ações

- ...

***

# 2ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 28/10/2026 |
| Data de Término | 10/11/2026 |
| Total de Pontos | 45 |
| Duração | 14 dias |
| Líder | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |

## Itens do Backlog Selecionados
| Prioridade | Item do Backlog | Por que agora |
|:---|:---|:---|
| 1 | [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Sem player o usuário não ouve nada. |
| 2 | [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Identifica no texto os trechos que o filtro vai trocar. |
| 3 | [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Primeira entrega do valor central: história em português com phrasal verbs em inglês, na mesma voz. |

## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---|:---|:---|
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Endpoint de streaming do áudio da história (suporte a Range) | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Criar player com play/pausa, avanço/retorno de 15 s e velocidade | a abrir | 5 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US05 - Player](https://github.com/ES2-UFPI/Ouvi.AI/issues/6) | Ligar o botão "Ouvir" do filtro ao player | a abrir | 2 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Criar modelos Story/Segment e seed de histórias de domínio público | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Implementar detector de phrasal verbs (spaCy) como Strategy | a abrir | 5 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US06 - Processamento de Texto](https://github.com/ES2-UFPI/Ouvi.AI/issues/7) | Endpoint que retorna os trechos candidatos de uma história | a abrir | 3 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Integrar provedor de TTS multilíngue via Adapter (voz única) | a abrir | 8 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Montar segmentos/SSML com troca de idioma conforme o filtro | a abrir | 5 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Gravar o áudio gerado no MinIO e devolver a URL | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Tocar o áudio bilíngue no player destacando os trechos trocados | a abrir | 5 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US07 - Áudio Bilíngue (Cenário A)](https://github.com/ES2-UFPI/Ouvi.AI/issues/8) | Testes do pipeline NLP → TTS | a abrir | 3 | [Arielly](https://github.com/AriellyCris) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |

**Pontos por membro:** Allyson 16 · Jeovando 14 · Arielly 15 · **Total 45**

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| Allyson | ... | ... |
| Jeovando | ... | ... |
| Arielly | ... | ... |

## Sprint Review

### Planejado

- ...

### Implementado

- ...

## Sprint Retrospective

### Problemas

- ...

### Ações

- ...

***

# 3ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 11/11/2026 |
| Data de Término | 24/11/2026 |
| Total de Pontos | 42 |
| Duração | 14 dias |
| Líder | [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) |

## Itens do Backlog Selecionados
| Prioridade | Item do Backlog | Por que agora |
|:---|:---|:---|
| 1 | [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Reduz o custo de TTS e o tempo para começar a tocar. |
| 2 | [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | O usuário continua de onde parou. |
| 3 | [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Novo modo: áudio em inglês com palavras difíceis em português. |
| 4 | [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Novo modo: vocabulário avançado em densidade crescente. |
| 5 | [US12 - Filtro de Audição - Perfis](https://github.com/ES2-UFPI/Ouvi.AI/issues/13) | Reaproveitar filtros sem configurar de novo. |

## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---|:---|:---|
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Calcular hash (texto + voz + idioma) e criar tabela AudioCache | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US08 - Áudio Bilíngue - Cache](https://github.com/ES2-UFPI/Ouvi.AI/issues/9) | Reaproveitar segmentos em cache antes de chamar o TTS | a abrir | 5 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Modelo PlaybackProgress e rotas GET/PUT /progress | a abrir | 3 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US09 - Player - Retomar posição](https://github.com/ES2-UFPI/Ouvi.AI/issues/10) | Salvar a posição periodicamente e retomar no player | a abrir | 3 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Detector de palavras difíceis (frequência/CEFR) como nova Strategy | a abrir | 5 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Suporte a idioma base inglês com trechos em português no TTS | a abrir | 3 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US10 - Áudio Bilíngue (Cenário B)](https://github.com/ES2-UFPI/Ouvi.AI/issues/11) | Adicionar "palavras difíceis" na tela do filtro | a abrir | 2 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Detector de vocabulário avançado com densidade crescente | a abrir | 5 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US11 - Áudio Bilíngue (Cenário C)](https://github.com/ES2-UFPI/Ouvi.AI/issues/12) | Adicionar "vocabulário avançado" e densidade crescente na tela do filtro | a abrir | 3 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US12 - Filtro de Audição - Perfis](https://github.com/ES2-UFPI/Ouvi.AI/issues/13) | Nomear e listar perfis salvos em /filters | a abrir | 2 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US12 - Filtro de Audição - Perfis](https://github.com/ES2-UFPI/Ouvi.AI/issues/13) | Tela de perfis: salvar, aplicar, renomear e excluir | a abrir | 5 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US12 - Filtro de Audição - Perfis](https://github.com/ES2-UFPI/Ouvi.AI/issues/13) | Testes de integração de cache, progresso e perfis | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |

**Pontos por membro:** Allyson 16 · Jeovando 13 · Arielly 13 · **Total 42**

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| Allyson | ... | ... |
| Jeovando | ... | ... |
| Arielly | ... | ... |

## Sprint Review

### Planejado

- ...

### Implementado

- ...

## Sprint Retrospective

### Problemas

- ...

### Ações

- ...

***

# 4ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 25/11/2026 |
| Data de Término | 08/12/2026 |
| Total de Pontos | 34 |
| Duração | 14 dias |
| Líder | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |

## Itens do Backlog Selecionados
| Prioridade | Item do Backlog | Por que agora |
|:---|:---|:---|
| 1 | [US13 - Aprendizado - Nivelamento](https://github.com/ES2-UFPI/Ouvi.AI/issues/14) | Define o nível do usuário para recomendar histórias e filtros. |
| 2 | [US14 - Aprendizado - Quiz](https://github.com/ES2-UFPI/Ouvi.AI/issues/15) | Fixa o vocabulário ouvido na história. |
| 3 | [US15 - Progresso - Dashboard](https://github.com/ES2-UFPI/Ouvi.AI/issues/16) | Mostra a evolução do usuário. |

## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---|:---|:---|
| [US13 - Aprendizado - Nivelamento](https://github.com/ES2-UFPI/Ouvi.AI/issues/14) | Banco de questões e modelo LevelTest | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US13 - Aprendizado - Nivelamento](https://github.com/ES2-UFPI/Ouvi.AI/issues/14) | Endpoint de aplicação, correção e cálculo do nível | a abrir | 5 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US13 - Aprendizado - Nivelamento](https://github.com/ES2-UFPI/Ouvi.AI/issues/14) | Tela do teste de nivelamento e do resultado | a abrir | 5 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US14 - Aprendizado - Quiz](https://github.com/ES2-UFPI/Ouvi.AI/issues/15) | Gerar questões a partir dos trechos trocados (LLM via Adapter) | a abrir | 5 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US14 - Aprendizado - Quiz](https://github.com/ES2-UFPI/Ouvi.AI/issues/15) | Endpoint de respostas e pontuação do quiz | a abrir | 3 | [Allyson](https://github.com/Devallyson) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US14 - Aprendizado - Quiz](https://github.com/ES2-UFPI/Ouvi.AI/issues/15) | Tela do quiz ao final da história | a abrir | 5 | [Arielly](https://github.com/AriellyCris) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |
| [US15 - Progresso - Dashboard](https://github.com/ES2-UFPI/Ouvi.AI/issues/16) | Endpoint de estatísticas (histórias ouvidas, acertos, nível) | a abrir | 3 | [Jeovando](https://github.com/JeovandoJr) ([Backend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Abackend)) | <ul><li>[ ] </li></ul> |
| [US15 - Progresso - Dashboard](https://github.com/ES2-UFPI/Ouvi.AI/issues/16) | Tela de dashboard com progresso e histórico | a abrir | 5 | [Allyson](https://github.com/Devallyson) ([Frontend](https://github.com/ES2-UFPI/Ouvi.AI/issues?q=is%3Aissue+label%3Afrontend)) | <ul><li>[ ] </li></ul> |

**Pontos por membro:** Allyson 13 · Jeovando 11 · Arielly 10 · **Total 34**

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| Allyson | ... | ... |
| Jeovando | ... | ... |
| Arielly | ... | ... |

## Sprint Review

### Planejado

- ...

### Implementado

- ...

## Sprint Retrospective

### Problemas

- ...

### Ações

- ...

***

# Backlog remanescente
Itens ainda não alocados, a priorizar nos próximos Sprint Plannings.

| Item do Backlog | Descrição |
|:---|:---|
| [US16 - Aprendizado - Desafios](https://github.com/ES2-UFPI/Ouvi.AI/issues/17) | Desafios com metas de vocabulário e dias seguidos |
| [US17 - Catálogo - Importação](https://github.com/ES2-UFPI/Ouvi.AI/issues/18) | Importar histórias a partir de texto ou artigo |
