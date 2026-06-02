# Arquitetura Inicial

## MVP

Fase 1

Cadastro público de operadores certificados.

## Componentes

### Website

Exibição pública de:

* Operadores;
* Lastros;
* Certificações;
* Histórico.

### Monitor On-Chain

Responsável por:

* Consultar endereços Bitcoin;
* Atualizar saldos;
* Exibir provas de reserva.

### Banco de Dados

Informações cadastrais:

* Nome comercial;
* Contatos;
* Redes sociais;
* Certificações;
* Métricas.

### Painel do Operador

Funcionalidades:

* Atualizar perfil;
* Solicitar certificação;
* Consultar métricas;
* Gerenciar contatos.

## Estrutura de Lastro

Inicialmente o lastro será realizado apenas em Bitcoin.

### Custódia

A custódia do lastro é realizada pelo conselho de mediadores, não pelo operador P2P.

Cada operador recebe um endereço multisig exclusivo com as seguintes regras:

* Multisig mínimo de 3-de-5;
* As chaves são distribuídas entre membros do conselho de mediadores;
* O operador não possui chave individual para movimentação unilateral;
* Os signatários são operadores P2P com relevância reconhecida na comunidade cripto e histórico comprovado de honra e sensatez.

### Time-Lock

Cada endereço de lastro possui time-lock de 1 ano.

* Os fundos não podem ser movimentados antes do vencimento do time-lock;
* A data de vencimento é exibida publicamente no perfil do operador;
* O cliente pode verificar on-chain que os fundos estão travados até a data informada;
* A renovação do time-lock é condição para manutenção da certificação.

### Transparência

O saldo e o status do time-lock permanecem públicos e auditáveis por qualquer pessoa.

## Métricas Públicas

* BTC em lastro;
* Tempo de participação;
* Número de disputas;
* Percentual do lastro em relação ao volume médio mensal declarado;
* Nível de certificação.

## Próximas Fases

Fase 2

Sistema de avaliações.

Fase 3

Sistema de mediação.

Fase 4

API pública de verificação.

Fase 5

Integração com plataformas e parceiros do mercado.
