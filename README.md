# Bhuwan Prasad Dhamala

Machine learning engineer in Busan, South Korea, originally from Nepal.

I build applied AI systems from start to finish: the data pipeline, the model, and the API and interface people use. Most of my projects work with real-world data, from river gauge readings for flood warnings to circuit netlists for PCB routing and mass-spectrometry runs for lab quality control. Long term, I want to work in AI research.

- Machine Learning Engineer (part-time) at [Wellmatix](https://github.com/Wellmatix-Bio), working on AI for drug and materials discovery
- Intelligent Computing student at Dong-Eui University, graduating in 2028
- President of the International Student Council at Dong-Eui Global College
- Currently exploring computer vision, LLMs and AI agents
- Languages: English, Korean, Nepali, Hindi, Urdu, Bengali

## Projects

### [AMHEWS](https://github.com/Bhuwan31/AlarmSystem)

A flood early-warning and evacuation-support system, configurable for any country, with Nepal as the first deployment target. It ingests live readings from 316 river and 513 rain stations run by Nepal's Department of Hydrology and Meteorology, reassesses flood risk every two minutes, and proposes warnings that only authorized officials can issue. Critical alerts need two approvers with MFA, and every approval is written to a hash-chained audit log. The forecasting models (XGBoost and LSTM for river flow, a Double DQN for warning levels) are advisory only; they were trained on 2019-2022 GloFAS and ERA5 data for 24 stations and tested on 2023-2024. An Isolation Forest flags faulty gauge readings.

*Python · FastAPI · PostgreSQL/PostGIS · Next.js · MapLibre · PyTorch · MQTT*

### PCB-AI

Automatic component placement and trace routing for a smartwatch circuit board. It implements five placement methods (heuristic, simulated annealing, PPO, DQN and planar) and five routing methods (A*/MCTS, rip-up and reroute, multilayer 3D A*, PathFinder and FreeRouting), with a FastAPI backend and a Three.js frontend deployed on Hugging Face Spaces. The key finding: the board's hub-and-spoke netlist puts a structural ceiling on what sequential routers can complete.

*Python · FastAPI · Three.js · Hugging Face Spaces*

### [LifeAR](https://github.com/Bhuwan31/LifeAR)

An offline-first mobile app that guides a bystander through emergency first aid. The camera view overlays visual guides for CPR, choking, bleeding and burns, and panic mode counts down three seconds before dialing 119. It also reads emergency phrases aloud in six languages, including Korean and Nepali, and has a CPR training mode that scores compression rate.

*React Native · Expo · JavaScript*

### MYJOBS

A bilingual English and Korean platform for professional services, with role-based access for users, professionals and administrators.

*React · TypeScript · Vite · Tailwind CSS · shadcn/ui · PHP · MySQL*

### [Campus Connect](https://github.com/Bhuwan31/campus_connectv4)

A social network for university students with a post feed, comments, profiles, admin announcements and friend suggestions scored by department, mood and distance. Written in plain PHP and JavaScript without a framework, using bcrypt password hashing and PDO prepared statements.

*JavaScript · PHP · MySQL*

### Other work

- **MSF ScoreCard:** quality-control and readiness scoring for LC-MS (liquid chromatography-mass spectrometry) data, built as a Python package
- **Material Data Card:** validation of engineering materials data

## Stack

- **Programming:** Python, JavaScript, TypeScript, PHP, SQL, C, C++
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, XGBoost, Hugging Face Transformers, OpenCV
- **Backend and databases:** FastAPI, Flask, PostgreSQL/PostGIS, MySQL, Supabase
- **Frontend and mobile:** React, Next.js, Tailwind CSS, Three.js, React Native (Expo)
- **Infrastructure:** Docker, Git, Linux, Google Cloud, Hugging Face Spaces

## Contact

[bhuwandhamala31@gmail.com](mailto:bhuwandhamala31@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bhuwan-prasad-dhamala/) · [Hugging Face](https://huggingface.co/Bhuwan31)
