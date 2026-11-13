# Detalhamento dos Módulos

## 1. Funcionalidades por módulo

| Módulo | Funcionalidades | Principais classes |
|---|---|---|
| **auth** | Registrar, autenticar, renovar token, encerrar sessão | `AuthRouter`, `AuthService`, `TokenService`, `PasswordHasher` |
| **users** | Perfil, idioma nativo e idioma-alvo, nível atual (A1–C2) | `UserService`, `UserRepository`, `User` |
| **catalog** | Listar e buscar histórias, detalhar capítulos, expor segmentos anotados, importar e anotar histórias (NLP) | `StoryService`, `StoryRepository`, `Story`, `Segment`, `TextAnnotator` |
| **filters** | Criar, salvar e reutilizar perfis de Filtro de Audição; validar regras | `FilterService`, `ListeningFilter`, `FilterRule` |
| **audio** | Compor frases mistas, sintetizar, cachear, armazenar e servir o áudio; informar status | `AudioGenerationFacade`, `AudioComposer`, `SwapStrategy` (e variantes), `TTSProvider` (e adaptadores) |
| **player** (módulo `progress` no código) | Salvar e retomar posição, listar as histórias em andamento ("Continuar ouvindo") | `ProgressService`, `PlaybackProgressRepository`, `PlaybackProgress` |
| **assessments** | Teste de nivelamento, quizzes por história, desafios, cálculo e atualização de nível | `PlacementService`, `QuizService`, `LevelCalculator`, `Challenge` |
| **integrations** | Adaptadores de TTS, LLM, NLP e storage | `TTSProvider`, `LLMProvider`, `ObjectStorage` |

## 2. Modelo de dados (relacional)

![Modelo de dados](diagramas/03-modelo-er.png)

### 2.1 Modelos implementados na 2ª Iteração

O diagrama acima é o da arquitetura planejada. O `AudioBlob` (cache) e os endpoints de áudio estão em [Pipeline de Áudio](Pipeline-de-Audio). Abaixo estão as tabelas como foram implementadas (SQLAlchemy + Alembic). Os campos `kind` e `status` são texto com `CHECK`, e não enum do banco, para que um novo valor entre sem migração de tipo.

#### `Story` e `Segment` (módulo `stories`, [#63](https://github.com/ES2-UFPI/Ouvi.AI/issues/63))

| Tabela | Campo | Tipo | Observação |
|:---|:---|:---|:---|
| `stories` | `id` | inteiro | chave primária |
| | `title` | texto (200) | |
| | `description` | texto | opcional |
| | `language` | texto (2) | idioma original do texto: `en` ou `pt` (padrão `en`) |
| | `created_at` | data e hora | |
| `segments` | `id` | inteiro | chave primária |
| | `story_id` | inteiro | FK para `stories`, `ON DELETE CASCADE` |
| | `position` | inteiro | ordem da frase na história, começando em 0 |
| | `text_en` / `text_pt` | texto | a frase nos dois idiomas (um é a tradução do outro) |

Restrições: `ck_stories_language` (`language IN ('en', 'pt')`), `uq_segments_story_position` (duas frases não ocupam a mesma posição na mesma história) e `ck_segments_position` (`position >= 0`). O texto da história é a junção dos segmentos, em ordem.

#### `Annotation` (módulo `stories`, [#63](https://github.com/ES2-UFPI/Ouvi.AI/issues/63) e [#66](https://github.com/ES2-UFPI/Ouvi.AI/issues/66))

Trecho de uma frase candidato à troca de idioma, localizado no texto em inglês e no texto em português.

| Campo | Tipo | Observação |
|:---|:---|:---|
| `id` | inteiro | chave primária |
| `segment_id` | inteiro | FK para `segments`, `ON DELETE CASCADE` |
| `kind` | texto (30) | tipo do trecho; hoje só `phrasal_verb` |
| `lemma` | texto (100) | forma de dicionário, ex.: `turn off` |
| `en_start`, `en_end` | inteiro | posição em caracteres no `text_en`, com fim exclusivo (`text_en[en_start:en_end] == en_text`) |
| `en_text` | texto (200) | trecho exato em inglês, ex.: `turned the light off` |
| `pt_start`, `pt_end`, `pt_text` | inteiro, inteiro, texto (200) | equivalente no `text_pt`; nulos quando o trecho ainda não foi alinhado |
| `extra` | JSONB | dados extras do detector, ex.: `{"separable": true}` |

