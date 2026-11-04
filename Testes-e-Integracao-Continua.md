Como o **Ouvi.AI** é testado e como a integração contínua (CI) protege a `develop` e a `main`. Os comandos completos estão no [README do repositório](https://github.com/ES2-UFPI/Ouvi.AI#testes-e-integração-contínua).

# Atalhos
- [Integração contínua](#integração-contínua)
- [Testes do backend](#testes-do-backend)
- [Testes do frontend](#testes-do-frontend)
- [TDD](#tdd-como-escrevemos-código-novo)
- [Regras da equipe](#regras-da-equipe)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | --- |
| 03/11/2026 | 0.1 | Testes, TDD e integração contínua (2ª Iteração) | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |
| 04/11/2026 | 0.2 | Números medidos na CI (cobertura e testes) e requisito de versão do Node | [Jeovando da Silva Reis Junior](https://github.com/JeovandoJr) |

# Integração contínua
O workflow [`ci.yml`](https://github.com/ES2-UFPI/Ouvi.AI/blob/develop/.github/workflows/ci.yml) roda no GitHub Actions **a cada pull request e a cada push na `develop` e na `main`**. Um push novo no mesmo PR cancela a execução anterior.

| Job | Etapas | Quando falha |
|:---|:---|:---|
| **Backend** | PostgreSQL 16 de serviço → instalar dependências (inclui o modelo do spaCy) → `alembic upgrade head` → `pytest` com cobertura | Teste quebrado, banco indisponível ou cobertura abaixo de **80%** |
| **Frontend** | `npm ci` → `npm run lint` → `npm run build` (tipos + empacotamento) → `npm run test:run` | Erro de lint, erro de tipos, build quebrado ou teste quebrado |

Pontos importantes:
- **Banco de verdade:** os testes usam o mesmo PostgreSQL 16 do `docker-compose`, porque o projeto usa colunas `JSONB`, que o SQLite não tem.
- **Teste de banco nunca é pulado na CI:** localmente, sem banco, o teste é pulado; na CI ele **falha**, senão a suíte ficaria verde sem testar nada.
- **Sem rede e sem custo:** nenhum teste chama o TTS pago nem precisa de chave de API. O MinIO não existe na CI, então a parte do armazenamento que depende dele é pulada, e o restante usa a `InMemoryStorage`.
- **Relatório de cobertura:** cada execução guarda o `coverage.xml` como artefato.

# Testes do backend
Ferramentas: `pytest`, `pytest-cov` e o `TestClient` do FastAPI. Cada teste roda numa **transação que é desfeita no final**, então não suja o banco de desenvolvimento.

| Arquivo | Testes | O que cobre |
|:---|:---|:---|
| `test_auth_api.py` | 31 | US02: cadastro, login, renovação do token e rotas protegidas |
| `test_security.py` | 13 | Hash argon2, JWT (tipos, expiração, assinatura, algoritmo `none`) e configurações |
| `test_filters_api.py` | 31 | US04: CRUD de `/filters`, validação das regras e posse por usuário |
| `test_stories_api.py` | 6 | Lista de histórias, `/health`, Swagger e OpenAPI |
| `test_story_segments.py` | 9 | `GET /stories/{id}/segments`: ordem, filtros, erros e número de consultas |
| `test_phrasal_verb_detector.py` | 22 | Detector de phrasal verbs, com precisão e recall em corpus de 45 frases |
| `test_alignment.py` | 20 | Alinhamento português/inglês |
| `test_annotator.py` | 19 | Anotação das histórias: idempotência, atomicidade e `--dry-run` |
| `test_seed_integrity.py` | 21 | Textos das três histórias e cadastro (seed) |
| `test_storage.py` | 37 | `ObjectStorage` (memória e S3) |
| `test_audio_signing.py`, `test_audio_ranges.py`, `test_audio_stream.py` | 54 | URL assinada, HTTP Range e streaming de áudio |

**Total: 263 testes coletados.** Na máquina do desenvolvedor, com o MinIO no ar, 261 passam (mais 1 pulado e 1 falha esperada documentada do detector), com **cobertura de 92%**. Na CI, que não tem MinIO, 244 passam e 18 são pulados, com cobertura de **90,7%** (mínimo exigido: 80%).

Duas fixtures ajudam a escrever testes de API (em `tests/conftest.py`):
- `api`: cliente HTTP da API inteira, com a autenticação **real**.
- `make_user`: cria um usuário pela própria API e devolve os dados e os headers com o token.

# Testes do frontend
Ferramentas: Vitest, Testing Library e `user-event`, em ambiente `jsdom`. Nenhum teste faz chamada de rede: o cliente HTTP é simulado.

| Arquivo | Testes | O que cobre |
|:---|:---|:---|
| `features/auth/store.test.ts` | 5 | Guardar, apagar e persistir os tokens |
| `shared/api/client.test.ts` | 8 | Envio do token, renovação automática no `401` e encerramento da sessão |
| `features/auth/components/LoginForm.test.tsx` | 6 | Tela de login: sucesso, redirecionamento e mensagens de erro |
| `features/auth/components/RegisterForm.test.tsx` | 7 | Tela de cadastro: sucesso, `409`, `422` e erro genérico |
| `shared/components/ProtectedRoute.test.tsx` | 3 | Rota protegida, com e sem sessão |
| `features/filters/components/AudioFilterPanel.test.tsx` | 7 | Filtro de Audição: validação, criação, atualização e botão Ouvir |
| `features/player/components/AudioPlayer.test.tsx` | 8 | Controles, velocidades, carregamento, erro e acessibilidade |
| `features/player/components/PlayerPage.test.tsx` | 8 | Página do player: carregamento, sucesso, erro e resumo do filtro |
| `features/player/formatTime.test.ts` | 4 | Formatação do tempo |

**Total: 56 testes.** O Vitest 5 exige **Node 22.12 ou mais novo**: a CI usa o Node 24 (com o Node 20 os testes nem iniciam).

# TDD: como escrevemos código novo
Funcionalidade nova entra **pelo teste**, na ordem vermelho, verde e refatorar:

1. **Vermelho:** escrever o teste do critério de aceite da issue e rodar: ele deve **falhar**.
2. **Verde:** escrever o mínimo de código para o teste passar.
3. **Refatorar:** limpar o código com a suíte verde e só então abrir o PR.

Boas práticas:
- Cada critério de aceite da issue vira pelo menos um teste, e o nome do teste diz o que ele garante.
- Testar também o erro (`401`, `404`, `409`, `422`), e não só o caminho feliz.
- Nada de rede, de chave de API paga nem de MinIO: usar o `FakeTTSProvider` e a `InMemoryStorage`.
- **Duvidar do teste:** estragar o código de propósito (por exemplo, trocar um `409` por `400`) e conferir que o teste falha. Foi assim que os testes de autenticação, de filtros e do front desta iteração foram validados.

# Regras da equipe
- **Um PR só é mergeado com a CI verde** (aba *Checks* do PR).
- Antes de abrir o PR, rodar localmente os testes do que foi alterado.
- Se a cobertura cair do mínimo, escrever o teste que falta, sem esconder o código da conta.
- Cada issue entrega o código **e** os testes dos seus critérios de aceite.
