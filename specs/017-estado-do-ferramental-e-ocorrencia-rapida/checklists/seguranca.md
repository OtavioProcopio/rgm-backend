# Checklist — Manutenção do ferramental e registro rápido de ocorrência / segurança

> Avalia a **qualidade da especificação**, não do código. `[x]` significa "requisito
> aprovado por revisor humano". O agente não se autoaprova.

## Acesso e perfis

- [ ] Está dito quem pode cada ação: triar e corrigir (gestor, administrador), mandar para manutenção (gestor, administrador), ocorrência (operador, gestor, administrador), consultas (qualquer logado)
- [x] `EXTERNO` pode consultar, inclusive `/parados` (RF-24); não registra ocorrência
- [ ] Um usuário inativo ou com credencial vencida é tratado como as rotas atuais (sem regra nova)

## Entrada

- [ ] Texto livre (destino, descrição da ocorrência, descrição da manutenção) tem limite e é aparado; nenhum é interpretado como marcação
- [x] A foto da ocorrência tem tipo e tamanho limitados como na galeria (10 MB)
- [ ] Valores de enum desconhecidos (`local`, `situacao`) respondem 400 sem expor a lista interna

## Auditoria

- [ ] Toda ação que muda a manutenção deixa autor e horário (atividade da solicitação e evento do modelo)
- [ ] O histórico não é editável nem apagável por nenhuma rota nova
