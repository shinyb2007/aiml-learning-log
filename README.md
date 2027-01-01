# AIML Learning Log — Shreeya Routray

B.Tech Mechanical & Smart Manufacturing Engineering, VSSUT Burla · Even Semester 2026-27  
**Reg No:** `2502190005` · **GitHub:** [`@shinyb2007`](https://github.com/shinyb2007)

---

## Winter Pre-Training (14 Dec 2026 – 3 Jan 2027)

| Day | Date | Repo | One thing I learnt |
| :--- | :--- | :--- | :--- |
| 1 | — | [`microsoft/ML-For-Beginners`](https://github.com/microsoft/ML-For-Beginners) | Stats explains past data and relationships; ML trains models to predict patterns on new data. |
| 2 | — | [`googlecreativelab/teachablemachine-community`](https://github.com/googlecreativelab/teachablemachine-community) | Built a 2-class image classifier (~30 images/class) on [Teachable Machine](https://teachablemachine.withgoogle.com) and saw how background, lighting, and angle changes easily bias predictions. |
| 3 | — | [`afshinea/stanford-cs-229-machine-learning`](https://github.com/afshinea/stanford-cs-229-machine-learning) | Bias vs. variance using a petrol engine analogy: underfitting = fixed carburetor setting; overfitting = tuning for one test rig's fuel/weather only. |
| 4 | — | [`scikit-learn/scikit-learn`](https://github.com/scikit-learn/scikit-learn) | Picked *Recognizing hand-written digits* from the gallery; lathe analogy: `fit()` = training the setup on scrap to lock in offsets/feed rate, `predict()` = running a fresh billet. |
| 5 | Mon 28 Dec | [`trekhleb/homemade-machine-learning`](https://github.com/trekhleb/homemade-machine-learning) | Checked the microchip QC *Logistic Regression (non-linear boundary)* demo; *ghar ka khana* (from scratch) teaches math & debugging, while libraries belong in factories for speed & reliability. |
| 6 | Tue 29 Dec | [`rougier/numpy-100`](https://github.com/rougier/numpy-100) | Solved `#1–#10` in Colab; neatest one-liner: `np.nonzero([1, 2, 0, 0, 4, 0])[0]` — unpacks the tuple to pull out `[0 1 4]` directly as a clean index array. |
| 7 | Wed 30 Dec | [`dair-ai/ML-YouTube-Courses`](https://github.com/dair-ai/ML-YouTube-Courses) | Curated free university ML lecture series — swapping one web-series episode this week for a lecture. |
| 8 | Thu 31 Dec | [`TheAlgorithms/Python`](https://github.com/TheAlgorithms/Python) | Skimmed `machine_learning/decision_tree.py` (first 30 lines: node depth, min leaf size, MSE scorecard) and built a text decision tree for *"Should I attend the 8 AM class?"* using attendance %, remaining bunk buffer, mood, and boredom. |
| 9 | Fri 01 Jan | [`dmlc/xgboost`](https://github.com/dmlc/xgboost) | Read the README intro (`GBDT` = Gradient Boosted Decision Trees) and mapped bagging (mass-bunk majority vote) vs. boosting (attending regularly after getting caught with negative attendance for proxy). |

---

## Jobs Progress (00–10)

- [x] **Job 00 — Base Camp:** GitHub profile & repo setup
- [x] **Job 01 — Image Classifier:** Trained Pen/Coin/Eraser model on Teachable Machine
- [x] **Job 02 — Robot Path Planning:** Compared Dijkstra vs. A* search in `PythonRobotics`
- [x] **Job 03 — Textbook Search Algorithms:** Compared BFS vs. A* on the Romania map in `aima-python`
- [x] **Job 04 — Neural Network Intro:** Spiral dataset on TensorFlow Playground (Test loss `0.007` with 7 hidden neurons)
- [x] **Job 05 — Regression & Data:** Pumpkin prices lesson & quiz (`100%`) from `ML-For-Beginners`
- [x] **Job 06 — How Neural Networks Learn:** Forked `micrograd` and understood `.backward()` / backpropagation
- [x] **Job 07 — End-to-End ML Workflow:** Ran California housing data & histograms in Colab (`handson-ml3`)
- [x] **Job 08 — Quality Control with Vision:** Explored `anomalib` (Apache-2.0) & MVTec AD workshop categories (`screw`, `metal nut`, `cable`)
- [x] **Job 09 — Open Source & Pull Requests:** Forked `first-contributions`, edited `Contributors.md`, and opened [PR #130400](https://github.com/firstcontributions/first-contributions/pull/130400)
- [x] **Job 10 — AI for Bharat and for Everyone:** Explored [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) and followed [AI4Bharat](https://github.com/AI4Bharat) on GitHub

---

## CO5 Mini-Project Idea: Power-Cut-Aware Job Planner

At home in Dhenkanal, small fabrication workshops can lose time and material when power cuts hit during long jobs. AI could help by combining scheduled TPCODL feeder outage notices with a simple ML model (Logistic Regression / Random Forest) trained on past outage logs to estimate hourly cut risk, move longer jobs into safer hours, and show the day's plan in Odia using IndicTrans2.

**Status:** Idea stage, no prototype yet.

---

## Semester Log

- **Week 1 (Days 1–7, through 30 Dec 2026):** Starred all 6 pre-training warm-up repos + `ML-YouTube-Courses`, completed Jobs 00–10, solved NumPy exercises `#1–#10` in Colab, participated in *Chai Pe Charcha #1* (hostel WiFi poll: *CS229 cheat sheets*), and structured this learning log.
- **Week 2 (Day 8, 31 Dec 2026):** Starred `TheAlgorithms/Python`, reviewed `machine_learning/decision_tree.py`, and shared a real-life 8 AM class attendance decision tree.
- **Week 2 (Day 9, 01 Jan 2027):** Starred `dmlc/xgboost`, noted `GBDT` (Gradient Boosted Decision Trees), and mapped bagging vs. boosting to hostel attendance habits.
