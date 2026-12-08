# Checklist — Manutenção do ferramental e registro rápido de ocorrência / dados e desempenho

> Avalia a **qualidade da especificação**, não do código. `[x]` significa "requisito
> aprovado por revisor humano". O agente não se autoaprova.

## Migração

- [ ] A V14 só acrescenta: nenhuma coluna ou linha existente muda (RNF-03)
- [ ] Os dados em produção (v1.7.0) foram considerados: solicitações existentes ficam com local, destino e previsão nulos, e o catálogo cadastrado não é tocado
- [x] A V14 roda sem travar a tabela de solicitações por tempo relevante (colunas nulas sem valor padrão)
- [ ] Voltar para a v1.7.0 depois de publicar a V14 funciona: as colunas extras não quebram a versão anterior

## Consistência dos dados

- [ ] Não há coluna de situação: não existe estado gravado que possa desencontrar das solicitações
- [x] A regra "externa exige destino" vale também no banco, ou a spec diz que só a aplicação a garante
- [ ] Apagar ou cancelar uma solicitação libera o modelo sem passo extra

## Desempenho

- [ ] O catálogo com os filtros novos continua com a mesma contagem de consultas por página, mais duas em lote (manutenção e ocorrências), e isso está nos RNF
- [x] O RNF-04 (p95 ≤ 800 ms) cobre também a listagem com `situacao`, `local` e `comOcorrenciaNova`
- [ ] A consulta de parados não depende do número de atividades por solicitação além do índice de `atividades_solicitacao`
