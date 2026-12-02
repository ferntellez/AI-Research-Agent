<img width="1919" height="1031" alt="Screenshot 2026-11-30 002219" src="https://github.com/user-attachments/assets/58ca878f-330f-4747-ac3e-866de6e508fd" />
<img width="1919" height="1033" alt="Screenshot 2026-11-30 002237" src="https://github.com/user-attachments/assets/52467bde-de42-40d8-a543-f0bc785e0f27" />
<img width="1919" height="1026" alt="Screenshot 2026-11-30 002259" src="https://github.com/user-attachments/assets/c19f1029-aaee-4900-a959-330aecc3ce12" />
<img width="1919" height="1026" alt="Screenshot 2026-11-30 002318" src="https://github.com/user-attachments/assets/14a0cfb2-c06e-490c-860f-c1402e245e2f" />
<img width="1919" height="1033" alt="Screenshot 2026-11-30 002355" src="https://github.com/user-attachments/assets/db07a17f-5ccc-49aa-8c46-08f914ff3df1" />
<img width="1919" height="1031" alt="Screenshot 2026-11-30 002412" src="https://github.com/user-attachments/assets/05ccbb61-b315-4108-a132-f26dbd26c6dc" />


Autonomous Research Agent:
An AI agent that researches any topic and produces a cited markdown report using iterative refinement.

How it works:
1. Planner - breaks the topic into sub-questions and search queries
2. Gather loop - searches the web via Tavily and scrapes source pages
3. Synthesizer - compiles evidence into a structured report with citations
4. Gap checker - identifies missing coverage and triggers follow-up research
5. Repeats up to 3 iterations until the report is comprehensive



Tech stack:
LLM: Groq (openai/gpt-oss-120b)

Web search: Tavily API

Scraping: BeautifulSoup4

Vector memory: ChromaDB

Language: Python 3.12



Setup:
git clone (https://github.com/ferntellez/AI-Research-Agent.git)
cd research-agent
python -m venv venv
venv\\Scripts\\Activate.ps1
pip install -r requirements.txt


Usage:
python main.py "Your research topic here"


Sample output:
Reports are saved as markdown files with inline citations.



Example topics:
"The current state of AI in 2026"
"The impact of quantum computing on cybersecurity"
