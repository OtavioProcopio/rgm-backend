# Especificação — Manutenção do ferramental e registro rápido de ocorrência

> Descreve **o quê** e **por quê**. Não descreve como implementar: sem nome de biblioteca,
> sem esquema de banco, sem assinatura de função.

Origem: pedido do usuário em 2026-12-07 (sem issue): a prioridade do sistema é a **gestão e o
histórico do ferramental** (modelos de fundição) e saber **quais modelos estão em manutenção**,
**onde** (interna ou externa) e **desde quando**. Parte 1 de uma mudança maior, **aditiva**.
Base: `develop` na `v1.7.0`, mais a spec 016. Consumidor: `rgm-frontend`, spec 020 (a abrir depois).

> **Revisão (2026-12-07):** a primeira versão desta spec criava situações novas para o modelo
> (`EM_MANUTENCAO`, `AGUARDANDO`, `COM_MODELADOR_EXTERNO`), um fluxo paralelo ao da solicitação.
> O usuário apontou a duplicação: a **solicitação já é a manutenção** (urgência, responsáveis,
> A fazer → Em andamento → Em validação → Concluída). Esta versão **reaproveita a solicitação** e
> deriva a situação do modelo dela.

## Problema

1. **O modelo não diz se está em manutenção.** Só existe `temPendenciaAberta`. Não dá para filtrar
   o catálogo por "em manutenção" nem para saber o que está parado.
2. **A manutenção não diz onde acontece.** Interna ou com um modelador externo, e quando volta,
   não está em lugar nenhum. O diretor quer saber o que está fora, com quem e desde quando.
3. **Ninguém abre solicitação.** O caminho é pesado e termina numa triagem com vários campos.
   Em produção há 3 solicitações, todas de teste.
4. **Registrar uma ocorrência custa demais.** Um defeito percebido no chão de fábrica não tem onde
   ser anotado sem virar solicitação.

**Custo de não resolver:** o catálogo, já cadastrado, não responde à pergunta que importa, e o
histórico do ferramental continua fora do sistema.

## Objetivo

- Na triagem (A fazer → Em andamento), o gestor diz se a manutenção é **interna ou externa**, o
  **destino** (bancada ou nome do modelador) e a **previsão de retorno**.
- No detalhe do modelo, um botão **manda o modelo para manutenção** de uma vez: cria a solicitação
  já em andamento, sem a fila de triagem.
- A **situação do modelo** (Disponível, Em manutenção, Fora de uso) é **calculada** a partir das
  solicitações e do cadastro; ninguém a digita, e não cria status novo.
- Uma consulta diz **quais modelos estão em manutenção, onde, com quem, desde quando e se estão
  atrasados**.
- Registrar uma **ocorrência** exige só uma descrição (e foto, se quiser): é um registro no
  histórico do modelo, sem solicitação, sem triagem e sem mudar a situação.
- Nada que existe é removido: solicitações, estados, urgência e responsáveis seguem como estão.

## Como a situação do modelo casa com a solicitação

| Solicitação do modelo | Situação do modelo |
|---|---|
| nenhuma em aberto | Disponível |
| A_FAZER | Disponível (a fila ainda não tirou o modelo de uso) |
| EM_ANDAMENTO | **Em manutenção** |
| EM_VALIDACAO | **Em manutenção** (voltando, em conferência) |
| CONCLUIDA ou CANCELADA | Disponível, se não houver outra em andamento ou validação |
| modelo inativo | Fora de uso |

"Aguardando peça" **não é situação**: é texto na própria manutenção (a instrução e os comentários
da solicitação já existem para isso).

## Fora de escopo

- Remover, renomear ou mudar os estados, as rotas e as regras atuais da solicitação.
- Status novo no modelo, tabela nova de manutenção ou coluna gravada de situação.
- Cadastro estruturado de modeladores externos (nome, contato): o destino é texto livre.
- Alerta ou notificação de atraso (e-mail, push); aqui só há o indicador `atrasada`.
- Contagem de ciclos, manutenção preventiva programada, custo e peças.
- Vínculo estruturado entre uma ocorrência e a solicitação que nasceu dela; o front pode pré-preencher
  a descrição.
- Qualquer mudança no frontend (spec 020) e relatórios em PDF novos.

## Personas e cenários de uso

- **Operador no chão de fábrica:** percebe um defeito e registra a ocorrência com uma frase e uma
  foto, sem triagem.
