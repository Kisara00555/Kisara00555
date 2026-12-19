<p align="center">
  <img src="assets/header.svg" alt="Kisara Wethmin, Data Science undergraduate. What can the data actually tell us?" width="100%">
</p>

<p align="center">
  <a href="https://kisara00555.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://kisara00555.github.io/Kisara-Wethmin-CV.pdf">CV</a> ·
  <a href="https://www.linkedin.com/in/kisara-wethmin-0608a2382/">LinkedIn</a> ·
  <a href="mailto:kwethmin005@gmail.com">Email</a> ·
  <a href="https://www.kaggle.com/kisarawethmin">Kaggle</a>
</p>

I’m **Kisara**, a Data Science undergraduate at NSBM Green University in Sri Lanka. My projects range from forecasting traffic and retail demand to classifying tissue samples using gene expression data.

**Does the pattern hold somewhere else?** That’s the question I keep coming back to. For a traffic forecast, that might mean another road. For a gene expression classifier, it might mean samples from another lab.

## <img src="assets/projects.svg" alt="Selected projects" width="100%">

### [Outlet Intelligence Engine](https://kisara00555.github.io/#outlets)

**Where should a beverage company spend LKR 5 million?** Our **Data Storm v7.0 finalist** team modelled demand across 20,000+ Sri Lankan outlets and built a budget optimiser for the Western Province.

<details>
<summary>How we explained the recommendations</summary>

We added nearby places from OpenStreetMap to the outlet data, predicted demand with an XGBoost ensemble and used SHAP to show which features influenced each estimate. Our three-person team delivered a web app, predictions, a technical report and a pitch deck.

</details>

### [TrafficPulse](https://github.com/Kisara00555/trafficpulse)

**Can recent traffic counts beat a weekday-and-hour average?** Mean absolute error fell from 272.9 to 185.6 vehicles per hour, a **32.0% reduction**.

<details>
<summary>What the test covered</summary>

I checked for missing hours, duplicate timestamps and data leakage. The [time-ordered evaluation](https://github.com/Kisara00555/trafficpulse/blob/main/docs/HOLDOUT_RESULTS.md) covered 6,533 observed hours at one I-94 station from January to September 2018. I’d want a second station before generalising the result.

AI-assisted learning project using Python, pandas and scikit-learn.

</details>

### [Gene Expression Classification](https://github.com/Kisara00555/gene-expression-cancer-classification)

**Can gene expression distinguish cancer samples from normal tissue?** This Python project is where my interests in **bioinformatics and classification** meet.

<details>
<summary>What I would test next</summary>

I’d check whether the same patterns hold in samples collected by a different lab. That would help separate biological differences from differences in how the data was collected.

</details>

### [Startup Funding RAG Assistant](https://github.com/Kisara00555/DS-in-Python)

**Which paragraph in a funding report supports the answer?** Our prototype retrieves passages from startup funding PDFs through a **FastAPI** interface.

<details>
<summary>Follow a question through the system</summary>

The pipeline extracts PDF text, splits it into passages and represents them as embeddings. ChromaDB retrieves passages relevant to the question. I’d check the retrieved evidence first if an answer looked wrong.

</details>

### [AisleSense](https://github.com/Kisara00555/AisleSense)

**Could aisle occupancy guide lighting and staff alerts?** Our **Team Everguard** demo connects recorded video to a staff review screen and simulated lighting.

<details>
<summary>What the demo actually does</summary>

MediaPipe processes poses locally from a recorded clip. The demo uses occupancy to simulate lighting changes and lets staff review alerts. The project uses FastAPI and SQLite. [Meet the team](https://github.com/Kisara00555/AisleSense/blob/main/ATTRIBUTION.md).

</details>

## <img src="assets/interests.svg" alt="Research interests" width="100%">

- **Bioinformatics** — Which genes consistently help a classifier distinguish tumour samples from normal tissue?
- **Computational biology** — How do changes in protein structure help explain disease?
- **Cheminformatics & molecular modelling** — How much can a model learn about a molecule’s properties from its structure?
- **Artificial intelligence & machine learning (AI/ML)** — How can we explain a prediction, measure uncertainty and spot the cases where a model fails?
- **Computational neuroscience** — What can time series and signal processing reveal about patterns in brain activity?

## <img src="assets/bench.svg" alt="Lab bench" width="100%">

- **Languages** &nbsp; Python · SQL · R · Java
- **Modelling** &nbsp; scikit-learn · XGBoost · SHAP · PyTorch · TensorFlow/Keras
- **Data and BI** &nbsp; pandas · NumPy · Power BI · Excel · PostgreSQL · MySQL
- **Development tools** &nbsp; Git · Jupyter · FastAPI · ChromaDB

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="What would you test next?">
</p>

<p align="center">
  Spotted a better baseline, a missing variable or a dataset worth exploring? I’d love to hear your idea.
</p>

<p align="center">
  <a href="mailto:kwethmin005@gmail.com"><strong>kwethmin005@gmail.com</strong></a> ·
  <a href="https://www.linkedin.com/in/kisara-wethmin-0608a2382/">LinkedIn</a> ·
  <a href="https://kisara00555.github.io/">Portfolio</a>
</p>
