---
name: weypay
summary: SDK de pagamentos em Python, partilhado pelos produtos que cobram online.
status: interno
launched: true
links:
  - {label: Repo, url: https://github.com/vectorassumido/weypay-sdk}
---
## Descrição

Biblioteca Python que fala com os provedores de pagamento, com uma interface
única: criar uma referência, consultar o estado e receber o callback. Não é um
serviço — não tem deploy, nem domínio, nem base de dados. O que se segue aqui é
a versão instalada em cada produto que o usa, e as vulnerabilidades conhecidas
das suas dependências.

## Funcionalidades

- Referências e consultas de estado, com o mesmo contrato em cada provedor.
- Erros tipados (`weypay.errors`), que os produtos registam nos logs e que o
  painel segue como integração.
- Testes com as chamadas HTTP simuladas: nenhum teste contacta um provedor
  nem cria um pagamento real.

## Cronologia

- 2026-12-27 — Ficha criada: o SDK passa a aparecer no painel, pela versão
  que cada produto tem instalada