- **Gestor ou administrador:** vê no detalhe do modelo as ocorrências novas e decide: "mandar para
  manutenção" (interna na bancada 2, ou externa com o modelador João, voltando dia 15). Também
  tria uma solicitação que já estava na fila escolhendo interna ou externa.
- **Diretor (como gestor ou administrador):** abre a consulta de modelos em manutenção e vê quais
  estão com o modelador externo, há quantos dias, e quais passaram da previsão.
- **Quem consulta o catálogo:** filtra por "Em manutenção" para saber o que não pode ser usado.

## Requisitos funcionais

### Manutenção na triagem

| ID | Requisito | Prioridade |
|---|---|---|
| RF-01 | A triagem da solicitação (A_FAZER → EM_ANDAMENTO) aceita o **local** da manutenção, `INTERNA` ou `EXTERNA`, o **destino** (texto livre) e a **previsão de retorno** (data). Os três são opcionais na rota, para o front atual continuar funcionando | obrigatório |
| RF-02 | Com local `EXTERNA`, o destino é obrigatório (quem está com o modelo). Com `INTERNA`, é opcional. Destino só com espaços conta como vazio; limite de 120 caracteres | obrigatório |
| RF-03 | A previsão de retorno não pode ser anterior a hoje quando é informada ou alterada. Reenviar a mesma previsão já salva (mesmo atrasada) é aceito, para corrigir outro campo sem mexer na data. Passar da previsão depois só acende o indicador `atrasada` | obrigatório |
| RF-04 | Gestor e administrador podem corrigir local, destino e previsão enquanto a solicitação está EM_ANDAMENTO ou EM_VALIDACAO; cada correção entra na atividade da solicitação. Em outro status, responde 409 | obrigatório |
| RF-05 | As respostas da solicitação passam a trazer local, destino e previsão de retorno (nulos quando não informados). Solicitações já existentes ficam com os três nulos, sem outra alteração | obrigatório |

### Mandar o modelo para manutenção

| ID | Requisito | Prioridade |
|---|---|---|
| RF-06 | Gestor e administrador mandam um modelo para manutenção numa só chamada, informando: o que fazer (descrição), o tipo (padrão `REPARO`; `CRIACAO` responde 400, pois não tem modelo), o local, o destino e a previsão; prioridade (padrão `MEDIA`) e responsáveis (padrão: quem mandou) são opcionais. O resultado é uma solicitação já EM_ANDAMENTO, com as atividades de abertura, atribuição e mudança de status registradas | obrigatório |
| RF-07 | Modelo inativo responde 409; modelo que já está em manutenção (solicitação EM_ANDAMENTO ou EM_VALIDACAO) responde 409 com o motivo; modelo inexistente, 404; descrição vazia, 400; perfil sem permissão, 403 | obrigatório |
| RF-08 | O início da manutenção (por triagem ou por esta chamada) grava no histórico do modelo um evento com o tipo, o local e o destino | obrigatório |

### Situação do modelo

| ID | Requisito | Prioridade |
|---|---|---|
| RF-09 | O modelo informa sua `situacao`: `FORA_DE_USO` se está inativo; senão `EM_MANUTENCAO` se tem solicitação EM_ANDAMENTO ou EM_VALIDACAO; senão `DISPONIVEL`. É calculada na hora e nunca fica diferente das solicitações | obrigatório |
| RF-10 | Modelo em manutenção informa também a manutenção em curso: a solicitação, o status, o tipo, o local, o destino, a previsão, desde quando e se está atrasada (previsão anterior a hoje no fuso `America/Sao_Paulo`, manutenção ainda aberta). Com duas solicitações em andamento no mesmo modelo, vale a de menor `desde` | obrigatório |
| RF-11 | `desde` conta a partir da última entrada em EM_ANDAMENTO da solicitação, e não da última edição do modelo | obrigatório |
| RF-12 | `GET /api/modelos` aceita `situacao` e `local`; valor desconhecido responde 400; soma-se aos demais filtros | obrigatório |
| RF-13 | `GET /api/modelos/contagens` aceita os mesmos filtros e devolve `porSituacao` e `porLocal`, cada um ignorando o próprio filtro, só com contagens maiores que zero | obrigatório |
| RF-14 | Desativar o modelo o deixa `FORA_DE_USO` e reativar o devolve à situação calculada; não existe rota para digitar a situação | obrigatório |

