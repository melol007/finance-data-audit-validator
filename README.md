# Auditoria Automatizada e Validação de Dados Financeiros

## 📌 Sobre o Projeto
Este projeto foi concebido para atuar como uma camada de controle e auditoria, automatizando a validação de bases de dados financeiras. O objetivo é identificar inconsistências (como duplicidade de registros, erros de digitação ou divergências entre sistemas) antes que esses dados sejam reportados à diretoria.

## 🛠 Tecnologias Utilizadas
- **Python (Pandas/NumPy)**: Desenvolvimento de scripts de cruzamento de dados e detecção de anomalias (outliers).
- **SQL**: Execução de queries de conferência (reconciliação) entre sistemas legados e bases de dados consolidadas.
- **Excel/Power BI**: Relatórios de "Exceptions" (Exceções) para fácil visualização dos pontos que necessitam de intervenção humana.

## 🚀 O que este script faz?
1. Conecta-se a duas ou mais bases de dados distintas para realizar o "de-para".
2. Identifica divergências nos valores ou nas chaves primárias (IDs de transação).
3. Sinaliza automaticamente lançamentos fora da política de despesas da empresa.
4. Gera um log detalhado das inconsistências encontradas para o time de auditoria.

## 📊 Visualização de Resultados
O sistema entrega um output claro para suporte operacional:
- **Relatório de Exceções**: Listagem organizada do que precisa ser corrigido (ex: duplicidades).
- **Dashboard de Integridade (Power BI)**: Visão macro do percentual de dados confiáveis vs. dados que necessitam de auditoria.

## 📈 Impacto Esperado
- Mitigação de erros críticos no fechamento financeiro mensal.
- Aumento da confiança da diretoria nos dados reportados.
- Ganho de tempo na rotina de auditoria interna, focando a atenção humana apenas no que realmente apresenta risco.

---
Feito por Lucas Melo | *Projeto desenvolvido como parte do portfólio técnico em Finanças Corporativas.*
