# RNN Text Classification

A recurrent neural network that sorts English sentences into two classes (label 0 or 1), written with Keras.

![Training and validation accuracy over 3 epochs](docs/images/accuracy.png)

*One run of `RNN.py`, using a substitute stop-word list: validation accuracy peaked at 72.1% after epoch 2 and ended at 68.5%. Results vary between runs.*

## How it works

1. Tokenize the text, lowercase it and remove stop words.
2. Turn each sentence into a padded sequence of 250 word indexes.
3. Train a 100-dimension embedding, two bidirectional LSTM layers and three dense layers for 3 epochs.
4. Predict labels for the test file and save them to `Results.csv`.

## Files

| File | Contents |
| --- | --- |
| `RNN.py` | Preprocessing, model, training and prediction |
| `training_ex4_dl2021b.csv` | Labelled sentences |
| `test_ex4_dl2021b.csv` | Sentences to classify |

## Run it

    pip install tensorflow pandas nltk scikit-learn
    python RNN.py

The script was written for Keras 2.