### O que está em manutenção agora

| ID | Requisito | Prioridade |
|---|---|---|
| RF-15 | `GET /api/modelos/parados` devolve os modelos em manutenção, cada um com a manutenção em curso (RF-10) e há quantos segundos, paginado, do mais antigo para o mais recente | obrigatório |
| RF-16 | A mesma rota aceita `local`, `maquina` (igualdade) e `tipo`, e devolve também o `total`, quantos há em cada local e quantos estão atrasados. Manutenção sem local (anterior a esta mudança) entra no `total`, não em `porLocal` | obrigatório |

### Registro rápido de ocorrência

| ID | Requisito | Prioridade |
|---|---|---|
| RF-17 | Qualquer usuário autenticado que já pode abrir solicitação (operador, gestor, administrador) registra uma ocorrência sobre um modelo, informando só a descrição; a foto é opcional, com o mesmo limite de tipo e tamanho (10 MB) da galeria; arquivo recusado responde 400 | obrigatório |
| RF-18 | A ocorrência é **só um registro no histórico do modelo**: não cria solicitação, não passa por triagem, não tem prioridade nem prazo e **não altera a situação**. É aceita com o modelo em manutenção; várias no mesmo modelo são permitidas | obrigatório |
| RF-19 | Descrição vazia ou só com espaços responde 400; modelo inexistente, 404; modelo inativo, 409 com o motivo | obrigatório |
| RF-20 | As ocorrências de um modelo são consultáveis, da mais recente para a mais antiga, com descrição, foto (se houver), quem registrou e quando, paginadas | obrigatório |
| RF-21 | O modelo (listagem e detalhe) informa `ocorrenciasNovas`: as ocorrências registradas depois do início da última manutenção (ou desde o cadastro, se nunca houve). Iniciar uma manutenção zera a contagem. É só leitura | obrigatório |
| RF-22 | `GET /api/modelos` aceita `comOcorrenciaNova=true` e devolve só modelos com `ocorrenciasNovas` maior que zero; `contagens` informa quantos são | obrigatório |

### Compatibilidade e acesso

| ID | Requisito | Prioridade |
|---|---|---|
| RF-23 | Sem usar rota, parâmetro ou campo novo, o backend responde como hoje: os estados, as rotas e as respostas da solicitação e do modelo não mudam, e o front atual continua funcionando | obrigatório |
| RF-24 | As rotas e os parâmetros novos exigem login (o perfil `EXTERNO` pode consultar, inclusive a lista de parados); mandar para manutenção e corrigir local, destino e previsão exigem gestor ou administrador | obrigatório |

## Requisitos não funcionais

| ID | Requisito | Critério mensurável |
|---|---|---|
| RNF-01 | Contagens sem carregar modelos em memória | `contagens` com no máximo 5 consultas agregadas, independentes do número de modelos |
| RNF-02 | Consulta de "em manutenção" sem N+1 | no máximo 2 consultas por página, independentes do tamanho da página |
| RNF-03 | Dados existentes preservados | após a atualização do banco, 100% das solicitações e dos modelos mantêm os mesmos valores nos campos que já tinham; 0 solicitações com local, destino ou previsão preenchidos por engano |
| RNF-04 | Registro rápido responde rápido | p95 ≤ 800 ms sem foto, em ambiente de teste com 500 modelos; vale também para a listagem com `situacao`, `local` e `comOcorrenciaNova` |
| RNF-05 | Cobertura dos arquivos tocados | ≥ 95% de linhas por arquivo (Princípio 10), sem teste escrito só para cobrir linha |
| RNF-06 | Verificação | `make validate` com 0 falhas e lint limpo |

## Ordem de publicação (Princípio 9)

Tudo é **aditivo** (RF-23): campos, parâmetros e rotas novos; nada existente muda, e local, destino e
previsão são opcionais na triagem. O front atual continua funcionando com o backend novo. A spec 020 do
`rgm-frontend` depende desta e é publicada **depois** do backend; é ela que torna a escolha de local
obrigatória na tela.

## Critérios de aceite

