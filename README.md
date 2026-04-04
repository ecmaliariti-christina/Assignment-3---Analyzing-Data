# Genre Classification using LLM Prompting

## Overview

This project explores how Large Language Models (LLMs) can be used to classify song lyrics into genres using different prompting strategies. Specifically, it compares zero-shot and few-shot prompting to evaluate how well the model can assign genres based on lyrical content.

The model used in this project is Gemma3, accessed locally through Ollama.

## Data

The dataset consists of song lyrics labeled with genres. It is split into:

genreLyrics_train.csv
genreLyrics_test.csv

## Preprocessing

Before classification:

Lyrics are cleaned by removing annotations such as [Chorus] or [Verse]
Only the first 300 characters of each song are used
Very short lyrics (less than 50 characters) are labeled as "Unknown"

This was done to standardize input length and reduce noise.

## Prompting Strategies

Zero-shot Prompting

In the zero-shot setting, the model is asked to classify lyrics into a genre without any examples. It relies entirely on its pre-trained knowledge.

Few-shot Prompting

In the few-shot setting, the model is given a small number of example classifications within the prompt before being asked to classify new lyrics.

## Evaluation

Predictions from both prompting strategies are compared against the true labels using:

Precision
Recall
F1-score
Accuracy


## Results

The results show that:

Zero-shot prompting performed slightly better overall than few-shot prompting
Performance varied across genres, with some (e.g., Hip-Hop, Pop) being easier to classify than others
Few-shot prompting did not consistently improve performance, possibly due to limited or unbalanced examples

## Tools & Libraries
Python
Pandas
Scikit-learn
Ollama 
