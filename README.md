<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=gradient&customColorList=6,11,20&text=AMAY%20MISHRA&fontAlign=50&fontAlignY=37&fontSize=52&fontColor=ffffff&desc=AI%2FML%20Engineer%20%7C%20Agentic%20Systems%20%7C%20Full-Stack&descAlign=50&descAlignY=57&descSize=18&animation=fadeIn" width="100%"/>

<a href="https://github.com/amaymishra1104">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=A78BFA&center=true&vCenter=true&width=650&lines=Building+AI+agents+that+don't+trust+their+own+model;RAG+pipelines+%7C+Security-first+architecture;Kaggle+Expert+%C2%B7+Top+~3%25+Globally" alt="Typing SVG" />
</a>

<p>
  <a href="https://github.com/amaymishra1104"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/amay-mishra-419766331"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:amaymishra1104@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://amaymishra1104.github.io/Portfolio"><img src="https://img.shields.io/badge/Portfolio-FF6B6B?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
</p>

<img src="https://komarev.com/ghpvc/?username=amaymishra1104&label=PROFILE%20VIEWS&color=a78bfa&style=for-the-badge"/>

</div>

<img src="https://raw.githubusercontent.com/andreiglingeanu/andreiglingeanu/main/rainbow-line.gif" width="100%" height="5px">

## 🧑‍💻 About Me

> Final-year **B.Tech CSIT** student @ Acropolis Institute of Technology and Research (graduating 2027) · based in **Bengaluru** 🇮🇳

🔬 **May–Jul 2026** — AI/ML Research Intern @ **IIT Ropar**, conducting applied ML research under faculty supervision: model design, experimentation, and benchmarking across architectures and hyperparameter configurations.

🎗️ **2025–2026** — District Club Service Director, **Rotaract International District 3040**

I like building systems where the hard part isn't *"can an LLM do this"* but *"what happens when the model is wrong, adversarial input arrives, or two requests race each other."* That thread runs through the projects below — an agent whose tool calls get overwritten by a trusted server before execution, a chatbot that refuses to answer outside its own knowledge base, and a retail assistant with a RAG pipeline built from scratch.

<table>
<tr>
<td valign="top" width="50%">

**🎓 Certifications**
- 🟠 AWS Certified AI Practitioner *(Jun 2026)*
- 🔴 Oracle OCI Data Science Professional *(Oct 2025)*
- 🟢 NVIDIA Fundamentals of Deep Learning *(Apr 2026)*

</td>
<td valign="top" width="50%">

