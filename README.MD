# Automating LinkedIn Post 🤖📰

# crewAI automates my LinkedIn Posts

![Architecture](img/architecture.png)

## Description
This repository contains a crewAI application for generating LinkedIn posts automatically. The crew consists of **three agents**:

1️⃣ LinkedIn Scraper Ninja

It uses a Selenium custom tool to scrape my LinkedIn profile. I need to scrape my posts since I want some examples for the last agent to emulate my writing style. This tool needs some env variables, defined in an .env file (you can see an example [here](.env.example)).

![LinkedInScraper](img/LinkedIn_Scraper.png)

2️⃣ Web Researcher

It fetches relevant information about a given topic. In my case, I chose the recent release of Llama3 by Meta AI, but you can choose whatever you want (you'll need to modify the Tasks and Agents of course ...)

![WebResearch](img/Web_Researcher.png)

3️⃣ Influencer Agent

This agent has to deal with the information gathered by the two previous agents and write a high quality and engaging LinkedIn post emulating my writing style.

![PostCreat](img/Influencer_Agent.png)

---

## Use

**Install dependencies:**

```sh
pip install -r requirements.txt
```

**Run Streamlit application:**

```sh
python main.py
```


