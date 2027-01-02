# Hi, I'm Josu

I build machine learning systems and the software around them. Python is my main language, from training models to building APIs.

**[MSc in Applied AI](https://www.mondragon.edu/en/master-degree-applied-artificial-intelligence)** · Mondragon Unibertsitatea · Class of 2027<br>
Official on-site degree (90 ECTS), in a dual programme with industry.

**AI engineering and software development** · [IKERLAN](https://www.ikerlan.es) · Since October 2025<br>
I design and build DANTE, a digital twin platform for manufacturing: live data, simulation, optimisation and predictive maintenance.

## Technologies

| Area | Tools and languages |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-253347?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-253347?style=flat&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-253347?style=flat) |
| **AI & ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-253347?style=flat&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-253347?style=flat&logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-253347?style=flat&logo=huggingface&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-253347?style=flat&logo=opencv&logoColor=white) ![Optuna](https://img.shields.io/badge/Optuna-253347?style=flat&logo=optuna&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-253347?style=flat&logo=fastapi&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-253347?style=flat&logo=mqtt&logoColor=white) ![WebSockets](https://img.shields.io/badge/WebSockets-253347?style=flat) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-253347?style=flat&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-253347?style=flat&logo=mongodb&logoColor=white) ![InfluxDB](https://img.shields.io/badge/InfluxDB-253347?style=flat&logo=influxdb&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-253347?style=flat&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-253347?style=flat&logo=nextdotjs&logoColor=white) |
| **Infrastructure & MLOps** | ![Docker](https://img.shields.io/badge/Docker-253347?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-253347?style=flat&logo=githubactions&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-253347?style=flat&logo=mlflow&logoColor=white) ![Prefect](https://img.shields.io/badge/Prefect-253347?style=flat&logo=prefect&logoColor=white) |

## Projects

### IKERLAN

- **[DANTE](https://github.com/zJosu/DANTE)** (*Digital twin for ANalytics and real-Time Engineering*) is an industrial IoT platform developed at IKERLAN. Engineers can build a digital twin of an entire plant, from individual machines and production lines to the products they make and the schedules they follow. DANTE connects that model to live sensor data so teams can define their own performance metrics and track them in real time.

  **What happens if the product mix changes?** Teams can simulate alternative production plans, use multi-objective optimization to find promising schedules and compare the trade-offs before changing anything on the factory floor.

  My work spans simulation, optimization and predictive maintenance, where I’m evaluating time series foundation models against models trained for specific tasks.

  *The source code for my work at IKERLAN is confidential and isn't published here.*

### MSc in Applied AI · Mondragon Unibertsitatea

- **[Hybrid Microgrid Optimization](https://github.com/zJosu/hybrid-microgrid-optimization)** is a team project that combines energy forecasting and agent negotiation to manage a simulated microgrid. The demo shows how changing solar irradiance affects predicted power output, with SHAP values explaining the prediction. [Watch the demo](https://github.com/user-attachments/assets/f17e1e7e-52d9-4f47-98e5-a801680e41f7) · [Research poster](https://github.com/user-attachments/files/37101504/POSTER_Reto04_Grupo04.pdf)

- **[Reinforcement Learning (RL) on Flappy Bird](https://github.com/zJosu/rl-optuna-benchmark)** compares Optuna-tuned PPO against the Stable-Baselines3 defaults across 20 independent seeds per configuration. Tuning showed no measurable advantage. [Watch the demo](https://github.com/user-attachments/assets/98ba0057-ee5b-48f1-b062-b160307ea80a)

- **[Explainable Deepfake Detection](https://github.com/zJosu/explainable-deepfake-detection)** adapts M2F2-Det (CVPR 2025, credited to its authors) to detect and explain AI-generated faces. It diagnoses why the released model labels diffusion faces as real, retrains on them and adds Grad-CAM; the README states that the 100 % validation score likely reflects overfitting. PyTorch, CLIP, Colab. A Machine Learning II project, in a team of two. [Watch the demo](https://github.com/user-attachments/assets/1a7f36f0-02fb-4ee3-ab17-c6c9598e7b15)

### Personal projects

- **[Clipper](https://github.com/zJosu/clipper)** is a local-first video editor that turns long recordings into captioned vertical clips. [Watch the demo](https://github.com/user-attachments/assets/3ae7d5ec-5f34-4d58-bb5f-32b7b26c87e8)

  I built a **FastAPI** pipeline that transcribes speech with **Whisper** and uses a local LLM via **Ollama** to identify highlights in the transcript. It combines the model’s suggestions with scene changes, face detections and audio cues to rank clips and explain each score. Users can review the suggestions in a Next.js editor before exporting with FFmpeg.

  Speaker diarization and face tracking keep the active speaker in frame as the conversation shifts. If the LLM is unavailable, Clipper can still use vocal emphasis to time on-screen graphics.

- **[World Cup Pool](https://github.com/zJosu/world-cup-pool)** is a prediction game for the 2026 World Cup among friends. Automatic scoring written as pure, tested functions, leaderboard and admin panel. Next.js, TypeScript, Supabase, Vitest. [Watch the demo](https://github.com/user-attachments/assets/fa6bf4b6-370e-41e6-a8a5-a9d7a2331a19)

### Bachelor’s thesis · UPV/EHU

- **[Pump Station Modeling Tool](https://github.com/zJosu/pump-station-modeling-tool)** is a desktop app to model pumping stations and check cavitation (NPSH) as pipes, pumps and valves change. Python, CustomTkinter, Matplotlib. [Watch the demo](https://github.com/user-attachments/assets/da748242-e0b0-4df2-a669-018296cfad42)

## Contact

[LinkedIn](https://www.linkedin.com/in/Josuzabala)
