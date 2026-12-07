# NBA GPT Assistant

A serverless question-and-answer chatbot about NBA players, teams and history. Team project.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square)

## Architecture

```
Streamlit app -> API Gateway (POST /ask) -> Lambda -> OpenAI (gpt-4o-mini)
                                                  
Data pipeline: ingest -> S3 (raw) -> curate -> S3 (Parquet) -> Athena
```

## Layout

| Path | What it is |
|---|---|
| `src/etl/` | Data ingestion and conversion |
| `src/features/` | Curated player and team tables |
| `src/dashboard/` | Athena queries and dashboard |
| `src/app/app.py` | Chat interface |

![Athena analytics](scrren_shot_pics/NBA_Analytics_from_aws_abthena.png)

## Run locally

```bash
pip install streamlit requests pandas boto3 python-dotenv
cp .env.example .env     # fill in your AWS settings
streamlit run src/app/app.py
```

Point `API_URL` in `src/app/app.py` at your own API Gateway endpoint.

---

By [Vishal Fulsundar](https://github.com/vishalgwu) · [Portfolio](https://vishalgwu.github.io/vishal-portfolio/) · [LinkedIn](https://www.linkedin.com/in/vishalfulsundar/)