Restrições: `ck_annotations_en_span` (`en_start >= 0 AND en_end > en_start`), `ck_annotations_pt_span` (os três campos `pt_*` são preenchidos juntos ou ficam todos nulos, e o intervalo é válido) e o índice `ix_annotations_segment_kind` (`segment_id`, `kind`). Só os trechos alinhados (com `pt_*`) podem ser trocados.

#### `AudioAsset` (módulo `audio`, [#84](https://github.com/ES2-UFPI/Ouvi.AI/issues/84))

O áudio de **uma frase**, composto por um conjunto de regras de filtro e falado por uma voz. O áudio depende das **regras** do filtro (pelo `rules_hash`), e não do filtro em si: dois filtros com as mesmas regras usam o mesmo áudio. O arquivo fica no armazenamento de objetos (MinIO); a tabela guarda só a chave dele.

| Campo | Tipo | Observação |
|:---|:---|:---|
| `id` | inteiro | chave primária |
| `story_id` | inteiro | FK para `stories`, `ON DELETE CASCADE` |
| `segment_id` | inteiro | FK para `segments`, `ON DELETE CASCADE` |
| `rules_hash` | texto (64) | SHA-256 em hexadecimal das regras do filtro serializadas em JSON canônico (chaves ordenadas) |
| `voice_id` | texto (100) | voz usada na síntese |
| `status` | texto (20) | `pending`, `generating`, `ready` ou `failed` (padrão `pending`) |
| `storage_key` | texto (500) | chave do arquivo no armazenamento; preenchida quando fica pronto |
| `format` | texto (10) | `wav` ou `mp3` |
| `duration_ms` | inteiro | duração do áudio |
| `error` | texto | último erro (só a mensagem do `TTSError`, que nunca traz a chave do fornecedor) |
| `attempts` | inteiro | quantas vezes a geração começou |
| `created_at`, `updated_at` | data e hora | `updated_at` muda a cada transição de estado |

Restrições:
- `uq_audio_assets_segment_rules_voice`: uma frase tem um único áudio por regras e voz (também é a busca do `get_or_create`).
- `ix_audio_assets_story_rules_voice`: índice para o status da história inteira.
- `ck_audio_assets_status`: só os quatro estados.
- `ck_audio_assets_ready_has_file`: um áudio `ready` precisa de `storage_key`, `format` e `duration_ms`.
- `ck_audio_assets_duration` (`duration_ms` nulo ou `>= 0`) e `ck_audio_assets_attempts` (`attempts >= 0`).

Transições feitas pelo `AudioAssetRepository`: `pending/failed → generating` (soma uma tentativa), `generating → ready`, `generating → failed`, `generating/failed → pending`. O `reset_stale()` devolve para `pending` as frases presas em `generating` (a API reiniciou no meio da geração). A chave do arquivo segue o formato `stories/{story_id}/audio/{rules_hash}/{voice_id}/{segment_id}.{formato}`.

#### `PlaybackProgress` (módulo `progress`, [#95](https://github.com/ES2-UFPI/Ouvi.AI/issues/95))

Onde o usuário parou numa história: **a frase e o ponto dentro dela**, e não os segundos do arquivo inteiro. Cada filtro gera um áudio de duração diferente, então "minuto 3" não significa a mesma coisa com outro filtro; já "frase 12, 1,5 s depois do começo dela" vale para qualquer filtro.

| Campo | Tipo | Observação |
|:---|:---|:---|
| `id` | inteiro | chave primária |
| `user_id` | inteiro | FK para `users`, `ON DELETE CASCADE` |
| `story_id` | inteiro | FK para `stories`, `ON DELETE CASCADE` |
| `filter_id` | inteiro | FK para `listening_filters`, `ON DELETE SET NULL` (apagar o filtro mantém o progresso); opcional |
| `segment_position` | inteiro | a frase em que parou (mesma numeração de `Segment.position`) |
| `offset_ms` | inteiro | milissegundos depois do começo da frase |
| `completed` | booleano | chegou ao fim da história (padrão `false`) |
| `client_time` | data e hora | quando o front gravou (relógio do navegador) |
| `created_at`, `updated_at` | data e hora | |

