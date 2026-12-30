# Dataset Notes

## Dataset Name
Messages Dataset

## Dataset Description
This dataset contains 60 fictional messages used to train and test a spam classification model.

## Dataset Distribution
- Total messages: 60
- Normal messages: 36
- Spam messages: 24

## Features

| Feature | Description |
|---|---|
| MessageID | Unique message identifier |
| Links | Number of links in the message |
| Exclamations | Number of exclamation marks |
| UnknownSender | 1 if sender is unknown, otherwise 0 |
| Label | Normal or Spam |

## Target Variable
The `Label` column is the target variable, containing two classes:
- normal
- spam

## Dataset Usage
The dataset is split into 70% training data and 30% testing data using stratification.
