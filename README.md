# Megavath Charan
**Robotics & AI Evaluation Engineer · Hyderabad, India**

I work on two questions: how can a robot use visual information to move through its environment, and how can we tell whether its controller or an AI-generated solution actually works? This portfolio documents projects from my résumé. The reported results refer to the original work.

## Digital imaging and computer vision

### NeRF for Robotic Navigation · 2023
I used Instant-NGP reconstructions as environments in MuJoCo and built dense occupancy maps for simulated quadruped navigation. The reconstruction supplied scene geometry, while the occupancy map represented space the robot needed to avoid. The simulated navigation project achieved 97% obstacle avoidance.

### Aerial object detection · DRDO · May–July 2020
I developed an object detector with PyTorch, OpenCV, and spatial attention. The project measured both detection performance and inference time. The detector achieved 94.3% mean average precision. TensorRT INT8 optimization delivered 11 ms inference and a 4.4× speedup.

## Robotics and control

### Humanoid Motion Imitation · 2022
I developed a DeepMimic-style controller for a 28-degree-of-freedom humanoid performing backflips and recovery movements. Curriculum learning reduced training time from 120 hours to 38 hours on eight A100 GPUs.

### Locomotion and robotic manipulation · Robotics & AI Lab, IIT Kharagpur
I trained MuJoCo humanoid controllers using PPO and SAC. A biped learned terrain traversal in three million training steps. In a separate manipulation project, I randomized simulated conditions and deployed learned policies through ROS2 to a six-degree-of-freedom arm. The reported sim-to-real gap fell by 38%.

### Control benchmarks · Alignerr · 2025
I built more than 20 MuJoCo/Python evaluation environments spanning subsea inspection, locomotion, magnetic levitation, and autonomous docking. Deterministic scoring and fault-injection tests compared reference controllers with submitted solutions. Reference controllers scored 1.000, while model submissions scored 0.10–0.40. GitHub Actions ran pre-merge checks and recorded SHA-256 artifacts.

## AI evaluation and data quality

### CodeJudge · 2023
I built scoring rubrics for correctness, efficiency, security, and style, calibrated against more than 10,000 human annotations. The evaluation combined Semgrep static analysis with AFL++ fuzz testing to assess submitted code.

### Technical model evaluation · Mercor · May 2026–present
I review generated code and technical explanations for correctness, reasoning, clarity, and instruction adherence. I compare responses against scoring rubrics and document errors and corrective feedback across programming, machine learning, and cybersecurity.

### Multilingual data quality · GlobalDataNet · 2023
I processed 2 TB of text and code across more than 40 languages and structured quality checks for 50 annotators. Inter-annotator agreement reached 0.89.

## Additional applied research

| Project | Contribution |
| --- | --- |
| Equity modeling and financial text analysis · IIT Kharagpur, 2022–2023 | Built a gradient-boosting model across 15 fundamentals using five years of NSE data, with a reported Sharpe ratio of 1.87. Built a FinBERT pipeline for corporate filings. |
| Security alert triage · Remote InfoSec clients, September 2022–present | Implemented ML-assisted Splunk/ELK alerting that reduced false positives by over 62%. Developed evaluation rubrics and trained annotators. |
| AI safety evaluation · Independent / Remote AI Labs, June 2021–2023 | Evaluated context manipulation and prompt injection, documented 14 failure patterns, and produced severity and mitigation reports adopted by two labs. |

## Education and credentials

| Qualification | Institution | Dates |
| --- | --- | --- |
| Ph.D., Vision & Intelligent Systems | Indian Institute of Technology Kharagpur | 2016–2020 |
| B.Tech., Electronics & Electrical Communication Engineering · CGPA 9.4/10 | Indian Institute of Technology Kharagpur | 2011–2016 |
| Intermediate (MPC) | Narayana Junior College, Madhapur | 2009–2011 |
| SSC (Grade 10) | School of Excellence, Khammam | 2008–2009 |

Credentials include the Udacity/NVIDIA Deep Reinforcement Learning Nanodegree (2023), TensorFlow Developer Certificate (2021), OSCP (2021), and NPTEL Elite+Gold in Deep Learning from IIT Madras (2020).

Recognition includes Codeforces Grandmaster (peak rating 2714), third place at the ICPC Asia Kolkata Regional (2023), and a top-50 finish at the HackTheBox University CTF (2023).

**Tools and research methods** · Python, C++17/20, PyTorch, OpenCV, MuJoCo, ROS2, Gazebo, Isaac Gym, Git, CMake, Docker, GitHub Actions, RLHF, nonlinear dynamics, Lyapunov stability, safe reinforcement learning, stochastic control, signal temporal logic, and system identification.

**Contact** · charanmegavth01@kgpian.iitkgp.ac.in · charanmegavath.dev