Restrições: `uq_playback_progress_user_story` (um único progresso por usuário e história: gravar de novo atualiza o mesmo registro), `ck_playback_progress_segment_position` e `ck_playback_progress_offset` (valores `>= 0`) e o índice `ix_playback_progress_user_client_time`, que ordena o "Continuar ouvindo". Uma gravação com `client_time` mais antigo que o salvo não sobrescreve a mais nova.

## 3. Módulo `audio` (crítico): diagrama de classes

É o módulo que concretiza a proposta. Os **padrões de projeto** estão marcados nas notas.

```mermaid
classDiagram
    direction LR

    class AudioRouter {
        +request_audio(story_id, filter_id)
        +get_status(story_id)
        +get_segment_audio(segment_id)
    }

    class AudioGenerationFacade {
        -composer: AudioComposer
        -tts: TTSProvider
        -storage: ObjectStorage
        -assets: AudioAssetRepository
        +generate(story_id, rules, user_id) GenerationResult
        +get_segment_audio(segment_id, filter_id) AudioAsset
    }

    class AudioComposer {
        -factory: SwapStrategyFactory
        +compose(segment, filter) ComposedText
    }

    class SwapStrategy {
        <<interface>>
        +select(annotations, rule) list~Annotation~
    }
    class PhrasalVerbStrategy
    class HardWordStrategy
    class AdvancedVocabStrategy

    class SwapStrategyFactory {
        +create(kind: str) SwapStrategy
    }

    class TTSProvider {
        <<interface>>
        +synthesize(ssml_or_text, voice_id) bytes
        +supports_inline_language() bool
    }
    class AzureTTSAdapter
    class OpenAITTSAdapter
    class ElevenLabsAdapter
    class FakeTTSProvider

    class ObjectStorage {
        <<interface>>
        +put(key, data) url
        +signed_url(key) url
    }
    class S3Storage

    class AudioAssetRepository {
        +find_by_cache_key(key) AudioAsset
        +save(asset)
    }

    class Settings {
        <<Singleton>>
        +get_settings() Settings
    }

    AudioRouter --> AudioGenerationFacade
    AudioGenerationFacade --> AudioComposer
    AudioGenerationFacade --> TTSProvider
    AudioGenerationFacade --> ObjectStorage
    AudioGenerationFacade --> AudioAssetRepository
    AudioComposer --> SwapStrategyFactory
    SwapStrategyFactory ..> SwapStrategy : cria
    SwapStrategy <|.. PhrasalVerbStrategy
    SwapStrategy <|.. HardWordStrategy
    SwapStrategy <|.. AdvancedVocabStrategy
    TTSProvider <|.. AzureTTSAdapter
    TTSProvider <|.. OpenAITTSAdapter
    TTSProvider <|.. ElevenLabsAdapter
    TTSProvider <|.. FakeTTSProvider
    ObjectStorage <|.. S3Storage
    AudioGenerationFacade ..> Settings

    note for AudioGenerationFacade "PADRÃO FACADE: um único método generate() esconde NLP, composição, TTS, upload e persistência. O Router não conhece nenhuma etapa."
    note for SwapStrategy "PADRÃO STRATEGY: cada tipo de filtro (Cenários A, B e C) é uma estratégia intercambiável de seleção de trechos."
    note for SwapStrategyFactory "PADRÃO FACTORY METHOD: escolhe a estratégia a partir da regra do filtro."
    note for TTSProvider "PADRÃO ADAPTER: cada fornecedor com API própria é adaptado à interface única TTSProvider. FakeTTSProvider serve aos testes."
    note for Settings "PADRÃO SINGLETON: configuração única por processo (Pydantic Settings + lru_cache)."
```

### Mapeamento dos cenários da proposta para estratégias

| Cenário | Idioma base | Troca para | Estratégia |
|---|---|---|---|
| A | Português | Phrasal verbs em inglês | `PhrasalVerbStrategy` |
| B | Inglês | Palavras difíceis em português | `HardWordStrategy` (filtra por nível acima do nível do usuário) |
| C | Português | Palavras avançadas em inglês, em quantidade crescente | `AdvancedVocabStrategy` (com densidade progressiva) |

Um filtro pode combinar mais de uma regra (por exemplo, A + C). Nesse caso o `AudioComposer` aplica as estratégias em ordem e resolve sobreposições, mantendo o trecho de maior prioridade.

