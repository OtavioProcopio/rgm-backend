# Tarefas — Manutenção do ferramental e registro rápido de ocorrência

> Ordem de dependência; teste antes da implementação. Nenhuma tarefa marcada `[P]`: várias fases mexem
> nos mesmos arquivos (`ModeloJpaRepository`, `ModeloController`), então fica tudo em sequência.
> `MAIN` = `app/src/main/java/com/rgm/api`, `TEST` = `app/src/test/java/com/rgm/api`,
> `RES` = `app/src/main/resources`.
> Os cenários Gherkin ficam na `spec.md`; como na spec 016, cada um é provado por teste unitário, de
> controller ou `*PostgresTest` (o repositório não tem `.feature`). A coluna "Cenários" da
> rastreabilidade diz qual tarefa prova qual.

## Fase 1 — Domínio

- [ ] T001 Testes de `LocalDaManutencao` e `SituacaoDoModelo` em `TEST/core/domain/model/enums/`
- [ ] T002 Criar `LocalDaManutencao` e `SituacaoDoModelo` em `MAIN/core/domain/model/enums/`; acrescentar `INICIO_MANUTENCAO` e `OCORRENCIA` em `TipoEventoModelo` e `MANUTENCAO_ALTERADA` em `TipoAtividadeSolicitacao`
- [ ] T003 Testes de `DadosDaManutencao` em `TEST/core/domain/model/entities/DadosDaManutencaoTest.java`: externa sem destino → 400; destino só com espaços = vazio; mais de 120 → 400; previsão no passado → 400 quando nova ou alterada, aceita quando igual à salva (RF-02, RF-03)
- [ ] T004 Criar `MAIN/core/domain/model/entities/DadosDaManutencao.java`
- [ ] T005 Testes de `Solicitacao` em `TEST/core/domain/model/SolicitacaoTest.java`: `triar` com e sem `dados`; `corrigirManutencao` só em `EM_ANDAMENTO`/`EM_VALIDACAO`, senão `ConflitoException` (RF-01, RF-04)
- [ ] T006 `MAIN/core/domain/model/aggregates/Solicitacao.java`: três campos novos, `triar` com `dados`, `corrigirManutencao`
- [ ] T007 Testes de `EventoModelo` e `AtividadeSolicitacao` em `TEST/core/domain/model/EventoModeloTest.java` e `TEST/core/domain/model/entities/AtividadeSolicitacaoTest.java`: fábricas de início de manutenção, de ocorrência (com `fotoUrl`) e `manutencaoAlterada` com antes e depois (RF-04, RF-08, RF-18)
- [ ] T008 `MAIN/core/domain/model/aggregates/EventoModelo.java` (`fotoUrl` e fábricas) e `MAIN/core/domain/model/entities/AtividadeSolicitacao.java` (`manutencaoAlterada`)

## Fase 2 — Portas e casos de uso