**🏆 Achievements**
- 🥇 Kaggle Dataset Expert — **#298 / 10,800+**
- 🥈 4th Place, HackWise Hackathon *(IIM Indore)*
- 🚀 Amazon ML Hackathon · AI Manthan · Ethos

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/andreiglingeanu/andreiglingeanu/main/rainbow-line.gif" width="100%" height="5px">

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 💳 [AgentPay](https://github.com/amaymishra1104/agentpay-ai)
<img src="https://img.shields.io/badge/Razorpay%20Buildathon%202026-0C2340?style=flat-square&logo=razorpay&logoColor=white"/> <img src="https://img.shields.io/badge/125%20Tests%20Passing-brightgreen?style=flat-square"/>

Treats the LLM as an **untrusted reasoning engine** — every tool call it emits gets intercepted server-side, and identity fields (`customer_id`, `cart_id`) are forcefully overwritten with verified session state *before* execution.

- 🛒 LangGraph shopping agent · 113-SKU catalog · persistent cart/conversation state
- 🔐 HMAC-SHA256 payment verification (constant-time comparison)
- ⚔️ 14-vector adversarial suite — cross-customer access rejected `403` even when the LLM is prompted to forge another customer's ID

`FastAPI` `Next.js 15` `LangGraph` `Razorpay SDK`

</td>
<td width="50%" valign="top">

### 🎙️ [Hire.IQ](https://github.com/amaymishra1104/Hire.IQ)
<img src="https://img.shields.io/badge/Live%20Demo-success?style=flat-square&logo=vercel"/>

Multi-agent AI interview simulator on Google Gemini — three cooperating agents over SSE streams: question generator, answer evaluator, and an adaptive follow-up agent.

- 📄 Resume-aware questions, parsed client-side — no server storage
- 💻 Live coding round with Monaco editor + multi-language execution
- 🎤 Two-way voice: Deepgram STT + ElevenLabs/Web Speech TTS

`Next.js 16` `Gemini` `Clerk` `MongoDB` `Deepgram`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛍️ [LuLu AI Assistant](https://github.com/amaymishra1104/lulu-ai-assistant)
<img src="https://img.shields.io/badge/Custom%20RAG%20Pipeline-9333EA?style=flat-square"/>

A retail support agent built around a **hand-rolled RAG pipeline** — chunking, embedding, vector store, and retrieval are each their own module, not one managed call.

- 🧩 Task-routed agents (`orderAgent`, `offersAgent`, `storeAgent`)
- ⚡ Groq for fast inference, Gemini as fallback

`Node.js` `Express` `LangChain` `Groq SDK`

</td>
<td width="50%" valign="top">

### 🤖 [AgentHub](https://github.com/amaymishra1104/agenthub-ai)
<img src="https://img.shields.io/badge/RAG%20%2B%20pgvector-2563EB?style=flat-square"/>

Full-stack platform for custom AI sales agents — RAG-grounded answers from a business's own documents instead of hallucinated ones.

- 🔒 Ownership-checked REST endpoints via Supabase Auth
- 🔎 HuggingFace embeddings + pgvector similarity search + Groq inference

`Next.js 16` `Supabase` `pgvector` `HuggingFace`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏙️ [CivicAI](https://github.com/amaymishra1104/CivicAI)
<img src="https://img.shields.io/badge/Computer%20Vision%20%2B%20NLP-16A34A?style=flat-square"/>

Full-stack civic-issue reporting platform — photo + GPS submissions classified by computer vision, scored for severity, and auto-routed to the right department.

- 📍 Interactive issue heatmaps (Leaflet/OpenStreetMap)
- 💬 WhatsApp reporting channel via Twilio
- 🧱 Three independently deployable services

`React` `Node/Express` `FastAPI` `Google Vision`

</td>
<td width="50%" valign="top">

### 📦 [Smart Pricing Predictor](https://github.com/amaymishra1104/amazon-smart-pricing-predictor)
<img src="https://img.shields.io/badge/Amazon%20ML%20Challenge%202025-FF9900?style=flat-square&logo=amazon&logoColor=white"/>

Predicts product prices from multimodal data (images, text, tabular) **without external price lookups** — ensemble of RF, XGBoost, and LightGBM.

- 📊 TF-IDF text features + automatic brand extraction
- 🌐 Shipped as a Flask app, not just a notebook

`Python` `XGBoost` `LightGBM` `Flask`

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/andreiglingeanu/andreiglingeanu/main/rainbow-line.gif" width="100%" height="5px">

## 🛠️ Tech Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=python,javascript,typescript,java,sql,react,nextjs,nodejs,express,fastapi,tailwind,mongodb,postgres,docker,git,github,linux"/>
</p>

<p align="center">
<img src="https://img.shields.io/badge/XGBoost-EB0028?style=flat-square"/>
<img src="https://img.shields.io/badge/BERT-FFCC4D?style=flat-square"/>
<img src="https://img.shields.io/badge/LangChain%2FLangGraph-1C3C3C?style=flat-square"/>
<img src="https://img.shields.io/badge/RAG-9333EA?style=flat-square"/>
<img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
</p>

<img src="https://raw.githubusercontent.com/andreiglingeanu/andreiglingeanu/main/rainbow-line.gif" width="100%" height="5px">

## 📊 GitHub Activity

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=amaymishra1104&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&cache_seconds=1800"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=amaymishra1104&layout=compact&theme=tokyonight&hide_border=true&cache_seconds=1800"/>
</div>

<div align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=amaymishra1104&theme=tokyonight&hide_border=true"/>
</div>

<div align="center">
<img src="https://github-profile-trophy.vercel.app/?username=amaymishra1104&theme=tokyonight&no-frame=true&row=1&column=6"/>
</div>

> **Cards not loading?** These pull from free, shared community services (Vercel/Heroku-hosted), which occasionally rate-limit or go down — it's not this file. Wait a minute and refresh; if a specific card stays broken for more than a day, that service is likely down and the fix is switching its theme/host, not the surrounding markdown.

<img src="https://raw.githubusercontent.com/andreiglingeanu/andreiglingeanu/main/rainbow-line.gif" width="100%" height="5px">

<p align="center">
📫 <a href="mailto:amaymishra1104@gmail.com">amaymishra1104@gmail.com</a> · 🔗 <a href="https://www.linkedin.com/in/amay-mishra-419766331">LinkedIn</a> · 🌐 <a href="https://amaymishra1104.github.io/Portfolio">Portfolio</a>
</p>
