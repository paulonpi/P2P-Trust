# Segurança

Este documento define os requisitos mínimos de segurança do projeto Lastro de Confiança.

## Princípio

O banco de dados de operadores P2P de criptomoedas é um alvo de alto valor. A segurança não é opcional e deve ser tratada como pré-requisito para qualquer lançamento.

## Autenticação

### Painel do Operador

* Autenticação com 2FA obrigatório;
* Suporte a chaves de hardware (YubiKey, Titan);
* Sessões com expiração automática;
* Registro de todos os acessos com IP e horário.

### Conselho de Mediadores

* Autenticação com chave de hardware obrigatória;
* Aprovação de operações sensíveis exige múltiplas assinaturas;
* Sem recuperação de acesso por e-mail ou SMS.

## Proteção de Dados

### Em trânsito

* TLS 1.3 obrigatório em todas as conexões;
* HSTS habilitado;
* Certificados gerenciados e renovados automaticamente.

### Em repouso

* Banco de dados criptografado;
* Backups criptografados e armazenados em localização separada;
* Chaves de criptografia gerenciadas em serviço dedicado (KMS).

### Dados sensíveis

* Documentos de certificação armazenados com criptografia adicional;
* Acesso restrito por função (princípio do menor privilégio);
* Logs de acesso a dados sensíveis.

## Infraestrutura

* Proteção contra DDoS;
* Rate limiting em todas as APIs;
* Firewall com regras restritivas (deny by default);
* Monitoramento de integridade dos serviços;
* Alertas automáticos para eventos anômalos.

## Monitoramento On-Chain

* Nó Bitcoin próprio como fonte primária;
* API de terceiros apenas como fallback;
* Validação cruzada entre fontes;
* Alertas para movimentações inesperadas em endereços de lastro.

## Resposta a Incidentes

* Plano documentado de resposta a incidentes;
* Canal de comunicação seguro entre membros do conselho;
* Procedimento de notificação aos operadores afetados;
* Prazo máximo de 72 horas para notificação pública de incidentes relevantes (compatível com LGPD).

## Auditoria

* Pentest independente antes do lançamento;
* Auditoria de segurança periódica (mínimo anual);
* Código-fonte aberto para auditoria pública;
* Programa de bug bounty após o lançamento.

## O Que Não Será Armazenado

* Senhas em texto plano;
* Chaves privadas de Bitcoin dos operadores;
* Dados de transações P2P dos operadores;
* Informações bancárias de clientes.

A plataforma não tem acesso e não armazena dados das operações realizadas entre operadores e seus clientes.
