# Checklist — Manutenção do ferramental e registro rápido de ocorrência / requisitos

> Avalia a **qualidade da especificação**, não do código. `[x]` significa "requisito
> aprovado por revisor humano". O agente não se autoaprova.

> Itens marcados `[LACUNA]` são pontos que o agente achou ao cruzar `spec.md` e `plan.md`;
> o revisor decide se viram requisito, ajuste de texto ou são aceitos como estão.

## Completude

- [x] Todo requisito funcional (RF-01 a RF-24) tem ao menos um critério de aceite em DADO/QUANDO/ENTÃO
- [ ] Todo requisito não funcional (RNF-01 a RNF-06) tem critério mensurável, com número e unidade
- [ ] O que está fora de escopo está escrito (status novo, cadastro de modeladores, alerta de atraso, vínculo ocorrência↔solicitação)
- [ ] A forma de publicação com o front está dita (aditivo, backend primeiro, `local` opcional até a spec 020)
- [x] O tipo aceito em "mandar para manutenção" está dito
- [x] Previsão no passado é recusada ao informar ou alterar; reenviar a já salva passa (RF-03)
- [x] O que aparece quando um modelo tem **duas** solicitações em andamento está dito
- [x] A soma de `porLocal` diz o que acontece com manutenção sem local informado
- [x] `ocorrenciasNovas` diz o que vale para modelo com manutenção anterior à V14

## Clareza

- [ ] Nenhuma marca `[NECESSITA ESCLARECIMENTO]` restante
- [ ] "Em manutenção" tem uma só definição (RF-09) e a tabela "Como a situação casa com a solicitação" não a contradiz
- [x] "Atrasada" tem uma só definição (previsão anterior a hoje, manutenção ainda aberta) e diz de que fuso é "hoje"
- [ ] Todo tipo de solicitação com modelo (reparo, inspeção, reengenharia) conta como manutenção, e isso é decisão aceita [AMBIGUIDADE registrada na spec]
- [x] Nenhum requisito descreve implementação em vez de comportamento

## Consistência

- [ ] RF-01 (campos opcionais) e a promessa do Objetivo ("o gestor diz se é interna ou externa") não se contradizem: a escolha é obrigatória só na tela (spec 020)
- [ ] RF-14 ("não existe rota para digitar a situação") e a spec anterior desta pasta (que previa `PATCH /situacao`) não deixam resquício: nenhuma menção a situação digitada
- [ ] RF-21 (zera ao iniciar manutenção) e RF-18 (ocorrência durante a manutenção) convivem: ocorrências durante a manutenção contam como novas até a próxima
- [ ] "Diretor (como gestor ou administrador)" é o único jeito de o diretor usar o sistema, e isso é aceito [pergunta 2 de `rgm-novo-desenho/06-em-aberto.md`]
- [ ] Nenhum requisito contradiz a constituição, em especial o Princípio 9

## Testabilidade

- [ ] Todo critério de aceite pode virar cenário executável sem reinterpretação
- [x] Todo caminho de erro relevante tem cenário próprio
- [ ] "Há quantos segundos" (RF-15) é testável com relógio fixo, sem depender do horário da máquina
