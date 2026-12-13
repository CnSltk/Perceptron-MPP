# Perceptron from Scratch 

A single **perceptron** (the simplest kind of neural network) written in plain Java. It learns to tell apart two types of Iris flowers: **Setosa** and **Versicolor**.

Made for the MPP course at PJATK.

## How it works
- Uses 4 measurements per flower: sepal length, sepal width, petal length and petal width.
- The data is split **70% training / 30% testing**, keeping the same mix of both flower types in each part.
- The perceptron adjusts its weights every time it gets one wrong, for up to 100 epochs or until it gets everything right.
- Settings: learning rate = 0.1, threshold = 0.5

## What you get
- Test accuracy
- Accuracy for each training epoch
- The learned weights, saved to `model.txt`
- The option to type in your own flower measurements and get a prediction

## Project structure
| File | What it does |
|---|---|
| `src/Main.java` | Runs training, testing and prediction |
| `src/model/Perceptron.java` | The perceptron |
| `src/utils/PrepareDataset.java` | Loads the CSV and splits it |
| `src/utils/EvaluationMetrics.java` | Calculates accuracy |
| `src/data/iris.csv` | The dataset |

## Run it
```bash
cd src
javac -d out Main.java model/*.java utils/*.java
java -cp out Main
```
