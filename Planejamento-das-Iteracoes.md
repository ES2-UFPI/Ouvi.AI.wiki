# Atalhos
- [1ª Iteração](#1ª-iteração)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | --- |
| 15/10/2026 | 0.1 | Sprint 1: Planejamento | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |

***

# 1ª Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 13/10/2026 |
| Data de Término | 27/10/2026 |
| Total de Pontos | 52 |
| Duração | 14 dias |
| Líder | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |

## Papéis
| Papel | Nome |
|:---|:---|
| Líder do Sprint, Desenvolvedor e Revisor | [Allyson Kawã Santos da Silva](https://github.com/Devallyson) |
| Desenvolvedor e Revisor | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |
| Desenvolvedor e Revisor | [Arielly Cristiny Rodrigues dos Santos](https://github.com/AriellyCris) |

## Itens do Backlog Selecionados
Selecionados por ordem de prioridade para o usuário: sem ambiente não há desenvolvimento (US01), sem conta o usuário não salva seus filtros (US02) e o Filtro de Audição é o diferencial do produto (US04).

| Prioridade | Item do Backlog | Pontos |
|:---|:---|:---|
| 1 | [US01 - Infraestrutura](https://github.com/ES2-UFPI/Ouvi.AI/issues/3) | 14 |
| 2 | [US02 - Conta e Acesso](https://github.com/ES2-UFPI/Ouvi.AI/issues/4) | 20 |
| 3 | [US04 - Filtro de Audição](https://github.com/ES2-UFPI/Ouvi.AI/issues/5) | 18 |

## História Planejada do Sprint
Estimativas feitas com Planning Poker (escala de Fibonacci: 1, 2, 3, 5, 8, 13).

| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---|:---|:---|
| US01 - Infraestrutura | Criar Dockerfile da API | [#19](https://github.com/ES2-UFPI/Ouvi.AI/issues/19) | 2 | [Jeovando](https://github.com/JeovandoJr) (Infra) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Criar docker-compose com API, PostgreSQL e MinIO | [#20](https://github.com/ES2-UFPI/Ouvi.AI/issues/20) | 3 | [Jeovando](https://github.com/JeovandoJr) (Infra) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Criar .env.example e incluir .env no .gitignore | [#21](https://github.com/ES2-UFPI/Ouvi.AI/issues/21) | 1 | [Jeovando](https://github.com/JeovandoJr) (Infra) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Criar esqueleto FastAPI com módulos e rota /health | [#22](https://github.com/ES2-UFPI/Ouvi.AI/issues/22) | 2 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Configurar SQLAlchemy, Alembic e Settings | [#23](https://github.com/ES2-UFPI/Ouvi.AI/issues/23) | 3 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Criar projeto Vite + React + TypeScript + Tailwind | [#24](https://github.com/ES2-UFPI/Ouvi.AI/issues/24) | 2 | [Arielly](https://github.com/AriellyCris) (Frontend) | <ul><li>[ ] </li></ul> |
| US01 - Infraestrutura | Escrever README de execução local | [#25](https://github.com/ES2-UFPI/Ouvi.AI/issues/25) | 1 | [Jeovando](https://github.com/JeovandoJr) (Docs) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Criar modelo User, migração e UserRepository | [#26](https://github.com/ES2-UFPI/Ouvi.AI/issues/26) | 2 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Implementar POST /auth/register com hash argon2 | [#27](https://github.com/ES2-UFPI/Ouvi.AI/issues/27) | 3 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Implementar POST /auth/login e /auth/refresh com JWT | [#28](https://github.com/ES2-UFPI/Ouvi.AI/issues/28) | 5 | [Jeovando](https://github.com/JeovandoJr) (Backend) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Criar dependência get_current_user | [#29](https://github.com/ES2-UFPI/Ouvi.AI/issues/29) | 2 | [Jeovando](https://github.com/JeovandoJr) (Backend) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Criar telas de login e cadastro | [#30](https://github.com/ES2-UFPI/Ouvi.AI/issues/30) | 5 | [Arielly](https://github.com/AriellyCris) (Frontend) | <ul><li>[ ] </li></ul> |
| US02 - Conta e Acesso | Guardar o token e criar rota protegida com redirecionamento | [#31](https://github.com/ES2-UFPI/Ouvi.AI/issues/31) | 3 | [Arielly](https://github.com/AriellyCris) (Frontend) | <ul><li>[ ] </li></ul> |
| US04 - Filtro de Audição | Criar modelo ListeningFilter com regras em JSONB e migração | [#32](https://github.com/ES2-UFPI/Ouvi.AI/issues/32) | 3 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US04 - Filtro de Audição | Implementar CRUD de filtros em /filters | [#33](https://github.com/ES2-UFPI/Ouvi.AI/issues/33) | 5 | [Allyson](https://github.com/Devallyson) (Backend) | <ul><li>[ ] </li></ul> |
| US04 - Filtro de Audição | Implementar GET /stories com lista simples de histórias | [#34](https://github.com/ES2-UFPI/Ouvi.AI/issues/34) | 2 | [Jeovando](https://github.com/JeovandoJr) (Backend) | <ul><li>[ ] </li></ul> |
| US04 - Filtro de Audição | Criar tela do Filtro de Audição | [#35](https://github.com/ES2-UFPI/Ouvi.AI/issues/35) | 5 | [Arielly](https://github.com/AriellyCris) (Frontend) | <ul><li>[ ] </li></ul> |
| US04 - Filtro de Audição | Salvar e carregar o filtro pela API | [#36](https://github.com/ES2-UFPI/Ouvi.AI/issues/36) | 3 | [Arielly](https://github.com/AriellyCris) (Frontend) | <ul><li>[ ] </li></ul> |

**Pontos por membro:** Allyson 18 · Jeovando 16 · Arielly 18 · **Total 52**

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| ... | ... | ... |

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
