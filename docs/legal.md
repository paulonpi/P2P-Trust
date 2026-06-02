# Questões Jurídicas e Regulatórias

Este documento mapeia os riscos legais identificados no projeto Lastro de Confiança e as perguntas que precisam de parecer jurídico antes do lançamento.

## 1. Enquadramento Regulatório — Banco Central

A Lei 14.478/2022 (Marco Legal das Criptomoedas) exige que prestadores de serviços de ativos virtuais sejam autorizados pelo Banco Central.

O Lastro de Confiança não executa operações P2P, não intermedia compra e venda e não custodia fundos de clientes. Porém, a plataforma:

* Certifica operadores;
* Mantém custódia de lastro via multisig de mediadores;
* Oferece sistema de resolução de disputas;
* Publica diretório de operadores.

Perguntas:

* A atividade de certificação e custódia de lastro enquadra a plataforma como prestadora de serviços de ativos virtuais?
* A custódia multisig realizada pelo conselho de mediadores configura atividade regulada?
* Existe alguma estrutura jurídica (associação, cooperativa, DAO) que reduza o risco de enquadramento?

## 2. CVM — Valor Mobiliário

O operador deposita lastro para ganhar credibilidade e captar novos clientes. A documentação econômica posiciona o custo anual como fixo e previsível.

Perguntas:

* O selo de certificação pode ser interpretado como contrato de investimento coletivo pela CVM?
* A expectativa de retorno comercial (mais clientes) é suficiente para configurar oferta de valor mobiliário?
* Como redigir a comunicação para evitar esse enquadramento?

## 3. LGPD — Proteção de Dados

O diretório público de operadores exibe nome comercial, contatos, redes sociais, certificações e métricas. Muitos operadores P2P são pessoas físicas.

Pontos de atenção:

* Nome, contato e redes sociais de PF são dados pessoais protegidos pela LGPD;
* Histórico de disputas pode ser considerado dado sensível;
* Métricas de reputação constituem perfil comportamental;
* A publicação exige base legal (consentimento explícito ou legítimo interesse).

Perguntas:

* Qual base legal utilizar para publicação dos dados dos operadores?
* O consentimento no ato da certificação é suficiente?
* É necessário nomear um DPO (Encarregado de Proteção de Dados)?
* Como tratar o direito de exclusão se o operador quiser sair mas houver histórico de disputas?

## 4. Responsabilidade Civil

Se a plataforma certifica um operador como "verificado" e esse operador aplica golpe ou causa prejuízo a clientes, a plataforma pode ser responsabilizada.

Riscos:

* O Código de Defesa do Consumidor pode ser invocado pelo cliente prejudicado;
* A certificação cria expectativa legítima de idoneidade;
* O lastro pode ser interpretado pelo cliente como garantia de cobertura.

Perguntas:

* Qual a responsabilidade civil da plataforma ao emitir certificação?
* Um disclaimer ("o lastro não é garantia de cobertura") é suficiente para afastar responsabilidade?
* Como redigir os termos de uso para limitar a responsabilidade sem induzir o cliente a erro?
* É necessário contratar seguro de responsabilidade civil?

## 5. Sistema de Mediação de Disputas

O projeto adota o modelo de mediação facilitada, não arbitragem vinculante.

A mediação é recomendatória: o mediador facilita o diálogo e propõe solução, mas não impõe decisão.

Essa escolha reduz o risco de enquadramento na Lei de Arbitragem (Lei 9.307/96) e a responsabilidade legal da plataforma.

Perguntas:

* A mediação facilitada exige algum registro ou autorização específica?
* Os mediadores precisam de formação ou certificação formal (Lei 13.140/2015)?
* Como formalizar o aceite das regras de mediação por ambas as partes (operador e cliente)?
* A decisão recomendatória do mediador pode ser usada como prova em processo judicial posterior?
* Qual a responsabilidade civil do mediador em caso de recomendação equivocada?

## 6. Estrutura Jurídica da Plataforma

A documentação não define a estrutura jurídica do Lastro de Confiança.

Opções a avaliar:

* Associação sem fins lucrativos;
* Cooperativa;
* Empresa limitada (LTDA);
* DAO com representação jurídica no Brasil;
* Fundação.

Perguntas:

* Qual estrutura jurídica oferece melhor proteção para os fundadores e membros do conselho de mediadores?
* Qual estrutura é mais compatível com o modelo de governança descentralizado entre operadores P2P?
* É possível operar como associação e cobrar taxas de certificação?

## 7. Tributação

Perguntas:

* Como tributar a receita de certificação e taxas anuais?
* A custódia de BTC em multisig gera fato gerador de imposto para os mediadores?
* O operador precisa declarar o lastro depositado como ativo?
* Qual o tratamento fiscal da taxa de mediação?

## Próximos Passos

* [ ] Obter parecer jurídico sobre enquadramento regulatório (itens 1 e 2)
* [ ] Definir estrutura jurídica da plataforma (item 6)
* [ ] Redigir termos de uso com limitação de responsabilidade (item 4)
* [ ] Redigir política de privacidade em conformidade com a LGPD (item 3)
* [ ] Validar enquadramento legal da mediação facilitada conforme Lei 13.140/2015 (item 5)
* [ ] Consultar contador sobre obrigações fiscais (item 7)