- [ ] T009 Teste de `FiltrosDeModelos` em `TEST/core/domain/ports/repositories/FiltrosDeModelosTest.java` com `situacao`, `local` e `comOcorrenciaNova`
- [ ] T010 Portas: `FiltrosDeModelos`, `ContagensDeModelos` (`porSituacao`, `porLocal`, `comOcorrenciaNova`), `ModeloRepository` (`resumosDeManutencao`, `ocorrenciasNovasDe`, `listarEmManutencao`), `EventoModeloRepository` (`findOcorrenciasByModeloId`) e novos `ResumoDeManutencao` e `ModelosEmManutencao`, em `MAIN/core/domain/ports/repositories/`
- [ ] T011 Testes de `TriarSolicitacaoUseCase` em `TEST/core/application/usecases/solicitacao/TriarSolicitacaoUseCaseTest.java`: com `dados` grava `INICIO_MANUTENCAO` com tipo, local e destino; sem `dados`, igual a hoje (RF-01, RF-08, RF-23)
- [ ] T012 `MAIN/core/application/usecases/solicitacao/TriarSolicitacaoUseCase.java`
- [ ] T013 Testes de `CorrigirManutencaoUseCase` em `TEST/core/application/usecases/solicitacao/CorrigirManutencaoUseCaseTest.java`: corrige e registra atividade; 409 fora de andamento/validação; 403 sem perfil (RF-04, RF-24)
- [ ] T014 Criar `MAIN/core/application/usecases/solicitacao/CorrigirManutencaoUseCase.java`
- [ ] T015 Testes de `IniciarManutencaoDoModeloUseCase` em `TEST/core/application/usecases/solicitacao/IniciarManutencaoDoModeloUseCaseTest.java`: cria já em andamento com atividades; padrão `REPARO` e `MEDIA`; `CRIACAO` → 400; administrador sem responsável → 400; inativo → 409; já em manutenção → 409; inexistente → 404; descrição vazia → 400; operador → 403 (RF-06, RF-07)
- [ ] T016 Criar `MAIN/core/application/usecases/solicitacao/IniciarManutencaoDoModeloUseCase.java`
- [ ] T017 Testes dos casos de uso de ocorrência e de parados em `TEST/core/application/usecases/modelo/`: `RegistrarOcorrenciaUseCaseTest` (só descrição; com modelo em manutenção; vazia → 400; inexistente → 404; inativo → 409), `ListarOcorrenciasDoModeloUseCaseTest` (da mais recente), `ListarModelosEmManutencaoUseCaseTest` (RF-15 a RF-20)
- [ ] T018 Criar `RegistrarOcorrenciaUseCase`, `ListarOcorrenciasDoModeloUseCase` e `ListarModelosEmManutencaoUseCase` em `MAIN/core/application/usecases/modelo/`
- [ ] T019 Testes de `ListarModelosUseCaseTest`, `ContarModelosUseCaseTest` e `PosicaoDoModeloUseCaseTest` com os filtros novos e as contagens `porSituacao`, `porLocal`, `comOcorrenciaNova` (RF-12, RF-13, RF-22)
- [ ] T020 `ListarModelosUseCase`, `ContarModelosUseCase` e `PosicaoDoModeloUseCase` em `MAIN/core/application/usecases/modelo/`

## Fase 3 — Persistência

- [ ] T021 Teste da migração em `TEST/adapter/out/persistence/FlywayMigrationTest.java`: três colunas em `solicitacoes`, `foto_url` em `eventos_modelo`, `CHECK` do local, dois índices; solicitações existentes ficam com os campos nulos (RNF-03)
- [ ] T022 Criar `RES/db/migration/V14__manutencao_do_ferramental.sql`
- [ ] T023 Testes de mapper em `TEST/adapter/out/persistence/mapper/SolicitacaoMapperTest.java` e `EventoModeloMapperTest.java`
- [ ] T024 `SolicitacaoJpaEntity`, `EventoModeloJpaEntity`, `SolicitacaoMapper` e `EventoModeloMapper` em `MAIN/adapter/out/persistence/`
- [ ] T025 Testes em `TEST/adapter/out/persistence/repository/ModeloJpaRepositoryPostgresTest.java`: situação derivada (fila não conta, validação conta, inativo é fora de uso, concluir uma não libera se há outra); `desde` por `MUDANCA_STATUS` e queda em `atualizada_em`; filtros `situacao`, `local`, `comOcorrenciaNova`; `ocorrenciasNovas` zerada ao iniciar manutenção; parados (uma linha por modelo, menor `desde`, sem local no `total`, `atrasados` no fuso de São Paulo); contagens ignorando o próprio filtro; no máximo 5 consultas nas contagens e 2 nos parados (RF-09 a RF-16, RF-21, RF-22, RNF-01, RNF-02)
- [ ] T026 `ModeloJpaRepository` (consultas nativas), `ModeloRepositoryAdapter`, `EventoModeloJpaRepository` e `EventoModeloRepositoryAdapter` em `MAIN/adapter/out/persistence/`
- [ ] T027 Teste de desempenho de forma em `ModeloJpaRepositoryPostgresTest`: com 500 modelos, a listagem com os filtros novos e o registro de ocorrência dentro de p95 ≤ 800 ms (RNF-04)

## Fase 4 — Web

