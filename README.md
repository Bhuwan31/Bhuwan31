# Bhuwan Prasad Dhamala

Machine learning engineer in Busan, South Korea, originally from Nepal. I study Intelligent Computing at Dong-Eui University (graduating 2028), where I'm the elected International Student President. I speak English, Korean, Nepali, Hindi, Urdu and Bengali.

I build applied AI systems from start to finish: the data pipeline, the model, and the API and interface people use. Most of my projects work with real-world data, from river gauge readings for flood warnings to circuit netlists for PCB routing and mass-spectrometry runs for lab quality control. Right now I'm exploring computer vision, LLMs and AI agents, and long term I want to work in AI research.

## Experience

### Machine Learning Engineer · [Wellmatix](https://github.com/Wellmatix-Bio)
*Jun 2026 – present · Part-time, remote*

Build pipelines for the company's machine learning projects in drug and materials discovery, and integrate and test their API endpoints.

### International Student President · Dong-Eui University
*Mar 2026 – present · Busan*

Elected to represent all international students at Dong-Eui Global College. Coordinated their participation in a Busan city festival connected to the Busan One Asia Festival: made the posters, QR codes and slides, and handled the Korean-language applications.

### Marketing Executive · Metalogic Software Pvt. Ltd.
*May 2024 – Nov 2026 · Contract, Nepal*

Worked as the bridge between customers and the development team, turning client needs into clear requirements for developers.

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

## Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,ts,js,php,cpp,c" alt="Python, TypeScript, JavaScript, PHP, C++, C" /></td>
  </tr>
  <tr>
    <td><b>Machine learning</b></td>
    <td><img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv" alt="PyTorch, TensorFlow, scikit-learn, OpenCV" /></td>
  </tr>
  <tr>
    <td><b>Backend and databases</b></td>
    <td><img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,mysql,supabase" alt="FastAPI, Flask, PostgreSQL, MySQL, Supabase" /></td>
  </tr>
  <tr>
    <td><b>Frontend and mobile</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,threejs,vite,html,css" alt="React and React Native, Next.js, Tailwind CSS, Three.js, Vite, HTML, CSS" /></td>
  </tr>
  <tr>
    <td><b>Tools and cloud</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,linux,gcp,vscode" alt="Docker, Git, GitHub, GitHub Actions, Linux, Google Cloud, VS Code" /></td>
  </tr>
</table>

I also work with Hugging Face Transformers, XGBoost, PostGIS, MapLibre, Expo and MQTT.

## Contact

[bhuwandhamala31@gmail.com](mailto:bhuwandhamala31@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bhuwan-prasad-dhamala/) · [Hugging Face](https://huggingface.co/Bhuwan31)
