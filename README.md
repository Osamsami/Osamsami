# Osam Sami

Final-Year BS Artificial Intelligence Student | Applied Machine Learning | Computer Vision | Model Evaluation | Python Engineering

I study at COMSATS University Islamabad, Wah Campus. I’m interested in how the choices we make during evaluation change what we can say about a model.

## Selected work

### [VisionEvac](https://github.com/Osamsami/vision-evac-cpu-tracker)

Muhammad Haris Khan and I studied pedestrian tracking and bottleneck flow. I worked on the evaluation and documented a camera projection error that invalidated our [early tracking results](https://github.com/Osamsami/CV-labs/blob/main/Lab09/Abstract-Intro-CFC-Paper/README.md).

On five held-out recordings, a width-only rule predicted entrance flow more accurately than our NetLogo simulation. Its mean absolute error was 0.446 people per second, compared with 1.136 for the simulation. The [results and CPU measurements](https://github.com/Osamsami/vision-evac-cpu-tracker/blob/main/docs/RESULTS.md) also explain why the laptop runs do not establish real-time performance.

### [California housing regression](https://github.com/Osamsami/multiple-linear-regression-ols-project)

I fit preprocessing on the training rows and checked the NumPy least-squares predictions against scikit-learn. Fixing the imputation step changed [test RMSE](https://github.com/Osamsami/multiple-linear-regression-ols-project/blob/main/outputs/corrected/metrics.json) by just $1.33. The original evaluation still needed correcting because test rows had influenced the median.

### [VisionOptim](https://github.com/Osamsami/VisionOptim-MLP-Image-Classification)

I compared SGD and Adam using identical starting weights and batch order. Across three seeds on handwritten digits, [mean test accuracy](https://github.com/Osamsami/VisionOptim-MLP-Image-Classification/blob/main/results/digits.json) was 88.06% for SGD and 95.74% for Adam. The original Intel scene experiment remains unverified.

## More projects

- [CV labs](https://github.com/Osamsami/CV-labs) — My coursework on image features, classification and object detection.
- [Ames house prices](https://github.com/Osamsami/house-price-linear-regression) — I use a shared prediction function for separate FastAPI and Streamlit interfaces. CI tests the widgets and the API container.
- [WattShare](https://github.com/Osamsami/WattShare./tree/main) — Haris Khan and I modeled neighborhood solar trading in NetLogo. The default example uses synthetic households and reports simulated grid imports.

I’m interested in applied ML and Python engineering roles where I can build models, test their assumptions and explain the results.