- [ ] T028 Testes dos DTOs em `TEST/adapter/in/web/dto/`: `TriarSolicitacaoRequest`, `MandarParaManutencaoRequest`, `CorrigirManutencaoRequest`, `ModeloResponse`, `SolicitacaoResponse`, `ContagensDeModelosResponse`, `EventoModeloResponse`, `OcorrenciaResponse`, `ManutencaoAtualResponse`, `ModelosEmManutencaoResponse`
- [ ] T029 DTOs em `MAIN/adapter/in/web/dto/request/` e `MAIN/adapter/in/web/dto/response/`
- [ ] T030 Testes de `ParametrosDeConsulta` em `TEST/adapter/in/web/ParametrosDeConsultaTest.java`: `situacao` e `local` desconhecidos → 400 (RF-12)
- [ ] T031 `MAIN/adapter/in/web/ParametrosDeConsulta.java`
- [ ] T032 Testes de `ManutencaoControllerTest` e `ManutencaoControllerSegurancaTest` em `TEST/adapter/in/web/manutencao/`: as quatro rotas novas, códigos 201/200/400/403/404/409, foto recusada (acima de 10 MB ou tipo não permitido) → 400 sem registrar, paginação das ocorrências (RF-20), `EXTERNO` lê `/parados` e não registra ocorrência, 401 sem login (RF-17, RF-24)
- [ ] T033 Criar `MAIN/adapter/in/web/manutencao/ManutencaoController.java` e `MAIN/adapter/config/ManutencaoUseCaseConfig.java`; publicar no `SolicitacaoEventPublisher` ao mandar para manutenção e ao corrigir
- [ ] T034 Testes de `ModeloControllerTest` e `SolicitacaoControllerTest`: parâmetros novos repassados, `situacao`, `manutencaoAtual` e `ocorrenciasNovas` nas respostas, triagem repassa `dados`; sem usar nada novo a resposta é a de hoje (RF-23)
- [ ] T035 `ModeloController` e `SolicitacaoController` em `MAIN/adapter/in/web/`

## Fase 5 — Documentação e validação

- [ ] T036 Atualizar `docs/casos-de-uso.md` e `docs/modelo_dados.md`
- [ ] T037 `make validate` verde e `make test TESTE='*PostgresTest,FlywayMigrationTest'` verde, com a saída real no `Convergence` (RNF-05, RNF-06)

## Rastreabilidade

| Requisito | Tarefas | Cenários provados em |
|---|---|---|
| RF-01 | T005, T006, T011, T012 | "Triar escolhendo manutenção externa", "Triagem como antes": T011, T032 |
| RF-02, RF-03 | T003, T004 | "Manutenção externa exige destino", "Previsão no passado": T003 |
| RF-04 | T005 a T008, T013, T014 | "Corrigir o destino…", "Não corrigir manutenção encerrada": T013 |
| RF-05 | T021 a T024, T028, T029 | T023, T034 |
| RF-06, RF-07 | T015, T016, T032, T033 | "Mandar o modelo…", "Modelo já em manutenção", "Tipo sem modelo…", "Modelo inativo…", "Operador não manda…": T015 |
| RF-08 | T007, T008, T011, T012 | T011 |
| RF-09, RF-11, RF-14 | T025, T026 | "Solicitação na fila…", "Validação ainda é manutenção", "Concluir devolve o modelo", "Concluir uma não libera…", "Inativo é fora de uso", "O tempo conta desde…": T025 |
| RF-10 | T025, T026, T028, T029 | "Modelo em manutenção mostra a manutenção": T025, T034 |
| RF-12, RF-13 | T019, T020, T025, T026, T030, T031 | "Filtrar por situação e por local", "Filtro desconhecido", "Contagens por situação e por local": T025, T030 |
| RF-15, RF-16 | T017, T018, T025, T026, T032, T033 | "Quais modelos estão em manutenção agora", "Restringir por máquina": T025, T032 |
| RF-17, RF-18, RF-19 | T007, T008, T017, T018, T032, T033 | "Operador registra ocorrência…", "Ocorrência com foto", "…com foto recusada", "…com o modelo em manutenção", "…sem descrição", "…inexistente ou inativo": T017, T032 |
| RF-20 | T017, T018, T032 | "Consultar as ocorrências de um modelo": T032 |
| RF-21, RF-22 | T019, T020, T025, T026 | "Iniciar manutenção zera as ocorrências novas", "Achar modelos com ocorrência nova": T025 |
| RF-23 | T011, T034 | "Nada existente mudou": T034 |
| RF-24 | T013, T032 | T032 |
| RNF-01, RNF-02 | T025 | T025 |
| RNF-03 | T021, T022 | T021 |
| RNF-04 | T027 | T027 |
| RNF-05, RNF-06 | T037 | T037 |

## Convergence

> Seção **append-only**, escrita por `/bu:converge`. Cada rodada acrescenta um bloco;
> nada é reescrito.