```gherkin
# language: pt
Funcionalidade: Manutenção do ferramental e registro rápido de ocorrência

  Cenário: Triar escolhendo manutenção externa
    Dado uma solicitação A_FAZER de um modelo e um gestor autenticado
    Quando ele tria com local EXTERNA, destino "Modelador João" e previsão para daqui a 15 dias
    Então a solicitação fica EM_ANDAMENTO com local, destino e previsão
    E o modelo passa a EM_MANUTENCAO

  Cenário: Manutenção externa exige destino
    Dado uma solicitação A_FAZER
    Quando o gestor tria com local EXTERNA e sem destino
    Então a resposta é 400
    E a solicitação continua A_FAZER

  Cenário: Triagem como antes
    Dado um front que não envia local, destino nem previsão
    Quando ele tria uma solicitação
    Então a solicitação fica EM_ANDAMENTO com os três campos nulos

  Cenário: Previsão no passado
    Quando o gestor tria com previsão de ontem
    Então a resposta é 400

  Cenário: Corrigir o destino durante a manutenção
    Dado uma solicitação EM_ANDAMENTO com destino "Bancada 2"
    Quando o gestor corrige o destino para "Bancada 3"
    Então a solicitação mostra "Bancada 3"
    E a atividade da solicitação registra a correção

  Cenário: Não corrigir manutenção encerrada
    Dado uma solicitação CONCLUIDA
    Quando o gestor tenta corrigir o destino
    Então a resposta é 409

  Cenário: Mandar o modelo para manutenção de uma vez
    Dado um modelo DISPONIVEL e um gestor autenticado
    Quando ele manda o modelo para manutenção interna na "Bancada 2" com a descrição "Trinca na cavidade 2"
    Então existe uma solicitação EM_ANDAMENTO desse modelo, do tipo REPARO e prioridade MEDIA
    E o gestor é o responsável
    E o modelo está EM_MANUTENCAO
    E o histórico do modelo registra o início da manutenção com o local e o destino

  Cenário: Modelo já em manutenção
    Dado um modelo EM_MANUTENCAO
    Quando o gestor tenta mandá-lo para manutenção
    Então a resposta é 409

  Cenário: Tipo sem modelo não vai para manutenção
    Quando o gestor manda para manutenção com o tipo CRIACAO
    Então a resposta é 400

  Cenário: Modelo inativo não vai para manutenção
    Dado um modelo inativo
    Quando o gestor tenta mandá-lo para manutenção
    Então a resposta é 409

  Cenário: Operador não manda para manutenção
    Dado um operador autenticado
    Quando ele tenta mandar um modelo para manutenção
    Então a resposta é 403

  Cenário: Solicitação na fila não tira o modelo de uso
    Dado uma solicitação A_FAZER de um modelo
    Então o modelo está DISPONIVEL

  Cenário: Validação ainda é manutenção
    Dado uma solicitação EM_VALIDACAO de um modelo
    Então o modelo está EM_MANUTENCAO

  Cenário: Concluir devolve o modelo
    Dado um modelo EM_MANUTENCAO com uma única solicitação em andamento
    Quando a solicitação é concluída
    Então o modelo está DISPONIVEL

  Cenário: Concluir uma não libera se há outra
    Dado um modelo com duas solicitações EM_ANDAMENTO
    Quando uma delas é concluída
    Então o modelo continua EM_MANUTENCAO

  Cenário: Inativo é fora de uso
    Dado um modelo com solicitação EM_ANDAMENTO
    Quando o modelo é desativado
    Então a situação é FORA_DE_USO

  Cenário: Modelo em manutenção mostra a manutenção
    Dado um modelo em manutenção externa com o modelador João, previsão de ontem
    Então o modelo informa a solicitação, o local, o destino, desde quando e atrasada verdadeira

  Cenário: Filtrar por situação e por local
    Dado modelos DISPONIVEL, em manutenção interna e em manutenção externa
    Quando se lista com situacao=EM_MANUTENCAO e local=EXTERNA
    Então só os em manutenção externa voltam

  Cenário: Filtro desconhecido
    Quando se lista com situacao=QUEBRADO
    Então a resposta é 400

  Cenário: Contagens por situação e por local
    Dado 5 modelos DISPONIVEL, 2 em manutenção interna e 1 externa
    Quando se pedem as contagens
    Então porSituacao traz DISPONIVEL com 5 e EM_MANUTENCAO com 3
    E porLocal traz INTERNA com 2 e EXTERNA com 1

  Cenário: Quais modelos estão em manutenção agora
    Dado um modelo em manutenção desde ontem, outro desde hoje e um DISPONIVEL
    Quando se consulta parados
    Então voltam os dois em manutenção, o de ontem primeiro
    E cada um traz a manutenção em curso e há quantos segundos
    E o total, a contagem por local e a de atrasados vêm junto

  Cenário: O tempo conta desde a entrada em andamento
    Dado um modelo em manutenção desde ontem e com a descrição editada hoje
    Quando se consulta parados
    Então ele aparece desde ontem

  Cenário: Restringir por máquina
    Dado modelos em manutenção em "LINHA 2" e em "LINHA 20"
    Quando se consulta parados com maquina=LINHA 2
    Então só os da "LINHA 2" voltam

  Cenário: Operador registra ocorrência só com a descrição
    Dado um operador autenticado e um modelo DISPONIVEL
    Quando ele registra a ocorrência "Trinca na cavidade 2"
    Então o histórico do modelo ganha um evento com a descrição e o operador
    E o modelo continua DISPONIVEL
    E ocorrenciasNovas é 1
    Mas nenhuma solicitação foi criada

  Cenário: Ocorrência com foto
    Dado um operador autenticado e um modelo DISPONIVEL
    Quando ele registra a ocorrência com uma foto
    Então a foto fica ligada à ocorrência

  Cenário: Ocorrência com o modelo em manutenção
    Dado um modelo EM_MANUTENCAO
    Quando um operador registra uma ocorrência
    Então ela é gravada e o modelo continua EM_MANUTENCAO

  Cenário: Ocorrência com foto recusada
    Quando ele registra a ocorrência com um arquivo acima de 10 MB ou de tipo não permitido
    Então a resposta é 400 e nada é registrado

  Cenário: Ocorrência sem descrição
    Quando alguém registra a ocorrência com a descrição "   "
    Então a resposta é 400

  Cenário: Ocorrência em modelo inexistente ou inativo
    Quando se registra uma ocorrência num modelo que não existe
    Então a resposta é 404
    E num modelo inativo a resposta é 409 e nenhum evento é gravado

  Cenário: Iniciar manutenção zera as ocorrências novas
    Dado um modelo com 2 ocorrências novas
    Quando uma manutenção é iniciada nele
    Então ocorrenciasNovas passa a 0

  Cenário: Achar modelos com ocorrência nova
    Dado um modelo com ocorrência nova e outro sem
    Quando se lista com comOcorrenciaNova=true
    Então só o primeiro volta

  Cenário: Consultar as ocorrências de um modelo
    Dado um modelo com 3 ocorrências
    Quando se consultam as ocorrências do modelo
    Então voltam as 3, da mais recente para a mais antiga, cada uma com descrição, foto se houver, autor e horário

  Cenário: Nada existente mudou
    Dado um front sem conhecimento dos campos novos
    Quando ele usa as rotas de solicitação e de modelos como antes
    Então as respostas têm os mesmos campos e valores de antes, com os campos novos a mais
```

