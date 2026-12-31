# Hi, I'm Josu

I build machine learning systems and the software around them. Python is my main language, from training models to building APIs.

**[MSc in Applied AI](https://www.mondragon.edu/en/master-degree-applied-artificial-intelligence)** · Mondragon Unibertsitatea · Class of 2027<br>
Official on-site degree (90 ECTS), in a dual programme with industry.

**AI engineering and software development** · [IKERLAN](https://www.ikerlan.es) · Since October 2025<br>
I design and build DANTE, a digital twin platform for manufacturing: live data, simulation, optimisation and predictive maintenance.

## Projects

- **[DANTE](https://github.com/zJosu/DANTE)** (*Digital twin for ANalytics and real-Time Engineering*) is an industrial IoT platform developed at IKERLAN. Engineers can build a digital twin of an entire plant, from individual machines and production lines to the products they make and the schedules they follow. DANTE connects that model to live sensor data so teams can define their own performance metrics and track them in real time.

  **What happens if the product mix changes?** Teams can simulate alternative production plans, use multi-objective optimization to find promising schedules and compare the trade-offs before changing anything on the factory floor.

  My work spans simulation, optimization and predictive maintenance, where I’m evaluating time series foundation models against models trained for specific tasks.

  *The source code for my work at IKERLAN is confidential and isn't published here.*

- **[Clipper](https://github.com/zJosu/clipper)** is a local-first video editor that turns long recordings into captioned vertical clips. [Watch the demo](https://github.com/zJosu/clipper#readme)

  I built a **FastAPI** pipeline that transcribes speech with **Whisper** and uses a local LLM via **Ollama** to identify highlights in the transcript. It combines the model’s suggestions with scene changes, face detections and audio cues to rank clips and explain each score. Users can review the suggestions in a Next.js editor before exporting with FFmpeg.

  Speaker diarization and face tracking keep the active speaker in frame as the conversation shifts. If the LLM is unavailable, Clipper can still use vocal emphasis to time on-screen graphics.
- **[world-cup-pool](https://github.com/zJosu/world-cup-pool)**: prediction game for the 2026 World Cup among friends. Automatic scoring written as pure, tested functions, leaderboard and admin panel. Next.js, TypeScript, Supabase, Vitest.
- **[rl-optuna-benchmark](https://github.com/zJosu/rl-optuna-benchmark)**: does tuning PPO with Optuna beat Stable-Baselines3 defaults on FlappyBird? A small, honest benchmark with bootstrap CIs, Mann-Whitney tests and MLflow tracking. The README reports the limitations.
- **[explainable-deepfake-detection](https://github.com/zJosu/explainable-deepfake-detection)**: adapts M2F2-Det (CVPR 2025, credited to its authors) to detect and explain AI-generated faces. It diagnoses why the released model labels diffusion faces as real, retrains on them and adds Grad-CAM; the README states that the 100 % validation score likely reflects overfitting. PyTorch, CLIP, Colab. A Machine Learning II project, in a team of two.
- **[pump-station-modeling-tool](https://github.com/zJosu/pump-station-modeling-tool)**: desktop app from my engineering thesis to model pumping stations and check cavitation (NPSH) as pipes, pumps and valves change. Python, CustomTkinter, Matplotlib.

## Contact

[LinkedIn](https://www.linkedin.com/in/Josuzabala)
