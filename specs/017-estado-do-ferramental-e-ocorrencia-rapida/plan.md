# Plano de implementação — Manutenção do ferramental e registro rápido de ocorrência

> Descreve **como**. Deriva da spec e da constituição; não introduz requisito novo.
> `MAIN` = `app/src/main/java/com/rgm/api`, `TEST` = `app/src/test/java/com/rgm/api`,
> `RES` = `app/src/main/resources`.
> Base: `develop` (`v1.7.0`, mais a spec 016 já mergeada). Publicação: backend primeiro, front (spec 020) depois.

## Ideia central

A **solicitação já é a manutenção**. Em vez de um status novo no modelo, a solicitação ganha três
campos (local, destino, previsão) e a situação do modelo é **calculada** a partir das solicitações em
andamento ou em validação. O agregado `Modelo` **não muda**: nada de coluna `situacao`, nada de
construtor novo. O que o modelo mostra a mais vem de consultas em lote por página, como `fotoCapaUrl`.

## Decisões técnicas

| Decisão | Escolha | Alternativas descartadas | Por quê |
|---|---|---|---|
| Onde mora a manutenção | Colunas novas em `solicitacoes`: `local_manutencao` (texto, nulo, `CHECK` em `INTERNA`/`EXTERNA`), `destino_manutencao` (até 120, nulo), `previsao_retorno` (data, nula) | Tabela de intervenção; status novo no modelo | Duplicaria a solicitação, que já tem urgência, responsáveis e estados (revisão da spec); RF-01, RF-05 |
| Situação do modelo | **Derivada** na consulta: `FORA_DE_USO` se `NOT ativo`; senão `EM_MANUTENCAO` se existe solicitação do modelo em `EM_ANDAMENTO` ou `EM_VALIDACAO`; senão `DISPONIVEL` | Coluna `situacao` mantida a cada transição | Nunca desencontra (RF-09); concluir, cancelar ou devolver já mudam o status e o modelo acompanha sem tocar em mais código |
| Valores | Enum `SituacaoDoModelo` (`DISPONIVEL`, `EM_MANUTENCAO`, `FORA_DE_USO`) e enum `LocalDaManutencao` (`INTERNA`, `EXTERNA`), ambos em `core` | Texto solto | Valor desconhecido vira 400 em um lugar só (RF-12) |
| Dados da manutenção | Registro imutável `DadosDaManutencao(local, destino, previsaoRetorno)` com a validação: destino obrigatório se `EXTERNA`, em branco = vazio, limite de 120; previsão ≥ hoje só quando informada ou alterada; igual à já salva passa (RF-02, RF-03) | Validar em cada caso de uso e no controller | Uma só regra, usada pela triagem, pela correção e por "mandar para manutenção" |
| Triagem | `Solicitacao.triar(prioridade, instrucao, dados, agora)`; a versão sem `dados` continua e passa `null` | Tornar `local` obrigatório | RF-01 e RF-23: o front atual não envia; a obrigatoriedade na tela é da spec 020 |
| Correção | `Solicitacao.corrigirManutencao(dados, agora)` só com `EM_ANDAMENTO` ou `EM_VALIDACAO`, senão `ConflitoException`; gera atividade `MANUTENCAO_ALTERADA` com o antes e o depois | Reaproveitar `editar` | RF-04; `editar` tem outra regra de status e outro público |
| Mandar para manutenção | Caso de uso `IniciarManutencaoDoModeloUseCase` que **compõe** `AbrirSolicitacaoUseCase` e `TriarSolicitacaoUseCase`, com a validação do modelo (inativo, já em manutenção) | Duplicar a abertura e a triagem | RF-06: reaproveita atribuição, atividades e regras; a transação única já é do `core` |
| Responsável padrão | Quem manda, se o perfil é atribuível (`GESTOR`); `ADMINISTRADOR` não é atribuível, então sem `responsavelIds` responde 400 pedindo o responsável | Tornar o administrador atribuível | RF-06; mexer na regra de atribuição está fora de escopo |
| Histórico | Tipos novos em `TipoEventoModelo`: `INICIO_MANUTENCAO` e `OCORRENCIA`. A triagem passa a gravar `INICIO_MANUTENCAO` com tipo, local e destino em `titulo`/`descricao`; o fim já é gravado por `EncerrarSolicitacaoUseCase` | Tabela de ocorrências | A linha do tempo já existe; uma fonte só (RF-08, RF-18) |
| Ocorrência | Evento `OCORRENCIA` com `foto_url` nova e opcional em `eventos_modelo`; não toca no modelo nem na solicitação | Criar solicitação | Decisão do usuário (RF-18) |
| Foto da ocorrência | Mesma sequência da galeria: o controller faz `upload` (valida tipo e 10 MB) e depois persiste o evento | Foto dentro da transação | Segue `AdicionarFotoGaleriaUseCase`; arquivo órfão é aceito como na galeria |
| `desde` | `MAX(criada_em)` da atividade `MUDANCA_STATUS` com `para_status = 'EM_ANDAMENTO'`; sem atividade (dado antigo), cai em `atualizada_em` da solicitação | `atualizada_em` direto | RF-11: editar o texto não pode reiniciar a contagem |
| Mais de uma em aberto | Uma linha por modelo na consulta de parados: a manutenção de **menor** `desde` (`DISTINCT ON`) | Uma linha por solicitação | RF-15 fala de modelos; a mais antiga é a que mais pesa |
| `ocorrenciasNovas` | **Derivado**: `COUNT` de eventos `OCORRENCIA` com `criado_em` depois de `COALESCE(último INICIO_MANUTENCAO, criado_em do modelo)`; em lote para a página | Contador gravado | Sempre verdadeiro (RF-21) |
| Filtros do catálogo | `FiltrosDeModelos` ganha `situacao`, `local` e `comOcorrenciaNova`; cada um é um `EXISTS` dentro do `CATALOGO_FILTROS` | Uma consulta por filtro | Mesmo lugar dos outros filtros; sai também no `COUNT` da paginação (RF-12, RF-22) |
| Contagens | `porSituacao` e `porLocal` com a regra dos outros grupos (ignoram o próprio filtro). `total` e `comOcorrenciaNova` numa só consulta (`COUNT(*) FILTER`) | Uma consulta por número | RNF-01: 5 consultas (total e novas, tipo, máquina, situação, local), independentes do número de modelos |
| Parados | `GET /api/modelos/parados`: 2 consultas por página: o conteúdo (com `COUNT(*) OVER()`) e uma agregada (por local e atrasados); modelos sem local entram no total, não em `porLocal` | `Page` do Spring | RNF-02 |
| Respostas do modelo | `ModeloResponse` ganha `situacao`, `manutencaoAtual` (nulo se não está em manutenção) e `ocorrenciasNovas`, preenchidos por duas consultas em lote por página (uma em solicitações, uma em eventos) | Juntar tudo na consulta principal | Mesmo caminho do `fotoCapaUrl`; o detalhe usa a mesma busca com 1 id |
| Índices | `idx_solicitacoes_em_manutencao (modelo_id) WHERE status IN ('EM_ANDAMENTO','EM_VALIDACAO')` e `idx_eventos_modelo_modelo_tipo_data (modelo_id, tipo, criado_em)` | Sem índice | Os `EXISTS` rodam por linha do catálogo; o índice parcial custa pouco |
| Compatibilidade | Só campos, parâmetros e rotas novos | Versionar a API | RF-23, Princípio 9 |
| Evento em tempo real | O endpoint de "mandar para manutenção" e o de correção publicam no `SolicitacaoEventPublisher`, como o `SolicitacaoController` faz | Não publicar | A tela de solicitações já escuta; sem isso ela fica desatualizada |
| Controller novo | `ManutencaoController` com as rotas novas (`/api/modelos/{id}/manutencao`, `/api/modelos/parados`, `/api/modelos/{id}/ocorrencias`, `/api/solicitacoes/{id}/manutencao`) | Crescer `ModeloController` (344 linhas) e `SolicitacaoController` | Não passar mais arquivos de 500 linhas (issue #135) |
| Registro dos casos de uso novos | Classe `ManutencaoUseCaseConfig` | Mais métodos em `UseCaseConfig` (533 linhas) | Mesma razão |

## Padrões de projeto aplicados

| Padrão | Onde | Problema que resolve | Custo aceito |
|---|---|---|---|
| Objeto de valor imutável (já usado) | `DadosDaManutencao`; `Solicitacao` ganha os campos por `toBuilder` | Validar os três campos juntos, sem espalhar a regra | `Solicitacao` cresce uns 30 linhas (já passa de 500, dívida existente) |
| Composição de casos de uso | `IniciarManutencaoDoModeloUseCase` usa abrir + triar | Evita duplicar atribuição e atividades | Dois casos de uso acoplados pela assinatura de `Input` |
| Registro (`record`) como parâmetro | `FiltrosDeModelos` ganha 3 campos | Lista de parâmetros que já passa de 8 | Mais parâmetros em cada consulta nativa do catálogo |

**Considerados e recusados**

| Padrão | Motivo |
|---|---|
| State (uma classe por situação) | Três valores calculados, sem comportamento por valor |
| Observer / evento de domínio para o histórico | A gravação do evento faz parte da mesma operação e já é o jeito do projeto |
| Specification para os filtros | O catálogo já tem um lugar só (`CATALOGO_FILTROS`) |

## Arquivos a criar ou alterar

| Camada | Arquivo | Ação | Teste espelhado |
|---|---|---|---|
| migração | `RES/db/migration/V14__manutencao_do_ferramental.sql` (3 colunas em `solicitacoes`, `foto_url` em `eventos_modelo`, 2 índices) | criar | `TEST/adapter/out/persistence/FlywayMigrationTest.java` (alterar) |
| domain | `MAIN/core/domain/model/enums/LocalDaManutencao.java`, `SituacaoDoModelo.java` | criar | `TEST/core/domain/model/enums/LocalDaManutencaoTest.java`, `SituacaoDoModeloTest.java` |
| domain | `MAIN/core/domain/model/enums/TipoEventoModelo.java` (`INICIO_MANUTENCAO`, `OCORRENCIA`), `TipoAtividadeSolicitacao.java` (`MANUTENCAO_ALTERADA`) | alterar | cobertos por `EventoModeloTest` e `AtividadeSolicitacaoTest` |
| domain | `MAIN/core/domain/model/entities/DadosDaManutencao.java` | criar | `TEST/core/domain/model/entities/DadosDaManutencaoTest.java` |
| domain | `MAIN/core/domain/model/aggregates/Solicitacao.java` (3 campos, `triar` com dados, `corrigirManutencao`) | alterar | `TEST/core/domain/model/SolicitacaoTest.java` |
| domain | `MAIN/core/domain/model/aggregates/EventoModelo.java` (`fotoUrl`, fábricas de início de manutenção e de ocorrência) | alterar | `TEST/core/domain/model/EventoModeloTest.java` |
| domain | `MAIN/core/domain/model/entities/AtividadeSolicitacao.java` (fábrica `manutencaoAlterada`) | alterar | `TEST/core/domain/model/entities/AtividadeSolicitacaoTest.java` |
| ports | `MAIN/core/domain/ports/repositories/FiltrosDeModelos.java` | alterar | `TEST/core/domain/ports/repositories/FiltrosDeModelosTest.java` |
| ports | `MAIN/core/domain/ports/repositories/ContagensDeModelos.java` (`porSituacao`, `porLocal`, `comOcorrenciaNova`) | alterar | coberto por `ContarModelosUseCaseTest` |
| ports | `MAIN/core/domain/ports/repositories/ModeloRepository.java` (`resumosDeManutencao`, `ocorrenciasNovasDe`, `listarEmManutencao`) | alterar | — |
| ports | `MAIN/core/domain/ports/repositories/ResumoDeManutencao.java`, `ModelosEmManutencao.java` | criar | cobertos pelos testes dos casos de uso |
| ports | `MAIN/core/domain/ports/repositories/EventoModeloRepository.java` (`findOcorrenciasByModeloId`) | alterar | — |
| uc | `MAIN/core/application/usecases/solicitacao/TriarSolicitacaoUseCase.java` (`dados` no `Input`, grava `INICIO_MANUTENCAO`) | alterar | `TEST/core/application/usecases/solicitacao/TriarSolicitacaoUseCaseTest.java` |
| uc | `MAIN/core/application/usecases/solicitacao/CorrigirManutencaoUseCase.java` | criar | `TEST/.../solicitacao/CorrigirManutencaoUseCaseTest.java` |
| uc | `MAIN/core/application/usecases/solicitacao/IniciarManutencaoDoModeloUseCase.java` | criar | `TEST/.../solicitacao/IniciarManutencaoDoModeloUseCaseTest.java` |
| uc | `MAIN/core/application/usecases/modelo/RegistrarOcorrenciaUseCase.java`, `ListarOcorrenciasDoModeloUseCase.java`, `ListarModelosEmManutencaoUseCase.java` | criar | um `*Test` ao lado de cada, em `TEST/.../modelo/` |
| uc | `MAIN/core/application/usecases/modelo/ListarModelosUseCase.java`, `ContarModelosUseCase.java`, `PosicaoDoModeloUseCase.java` (filtros novos) | alterar | os `*Test` existentes |
| web | `MAIN/adapter/in/web/manutencao/ManutencaoController.java` | criar | `TEST/adapter/in/web/manutencao/ManutencaoControllerTest.java` e `ManutencaoControllerSegurancaTest.java` |
| web | `MAIN/adapter/in/web/modelo/ModeloController.java` (parâmetros novos, respostas) | alterar | `TEST/adapter/in/web/modelo/ModeloControllerTest.java` |
| web | `MAIN/adapter/in/web/solicitacao/SolicitacaoController.java` (repassa `dados` na triagem) | alterar | `TEST/adapter/in/web/solicitacao/SolicitacaoControllerTest.java` |
| web | `MAIN/adapter/in/web/ParametrosDeConsulta.java` (`situacao`, `local`) | alterar | `TEST/adapter/in/web/ParametrosDeConsultaTest.java` |
| web | `MAIN/adapter/in/web/dto/request/TriarSolicitacaoRequest.java` (3 campos opcionais), `MandarParaManutencaoRequest.java`, `CorrigirManutencaoRequest.java` | alterar / criar | testes ao lado |
| web | `MAIN/adapter/in/web/dto/response/ModeloResponse.java`, `SolicitacaoResponse.java`, `ContagensDeModelosResponse.java`, `EventoModeloResponse.java` (`fotoUrl`) | alterar | testes ao lado |
| web | `MAIN/adapter/in/web/dto/response/OcorrenciaResponse.java`, `ManutencaoAtualResponse.java`, `ModelosEmManutencaoResponse.java` | criar | testes ao lado |
| persistência | `MAIN/adapter/out/persistence/entity/SolicitacaoJpaEntity.java`, `EventoModeloJpaEntity.java` | alterar | cobertos pelos testes de adapter |
| persistência | `MAIN/adapter/out/persistence/mapper/SolicitacaoMapper.java`, `EventoModeloMapper.java` | alterar | `TEST/adapter/out/persistence/mapper/SolicitacaoMapperTest.java`, `EventoModeloMapperTest.java` |
| persistência | `MAIN/adapter/out/persistence/repository/ModeloJpaRepository.java` (filtros, parados, agregações, lotes) | alterar | `TEST/.../repository/ModeloJpaRepositoryPostgresTest.java` |
| persistência | `MAIN/adapter/out/persistence/repository/EventoModeloJpaRepository.java` (ocorrências) | alterar | `TEST/.../repository/EventoModeloJpaRepositoryPostgresTest.java` |
| persistência | `MAIN/adapter/out/persistence/ModeloRepositoryAdapter.java`, `EventoModeloRepositoryAdapter.java` | alterar | os `*Test` existentes |
| config | `MAIN/adapter/config/ManutencaoUseCaseConfig.java` | criar | `TEST/ApiApplicationTests.java` (sobe o contexto) |
| docs | `docs/casos-de-uso.md`, `docs/modelo_dados.md` | alterar | — |

Os testes que montam `Solicitacao` pelo `builder` não mudam (campos novos são opcionais); `Modelo` não muda.

## Contrato entre camadas

- **Triagem:** `PATCH /api/solicitacoes/{id}/triar` ganha `localManutencao?`, `destinoManutencao?`, `previsaoRetorno?`. Sem eles, igual a hoje.
- **Correção:** `PATCH /api/solicitacoes/{id}/manutencao` com `{ localManutencao, destinoManutencao?, previsaoRetorno? }`; 409 se a solicitação não está em andamento ou validação; 403 para quem não tria.
- **Mandar para manutenção:** `POST /api/modelos/{id}/manutencao` com `{ descricao, tipo?, localManutencao, destinoManutencao?, previsaoRetorno?, prioridade?, responsavelIds? }`; 201 com a `SolicitacaoResponse`; 404, 409, 400 e 403 como na spec (RF-07).
- **Listagem, posição e contagens:** os parâmetros da spec 016 mais `situacao`, `local` e `comOcorrenciaNova`; contagens devolvem `{ total, comOcorrenciaNova, porTipo, porMaquina, porSituacao, porLocal }`.
- **Parados:** `GET /api/modelos/parados?local&maquina&tipo&page&size` → `{ content: [{ modelo…, manutencaoAtual, segundos }], total, porLocal, atrasados, page, size, totalPages }`.
- **Ocorrência:** `POST /api/modelos/{id}/ocorrencias` (multipart: `descricao`, `file?`) e `GET` paginado; 400, 404 e 409 como na spec.
- **Aplicação:** os casos de uso falam só com as portas; a regra de perfil fica neles; a validação da manutenção, no `DadosDaManutencao`.
- **Erros:** os que o projeto já usa (`ValidationException` 400, `RecursoNaoEncontradoException` 404, `ConflitoException` 409, `NaoAutorizadoException` 403).

## Dependências externas

Nenhuma. A foto usa o armazenamento que já existe.

## Impacto no contrato de operação

Nenhum alvo, variável ou serviço novos. **Uma migração aditiva, `V14`**, depois da `V13` (publicada na v1.7.0): colunas nulas, um `CHECK` no local e dois índices ("externa exige destino" fica só na aplicação). Não há `UPDATE` de dados: as solicitações existentes ficam com os campos nulos (RNF-03). A emenda do Princípio 9, ao publicar, passa as migrações para `V1` a `V14`.

## Riscos

| Risco | Probabilidade | Mitigação |
|---|---|---|
| `EXISTS` de situação, local e ocorrência deixa o catálogo lento | média | Índices da V14; teste no Postgres com 500 modelos e centenas de solicitações e eventos mede o p95 |
| Consultas nativas do catálogo ganham 3 parâmetros e ficam longas | média | Um só `CATALOGO_FILTROS`; teste de contrato RF-23 compara a resposta sem os parâmetros novos com a anterior |
| `ADMINISTRADOR` manda para manutenção sem responsável e recebe 400 | média | Mensagem clara e cenário na spec 020; não mexer na regra de atribuição |
| Inspeção em andamento tira o modelo do "disponível" sem precisar | média | Anotado como ambiguidade na spec; é uma linha de RF-09 se o usuário quiser excluir |
| Dado antigo sem atividade de entrada em andamento | baixa | `desde` cai em `atualizada_em`; cenário no teste de Postgres |
| Foto gravada e evento não (arquivo órfão) | baixa | Aceito, como na galeria |
| `TriarSolicitacaoUseCase` e `Solicitacao` crescem (já acima de 500 linhas) | média | Registrado; a divisão é a issue #135 do backlog, não desta spec |
| Quem usa o front atual e triar sem local deixa "não informado" | baixa | Aceito na spec (RF-01); a spec 020 obriga na tela |

## Conformidade com a constituição

| Princípio | Como este plano o respeita |
|---|---|
| Testes provam a entrega | Todo arquivo novo tem teste espelhado; SQL em `*PostgresTest` e `FlywayMigrationTest`; cada cenário da spec vira tarefa em `tasks.md` |
| Simplicidade defensável | Sem tabela nova, sem status novo, sem coluna de situação nem contador gravado; reaproveita triagem, atribuição e atividades |
| P7 — mapa de camadas | Regra no agregado, no valor `DadosDaManutencao` e nos casos de uso; SQL só em `adapter.out`; `core` não importa Spring |
| P8 — linguagem ubíqua | `manutencao`, `ocorrencia`, `modelo em manutencao`, `local`, `destino`, `previsao de retorno` em português |
| P9 — compatibilidade | Aditivo (RF-23); `V14` só acrescenta; publicação backend antes do front |
| P10 — cobertura | ≥ 95% por arquivo tocado; sem teste escrito só para cobrir linha |
| P11 — padrão de teste | Testes novos `shouldXWhenY`, AAA; arquivos tocados passam a seguir o padrão |
| P12 — fonte de especificação | A feature vive em `specs/017`; `openspec/` não é tocado |
