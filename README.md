# Lastro de Confiança

Infraestrutura aberta de confiança para operadores P2P de criptomoedas.

## O que é

O Lastro de Confiança permite que clientes verifiquem publicamente o comprometimento financeiro, a reputação e o histórico de um operador P2P antes de realizar uma transação.

Operadores depositam Bitcoin em custódia multisig com time-lock de 1 ano como demonstração pública de comprometimento com a atividade.

## Documentação

Leitura recomendada na seguinte ordem:

| # | Documento | Conteúdo |
|---|-----------|----------|
| 1 | [Visão](docs/vision.md) | O problema, a solução e os princípios do projeto |
| 2 | [Disclaimer](docs/disclaimer.md) | O que o lastro é e o que NÃO é — leitura obrigatória |
| 3 | [Arquitetura](docs/technical-architecture.md) | Componentes, custódia multisig, time-lock e fases do projeto |
| 4 | [Modelo Econômico](docs/economics.md) | Tiers de certificação, taxas e incentivos |
| 5 | [Segurança](docs/security.md) | Requisitos de segurança, autenticação e proteção de dados |
| 6 | [Questões Jurídicas](docs/legal.md) | Riscos regulatórios e perguntas para parecer jurídico |

## Fluxo: Cliente Comprando Bitcoin de um Operador P2P

```
ANTES DA TRANSAÇÃO
==================

Cliente quer comprar BTC e recebe indicação de um operador P2P.

    Cliente                          Lastro de Confiança
       |                                     |
       |   1. Acessa o diretório público     |
       | ----------------------------------> |
       |                                     |
       |   2. Consulta o perfil do operador  |
       | ----------------------------------> |
       |                                     |
       |   Informações exibidas:             |
       |   - Selo: Prata                     |
       |   - Lastro: 1,5 BTC                |
       |   - Time-lock: até 15/03/2027       |
       |   - Tempo de participação: 8 meses  |
       |   - Disputas: 0                     |
       |   - "O lastro depositado é uma      |
       |     demonstração de comprometimento  |
       |     do operador. Não constitui       |
       |     garantia, seguro ou proteção     |
       |     contra perdas."                  |
       |                                     |
       |   3. Verifica on-chain              |
       | ----------------> Blockchain        |
       |   (confirma saldo e time-lock)      |
       |                                     |
       |   4. Decide negociar com o operador |
       |                                     |

DURANTE A TRANSAÇÃO
===================

A transação ocorre diretamente entre cliente e operador.
O Lastro de Confiança NÃO participa da operação.

    Cliente                           Operador P2P
       |                                     |
       |   5. Combina termos (valor, taxa)   |
       | ----------------------------------> |
       |                                     |
       |   6. Envia R$ via Pix              |
       | ----------------------------------> |
       |                                     |
       |   7. Recebe BTC na carteira        |
       | <---------------------------------- |
       |                                     |
       |   Transação concluída.             |
       |                                     |

APÓS A TRANSAÇÃO (caminho feliz)
================================

O cliente pode avaliar o operador no sistema (Fase 2).

APÓS A TRANSAÇÃO (disputa)
==========================

Se houver problema (ex: operador não enviou BTC),
o cliente pode abrir mediação.

    Cliente                Lastro de Confiança              Operador P2P
       |                          |                              |
       |  8. Abre disputa         |                              |
       |  (paga taxa de R$ 100)   |                              |
       | -----------------------> |                              |
       |                          |                              |
       |                          |  9. Notifica operador        |
       |                          | ---------------------------> |
       |                          |                              |
       |                          |  10. Mediador coleta provas  |
       |                          |      de ambas as partes      |
       |                          |                              |
       |                          |  11. Mediador propõe solução |
       |                          | ---------------------------> |
       |                          | <--------------------------- |
       |                          |                              |
       |  12. Solução aceita      |                              |
       | <----------------------- |                              |
       |                          |                              |
       |  Se resolvido:           |                              |
       |  - Taxa reembolsada      |                              |
       |    à parte com razão     |                              |
       |                          |                              |
       |  Se não resolvido:       |                              |
       |  - Registro público      |                              |
       |    da disputa no perfil  |                              |
       |    do operador           |                              |
       |  - Cliente pode buscar   |                              |
       |    vias judiciais        |                              |
       |                          |                              |
```

A mediação é recomendatória, não vinculante. O mediador facilita o diálogo e propõe solução, mas não impõe decisão.

## Status

Projeto em fase de concepção. Documentação aberta para contribuições e parecer da comunidade.