## 4. Módulo `catalog`: extração e anotação

Padrões **Strategy + Factory Method** também aparecem na entrada de conteúdo (texto digitado, artigo de site ou futuro PDF):

```mermaid
classDiagram
    class ContentExtractor {
        <<interface>>
        +extract(source: str) str
    }
    class RawTextExtractor
    class WebArticleExtractor
    class PdfExtractor

    class ExtractorFactory {
        +create(source: str) ContentExtractor
    }

    class TextAnnotator {
        -nlp_en
        -nlp_pt
        -llm: LLMProvider
        +annotate(segment) list~Annotation~
    }

    class StoryService {
        -factory: ExtractorFactory
        -annotator: TextAnnotator
        -repo: StoryRepository
        +import_story(source) Story
    }

    ContentExtractor <|.. RawTextExtractor
    ContentExtractor <|.. WebArticleExtractor
    ContentExtractor <|.. PdfExtractor
    ExtractorFactory ..> ContentExtractor : cria
    StoryService --> ExtractorFactory
    StoryService --> TextAnnotator

    note for ExtractorFactory "FACTORY METHOD + STRATEGY: novo tipo de fonte = nova classe + uma linha na fábrica."
```

## 5. Diagrama de sequência: gerar e tocar uma história com filtro

> O diagrama abaixo foi atualizado com o que foi construído (geração em segundo plano, cache, URL assinada). Modelos, endpoints com exemplos e as decisões que mudaram estão em [Pipeline de Áudio](Pipeline-de-Audio).

```mermaid
sequenceDiagram
    actor U as Usuário
    participant FE as Front-end
    participant R as AudioRouter
    participant F as AudioGenerationFacade
    participant C as AudioComposer
    participant DB as Repository / PostgreSQL
    participant T as TTSProvider (Adapter)
    participant S as ObjectStorage

    U->>FE: Escolhe história e confirma Filtro de Audição
    FE->>R: POST /stories/{id}/audio (filter_id)
    R-->>FE: 202 Accepted (status: generating)
    R->>F: generate(story_id, filter_id) [em background]

    loop para cada segmento (frase)
        F->>C: compose(segment, filter)
        C-->>F: texto composto (SSML com troca de idioma)
        F->>DB: busca AudioBlob pela chave (SSML + voz + fornecedor + formato)
        alt acerto no cache
            DB-->>F: AudioBlob (arquivo já existe)
        else erro no cache
            F->>T: synthesize(SSML, voice_id)
            T-->>F: bytes de áudio
            F->>S: put(key, bytes)
            F->>DB: grava o AudioBlob
        end
        F->>DB: AudioAsset da frase = ready (blob_id)
    end

    loop polling
        FE->>R: GET /stories/{id}/audio/status?filter_id
        R-->>FE: total, prontas, falhas e estado de cada frase
    end
    FE->>R: GET /audio/segments/{segment_id}?filter_id
    R-->>FE: URL assinada (HMAC) do áudio da frase
    FE->>R: GET /audio/stream (Range, sem token)
    R->>S: lê o trecho pedido
    R-->>FE: 206 Partial Content
    FE->>U: Inicia reprodução assim que a 1ª frase estiver pronta
```

## 6. Diagrama de atividades: composição de uma frase

```mermaid
flowchart TD
    A([Início: segmento + filtro]) --> B[Carregar anotações do segmento]
    B --> C{Filtro tem regras?}
    C -- não --> H[Usar texto no idioma base]
    C -- sim --> D[Para cada regra: criar estratégia pela fábrica]
    D --> E[Estratégia seleciona trechos a trocar]
    E --> F[Resolver sobreposições e aplicar densidade]
    F --> G[Montar texto com marcação SSML de idioma]
    G --> I[Calcular hash do texto composto + voz]
    H --> I
    I --> J{Áudio em cache?}
    J -- sim --> K[Reutilizar áudio]
    J -- não --> L[Chamar TTSProvider com a mesma voz]
    L --> M{Provedor aceita idioma inline?}
    M -- sim --> N[Uma chamada para a frase inteira]
    M -- não --> O[Sintetizar trechos separados e unir com crossfade]
    N --> P[Salvar no storage e registrar AudioAsset]
    O --> P
    K --> Q([Fim: áudio da frase pronto])
    P --> Q
```

