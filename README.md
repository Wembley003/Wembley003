# Wembley Emmanuel Ibarra Tepato

**Credit Risk & Data Analyst — Balance Risk Specialist, Bancomext (Mexico City)**

I turn credit portfolios into decisions a committee can defend: expected loss, delinquency migration, fraud rules, and dashboards that show where the risk is concentrated — with the numbers reproducible, not asserted.

**Proof, not promises:** the same 50,000-loan LendingClub portfolio (2007–2018, real public data) is measured across my credit engine, ETL and agent projects, and the numbers agree — **EAD $721,548,750 · Expected Loss $67.7M · weighted PD 20.29% · observed default 19.41%**. My credit-risk dashboard is live, my Monte Carlo pricer reproduces Black-Scholes (call 10.4565 vs 10.4506), my SPY backtester runs on 20 years of real market data, and my Spring Boot scoring API reproduces the Python scorecard exactly (623/315 on the reference cases), with CI green.

## Featured work

| Project | What it proves | Stack |
|---|---|---|
| [Credit Risk Portfolio Dashboard](https://github.com/Wembley003/credit-risk-portfolio-dashboard) — [live site](https://wembley003.github.io/credit-risk-portfolio-dashboard/) | A credit portfolio you can explore: EL = PD × LGD × EAD by segment, Markov roll rates, IFRS 9 stages, EAD $5,372,000,413 MXN | TypeScript, React, Node/Express, Vitest |
| [spark-credit-risk-etl](https://github.com/Wembley003/spark-credit-risk-etl) | Bronze → Silver → Gold ETL with a validation gate; Spark and pandas twins agree to the cent | PySpark, Python, Parquet |
| [credit-risk-agent-adk](https://github.com/Wembley003/credit-risk-agent-adk) | An AI agent that answers portfolio questions in Spanish — the numbers come from Python tools, never from the model | Google ADK, Gemini, Python |
| [azure-data-lake-credit-risk](https://github.com/Wembley003/azure-data-lake-credit-risk) | The same pipeline on ADLS Gen2, tested without a subscription | Azure, Python |
| [quant-monte-carlo-pricer](https://github.com/Wembley003/quant-monte-carlo-pricer) | Option pricing from scratch, validated against Black-Scholes, Greeks and implied volatility | Python, NumPy, SciPy |
| [quant-signal-backtester](https://github.com/Wembley003/quant-signal-backtester) | 50/200 signal on 20 years of real SPY data, with costs, slippage and walk-forward validation | Python, pandas |
| [credit-risk-scoring-api-java](https://github.com/Wembley003/credit-risk-scoring-api-java) | The Python scorecard rebuilt as a Spring Boot API: same scores (623/315) on the reference cases, PD and expected loss per request, IFRS 9 stages, 18/18 tests green, CI passing | Java 17, Spring Boot, Maven |
| [catman-beverages-lakehouse-powerbi](https://github.com/Wembley003/catman-beverages-lakehouse-powerbi) | Category management on a Databricks medallion lakehouse feeding a 4-page Power BI dashboard: Brand 6 holds 45.39% value share, losing 0.53 pp while the category grows +11.35% | Azure Databricks, Delta Lake, Power BI, Python |
| [telecom-video-streaming-analytics](https://github.com/Wembley003/telecom-video-streaming-analytics) | 4,038 streaming events across 3,675 households: 98.1% Smart TV, telenovelas drive 46.4% of watch time | Python, SQL, Excel |
| [inegi-enadid-2018-sociodemographic-analytics](https://github.com/Wembley003/inegi-enadid-2018-sociodemographic-analytics) | INEGI ENADID 2018 microdata verified against official tables: 82.05% postpartum checkup, 92.13% breastfeeding, TGF 2.07 | R, Python, INEGI microdata |
| [ocr-document-extraction](https://github.com/Wembley003/ocr-document-extraction) | Document extraction from Mexican invoices/receipts: 24/24 fields correct, 30 tests green | Python, Tesseract, OpenCV |
| [nlp-text-classification](https://github.com/Wembley003/nlp-text-classification) | Spanish sentiment classification: TF-IDF baseline F1 0.53 beats Keras F1 0.50, 17 tests green | Python, TensorFlow, spaCy, NLTK |

## Day job & background

- **Balance Risk Specialist (eventual), Bancomext** — since October 2026. Balance-sheet and credit risk: the same work I publish here.
- **BSc Physics, UAM Iztapalapa** (8.9/10, 2024) · **MSc Physics, UAM** (candidate, 100% of credits) · **BSc Mathematics, UNAM** (in progress) · **Financial Engineering Specialization, UNAM–PUEI** (from February 2027).
- **Stack:** SQL · Python · PySpark · Java (Spring Boot) · Azure · Databricks · Power BI (DAX, star schema) · R · Git/GitHub.

## Consultoría — riesgo de crédito para cajas populares, SOFOMs y fintechs

Hago en Bancomext lo mismo que ofrezco aquí: medir el riesgo de crédito con modelos que se pueden explicar en un comité. No vendo una caja negra: entrego el modelo, el código y el tablero, para que tu equipo lo opere sin depender de mí.

- **Diagnóstico — $25,000–$40,000 MXN:** revisión de la cartera (morosidad, cosechas, concentración), scorecard piloto, tablero Power BI con alertas tempranas, y reporte de 1 página con 5 hallazgos y 5 acciones. Entrega en 2 semanas. Anticipo del 50%.
- **Proyecto completo — $60,000–$120,000 MXN:** todo lo del diagnóstico, más scorecard calibrado y documentado para comité de crédito, provisión de pérdida esperada (ECL) bajo IFRS 9, pipeline Bronze → Silver → Gold, tablero Power BI en producción, capacitación al equipo y manual de monitoreo mensual. Entrega en 2–4 semanas, con 30 días de acompañamiento. Anticipo del 50%.

Precios en MXN, más IVA. El alcance exacto y el precio final se fijan en una llamada de 30 minutos sin costo.

## Contact

- wembleibarra@gmail.com
- [linkedin.com/in/wembley-ibarra](https://www.linkedin.com/in/wembley-ibarra)
- [github.com/Wembley003](https://github.com/Wembley003)
