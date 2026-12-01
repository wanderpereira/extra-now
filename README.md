# Extrato Neo

Protótipo de organização de extratos bancários para **escritórios de contabilidade**, com visão multiempresa.

## Objetivo
Receber extratos bancários de pequenas empresas, identificar créditos e débitos, permitir classificação e revisão contábil e exportar um livro-caixa preliminar.

## MVP planejado
1. Cadastro de escritórios, usuários, empresas clientes e contas bancárias, com isolamento de dados por escritório.
2. Importação de OFX e CSV com validação, deduplicação e conferência de saldos.
3. Identificação de créditos e débitos com data, descrição e valor.
4. Classificação sugerida: vendas, fornecedores, tarifas, impostos e transferências internas.
5. Conferência e correção manual pelo contador, com histórico de alterações.
6. Livro-caixa preliminar por empresa e período, com exportação CSV.
7. Relatórios quinzenais de entradas, saídas e saldos.

## Próximas etapas
- Integração Open Finance por participante/provedor habilitado, com consentimento e segurança.
- Integração com sistemas contábeis por layouts específicos.
- API Node.js e PostgreSQL, autenticação, permissões e trilha de auditoria.

## Protótipo
Abra `index.html` no navegador. Ele contém quatro telas demonstrativas: visão geral, importar, conferir lançamentos e livro-caixa.

**Atenção:** dados fictícios. A importação é apenas uma interface demonstrativa; não há processamento real de arquivos, autenticação, persistência, conexão bancária ou escrituração contábil oficial. Não utilize extratos reais nesta versão.

## Hospedagem
O protótipo estático pode ser publicado no GitHub Pages se a configuração e o plano da conta permitirem. A versão de produção precisará de backend separado.
