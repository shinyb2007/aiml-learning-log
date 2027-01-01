# AIML Learning Log — Shreeya Routray

B.Tech Mechanical & Smart Manufacturing Engineering, VSSUT Burla · Even Semester 2026-27  
**Reg No:** `2502190005` · **GitHub:** [`@shinyb2007`](https://github.com/shinyb2007)

---

## Winter Pre-Training (24 Dec 2026 – 3 Jan 2027)

| Day | Date | Repo | One thing I learnt |
| :--- | :--- | :--- | :--- |
| 1 | Thu 24 Dec | [`microsoft/ML-For-Beginners`](https://github.com/microsoft/ML-For-Beginners) | Stats explains past data and relationships; ML trains models to predict patterns on new data. |
| 2 | Fri 25 Dec | [`googlecreativelab/teachablemachine-community`](https://github.com/googlecreativelab/teachablemachine-community) | Built a 2-class image classifier (~30 images/class) on [Teachable Machine](https://teachablemachine.withgoogle.com) and saw how background, lighting, and angle changes easily bias predictions. |
| 3 | Sat 26 Dec | [`afshinea/stanford-cs-229-machine-learning`](https://github.com/afshinea/stanford-cs-229-machine-learning) | Bias vs. variance using a petrol engine analogy: underfitting = fixed carburetor setting; overfitting = tuning for one test rig's fuel/weather only. |
| 4 | Sun 27 Dec | [`scikit-learn/scikit-learn`](https://github.com/scikit-learn/scikit-learn) | Picked *Recognizing hand-written digits* from the gallery; lathe analogy: `fit()` = training the setup on scrap to lock in offsets/feed rate, `predict()` = running a fresh billet. |
| 5 | Mon 28 Dec | [`trekhleb/homemade-machine-learning`](https://github.com/trekhleb/homemade-machine-learning) | Checked the microchip QC *Logistic Regression (non-linear boundary)* demo; *ghar ka khana* (from scratch) teaches math & debugging, while libraries belong in factories for speed & reliability. |
| 6 | Tue 29 Dec | [`rougier/numpy-100`](https://github.com/rougier/numpy-100) | Solved `#1–#10` in Colab; neatest one-liner: `np.nonzero([1, 2, 0, 0, 4, 0])[0]` — unpacks the tuple to pull out `[0 1 4]` directly as a clean index array. |
| 7 | Wed 30 Dec | [`dair-ai/ML-YouTube-Courses`](https://github.com/dair-ai/ML-YouTube-Courses) | Curated free university ML lecture series — swapping one web-series episode this week for a lecture. |
| 8 | Thu 31 Dec | [`TheAlgorithms/Python`](https://github.com/TheAlgorithms/Python) | Skimmed `machine_learning/decision_tree.py` (first 30 lines: node depth, min leaf size, MSE scorecard) and built a text decision tree for *"Should I attend the 8 AM class?"* using attendance %, remaining bunk buffer, mood, and boredom. |
| 9 | Fri 01 Jan | [`dmlc/xgboost`](https://github.com/dmlc/xgboost) | Read the README intro (`GBDT` = Gradient Boosted Decision Trees) and mapped bagging (mass-bunk majority vote) vs. boosting (attending regularly after getting caught with negative attendance for proxy). |

---

## Jobs Progress (00–10 · 13 Dec – 23 Dec 2026)

| Job | Date | Task |
| :--- | :--- | :--- |
| 00 | 13 Dec | **Base Camp:** GitHub profile & repo setup |
| 01 | 14 Dec | **Image Classifier:** Trained Pen/Coin/Eraser model on Teachable Machine |
| 02 | 15 Dec | **Robot Path Planning:** Compared Dijkstra vs. A* search in `PythonRobotics` |
| 03 | 16 Dec | **Textbook Search Algorithms:** Compared BFS vs. A* on the Romania map in `aima-python` |
| 04 | 17 Dec | **Neural Network Intro:** Spiral dataset on TensorFlow Playground (Test loss `0.007` with 7 hidden neurons) |
| 05 | 18 Dec | **Regression & Data:** Pumpkin prices lesson & quiz (`100%`) from `ML-For-Beginners` |
| 06 | 19 Dec | **How Neural Networks Learn:** Forked `micrograd` and understood `.backward()` / backpropagation |
| 07 | 20 Dec | **End-to-End ML Workflow:** Ran California housing data & histograms in Colab (`handson-ml3`) |
| 08 | 21 Dec | **Quality Control with Vision:** Explored `anomalib` (Apache-2.0) & MVTec AD workshop categories (`screw`, `metal nut`, `cable`) |
| 09 | 22 Dec | **Open Source & Pull Requests:** Forked `first-contributions`, edited `Contributors.md`, and opened [PR #130400](https://github.com/firstcontributions/first-contributions/pull/130400) |
| 10 | 23 Dec | **AI for Bharat and for Everyone:** Explored [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) and followed [AI4Bharat](https://github.com/AI4Bharat) on GitHub |

---

## CO5 Mini-Project Idea: Power-Cut-Aware Job Planner

At home in Dhenkanal, small fabrication workshops can lose time and material when power cuts hit during long jobs. AI could help by combining scheduled TPCODL feeder outage notices with a simple ML model (Logistic Regression / Random Forest) trained on past outage logs to estimate hourly cut risk, move longer jobs into safer hours, and show the day's plan in Odia using IndicTrans2.

**Status:** Idea stage, no prototype yet.

---

## Semester Log

- **Foundation Sprint (13–23 Dec 2026):** Completed Jobs 00–10 daily, opened first open-source PR (`#130400`), and drafted the Dhenkanal Power-Cut-Aware Job Planner mini-project idea.
- **Week 1 (Days 1–7, 24–30 Dec 2026):** Starred all 6 pre-training warm-up repos + `ML-YouTube-Courses`, solved NumPy exercises `#1–#10` in Colab, participated in *Chai Pe Charcha #1* (hostel WiFi poll: *CS229 cheat sheets*), and structured this learning log.
- **Week 2 (Days 8–9, 31 Dec 2026 – 01 Jan 2027):** Starred `TheAlgorithms/Python` and `dmlc/xgboost`; reviewed `decision_tree.py`, noted `GBDT` (Gradient Boosted Decision Trees), and mapped decision trees and bagging vs. boosting to hostel attendance habits.