## Ambiguidades

- Nenhuma marca aberta.
- Decisão tomada pela spec, a confirmar na revisão: todo tipo de solicitação com modelo (reparo, inspeção,
  reengenharia) em andamento conta como "em manutenção". Se inspeção não deve tirar o modelo de uso, é
  uma linha a mudar em RF-09.

## Decisões do usuário (2026-12-07)

| Pergunta | Resposta |
|---|---|
| A ocorrência cria solicitação? | Não: é só registro no histórico do modelo (RF-18) |
| A ocorrência muda a situação? | Não (RF-18) |
| Manter o sinal `ocorrenciasNovas` e o filtro? | Sim (RF-21 e RF-22) |
| Status novo no modelo, fluxo de intervenção separado? | Não: reaproveitar a solicitação, que já tem urgência e responsáveis; "em manutenção" e "modelador externo" são a mesma coisa, só muda o **local** |
| Onde se escolhe interna ou externa? | Ao passar de A fazer para Em andamento (RF-01), e também no botão do detalhe do modelo (RF-06) |
| A fila (A_FAZER) tira o modelo de uso? | Não: só em andamento ou em validação (RF-09) |

## Métricas de sucesso

- Em 30 dias após a publicação (front incluso), pelo menos 10 ocorrências registradas e 5 manutenções
  iniciadas com local informado, contra 3 solicitações de teste hoje.
- A pergunta "o que está em manutenção, onde e desde quando?" respondida por uma única consulta.