## 7. Módulo `assessments`: nível e desafios

```mermaid
classDiagram
    class PlacementService {
        +start_test(user_id) Test
        +submit(test_id, answers) Level
    }
    class QuizService {
        +get_quiz(story_id) Quiz
        +submit_attempt(user_id, quiz_id, answers) QuizAttempt
    }
    class LevelCalculator {
        +calculate(history) Level
    }
    class Challenge {
        +kind
        +goal
        +is_completed(progress) bool
    }
    class UserService {
        +update_level(user_id, level)
    }

    PlacementService --> LevelCalculator
    QuizService --> LevelCalculator
    QuizService --> Challenge
    LevelCalculator ..> UserService : atualiza nível
```

O nível calculado alimenta o filtro: `HardWordStrategy` e `AdvancedVocabStrategy` consideram "difícil" tudo que está acima do nível atual do usuário. Assim o conteúdo acompanha o aprendizado.

## 8. Padrões de projeto adotados

| # | Padrão | Onde | Motivo |
|---|---|---|---|
| 1 | **Strategy** | `SwapStrategy` (audio), `ContentExtractor` (catalog) | Cenários A, B e C e tipos de fonte são algoritmos intercambiáveis |
| 2 | **Factory Method** | `SwapStrategyFactory`, `ExtractorFactory` | Centraliza a escolha da implementação; adicionar tipo = nova classe |
| 3 | **Facade** | `AudioGenerationFacade` | Esconde o pipeline de 6 etapas atrás de `generate()` |
| 4 | **Adapter** | `AzureTTSAdapter`, `OpenAITTSAdapter`, `ElevenLabsAdapter`, adaptadores de LLM | Troca de fornecedor por configuração e teste com `FakeTTSProvider` |
| 5 | **Repository** | `*Repository` em todos os módulos | Services não dependem do SQLAlchemy; testáveis com repositórios em memória |
| 6 | **Singleton** | `Settings` com `@lru_cache`, clientes HTTP e pool de conexões | Configuração e recursos únicos; no FastAPI o `Depends()` gerencia o ciclo de vida |

Os três primeiros (Strategy, Facade e Adapter) são os centrais do projeto, todos com marcação nos diagramas de classe acima.

## 9. Endpoints da 2ª Iteração: progresso de reprodução

Implementados em [#96](https://github.com/ES2-UFPI/Ouvi.AI/issues/96) / [PR #125](https://github.com/ES2-UFPI/Ouvi.AI/pull/125). Todas exigem token.

| Método e rota | O que faz |
|:---|:---|
| `GET /stories/{story_id}/progress` | Onde o usuário parou: `200` com o progresso, ou `204` (sem corpo) se ele nunca ouviu |
| `PUT /stories/{story_id}/progress` | Cria na primeira vez e atualiza nas seguintes, sem duplicar |
| `DELETE /stories/{story_id}/progress` | Apaga o progresso ("Recomeçar"); `204` mesmo se não havia progresso |
| `GET /progress/recent?limit=10` | "Continuar ouvindo": histórias em andamento (não concluídas), da mais recente para a mais antiga; `limit` de 1 a 50, padrão 10 |

```http
PUT /stories/1/progress
Authorization: Bearer <access_token>
Content-Type: application/json

{"segment_position": 8, "offset_ms": 1500, "client_time": "2026-11-12T10:00:00Z", "filter_id": 3, "completed": false}
```

```json
{
  "story_id": 1, "filter_id": 3, "segment_position": 8, "offset_ms": 1500, "completed": false,
  "client_time": "2026-11-12T10:00:00Z", "updated_at": "2026-11-12T10:00:01Z"
}
```

- `segment_position` começa em 0, igual a `segments[].position`; `offset_ms` são os milissegundos depois do começo da frase.
- `client_time` precisa de fuso horário. Um `PUT` com `client_time` mais antigo que o salvo não sobrescreve nada, e a resposta é sempre o progresso que ficou valendo no banco.
- `filter_id` e `completed` são opcionais.

| Resposta | Quando |
|:---|:---|
| `401` | sem token |
| `404` | história inexistente, ou filtro inexistente ou de outro usuário |
| `422` | `segment_position` além da última frase da história, valores negativos ou `client_time` sem fuso |
