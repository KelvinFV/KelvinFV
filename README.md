# Kelvin Fernandes Veloso

Desenvolvedor backend com foco em dados, bacharel em Ciência da Computação pela UFV. Construo APIs e fluxos de dados que continuam corretos quando algo dá errado: arquivo repetido, linha inválida ou dois pedidos ao mesmo tempo.

Busco uma vaga de **Desenvolvedor Backend Júnior** ou **Analista de Dados Júnior**.

## Projetos em destaque

| Projeto | O que faz | Stack |
| --- | --- | --- |
| [PayFlow](https://github.com/KelvinFV/payflow) | Carteira digital com transferências instantâneas: livro-razão de partidas dobradas, Idempotency-Key, bloqueio sem deadlock, outbox com Kafka e CPF cifrado. 143 testes com PostgreSQL e Kafka reais. | Java, Spring Boot, Kafka, PostgreSQL, React |
| [CashFlow](https://github.com/KelvinFV/cashflow-api) | Finanças pessoais: importa extratos CSV com prévia e detecção de duplicatas, categoriza por regras e mostra orçamentos, metas e relatórios em SQL. 1.320 testes no backend e 874 no frontend. | Java, Spring Boot, PostgreSQL, React, TypeScript |
| [DataFlow API](https://github.com/KelvinFV/dataflow-api) | Recebe vendas em CSV, valida cada linha, grava no PostgreSQL e entrega indicadores e alertas por API, CLI e dashboard. Reenviar o mesmo arquivo não duplica a receita. | Python, FastAPI, PostgreSQL, React, Docker |
| [StockFlow API](https://github.com/KelvinFV/stockflow-api) | Estoque e pedidos com autenticação JWT. Dois pedidos simultâneos não vendem a mesma unidade, com 22 testes em PostgreSQL real. | Java, Spring Boot, Spring Security, Flyway |
| [Inflação no Brasil](https://github.com/KelvinFV/inflacao-ipca) | Extrai o IPCA do IBGE e dados do Banco Central por API, confere os números entre as fontes e mostra no Power BI do índice geral até o subitem, com Focus e juro real. 644.827 linhas e 37 testes. | Python, DuckDB, Power BI, DAX |
| [Combustíveis ANP](https://github.com/KelvinFV/combustiveis-anp) | Pipeline com 24 meses de preços da ANP e painéis em Power BI (7 páginas, 27 medidas DAX) e Streamlit. | Python, DuckDB, Power BI, Streamlit |

## Pesquisa

No TCC, testei se modelos de NLP treinados para detectar cyberbullying em algumas plataformas funcionam em outra que nunca viram (183.557 mensagens, TF-IDF e BERT). O melhor F1 no próprio domínio foi 0,897, e o resultado caiu bastante em plataformas desconhecidas.

## Ferramentas

- **Backend:** Java, Spring Boot, Spring Security, Python, FastAPI, APIs REST, JWT
- **Dados:** SQL, PostgreSQL, Power BI, DAX, DuckDB, Pandas, scikit-learn, BERT
- **Qualidade e infraestrutura:** JUnit, pytest, Docker, GitHub Actions, Git, Linux

## Contato

[Portfólio](https://kelvinfv.github.io) · [LinkedIn](https://www.linkedin.com/in/kelvin-veloso-838533269/) · kelvinfernandesfv@gmail.com
