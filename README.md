# ♻️ Garbage Classification Using Images

A deep learning project that looks at a photo of a waste item and predicts which garbage category it belongs to, so that waste can be sorted automatically.

**By Team Nowhere**

![Cover slide: a robot sorting waste into recycling bins](docs/images/cover.png)

> **Project status:** proposal stage. This repository holds the project description and presentation. The code, dataset details and results are not here yet.

## Contents

- [Introduction](#introduction)
- [Problem statement](#problem-statement)
- [Motivation](#motivation)
- [Objectives](#objectives)
- [How it works](#how-it-works)
- [Methodology](#methodology)
- [Technologies](#technologies)
- [Expected outcomes](#expected-outcomes)
- [Applications](#applications)
- [Future scope](#future-scope)
- [Presentation](#presentation)
- [Conclusion](#conclusion)

## Introduction

The world is producing more waste every year, and waste that is not separated properly causes pollution. Poor sorting also lowers recycling rates and sends more material to landfill. Intelligent waste management can recover more resources and improve public health.

## Problem statement

- Sorting garbage by hand is slow and labor-intensive.
- Human errors contaminate recycling streams and make recycling less efficient.
- Waste volume keeps growing, and current systems struggle to scale.

Raising recycling rates needs classification that is automated and reliable.

## Motivation

- **Environment:** reduce landfill and pollution.
- **Smart recycling:** support recycling systems across cities and facilities.
- **Safety:** reduce manual effort and exposure to hazardous waste.
- **Applied AI:** show AI solving a real problem in society.

## Objectives

**Main objective:** develop an AI-powered system that classifies garbage using deep learning.

**Specific goals:**

- Classify waste automatically into multiple categories
- Improve recycling accuracy and throughput
- Reduce manual sorting effort and contamination
- Demonstrate computer vision techniques for coursework

## How it works

```mermaid
flowchart LR
    A["📷 Garbage image"] --> B["⚙️ Preprocessing"] --> C["🧠 CNN model"] --> D["✅ Prediction"] --> E["♻️ Garbage category"]
```

| Step | What happens |
| --- | --- |
| Garbage image | A high-resolution image of the waste item is captured |
| Preprocessing | The image is resized and normalized to suit the model |
| CNN model | A convolutional neural network analyzes the image |
| Prediction | The model outputs the most probable garbage type |
| Garbage category | The category guides the automated sorting action |

## Methodology

Each stage builds on the one before it.

1. **Dataset collection:** gather a diverse, representative set of labeled images across waste categories.
2. **Image preprocessing:** clean, resize and normalize the images, and augment them for training.
3. **CNN training:** train a convolutional neural network using transfer learning.
4. **Model testing:** evaluate the model on unseen data with key metrics.
5. **Prediction and deployment:** use the trained model to predict waste categories in real time.

## Technologies

| Technology | Used for |
| --- | --- |
| Python | Main implementation language |
| TensorFlow and Keras | Building and training the model |
| Convolutional neural networks (CNNs) | Core architecture |
| NumPy and Matplotlib | Data handling and visualization |
| Jupyter Notebook / Google Colab | Experiments and prototyping |

## Expected outcomes

These are targets, not measured results.

- High-accuracy classification, with a measurable improvement over manual sorting
- Faster sorting and less contamination
- Less human labor and less exposure to hazardous items
- A clear path from prototype to deployment in sorting lines or bins

## Applications

- Smart dustbins and curbside sorting
- Automation in recycling plants and smart cities
- Educational tools that demonstrate AI for sustainability

## Future scope

- Mobile apps
- IoT cameras
- Real-time detection
- Robotic sorting

## Presentation

- [View the slides (PDF)](docs/slides.pdf)
- [Download the original PowerPoint](garbage_classification_using_deep_learning_2.pptx)

## Conclusion

The project brings together three things: accurate waste identification with deep learning, automatic segregation with less human intervention, and better recycling through higher rates and purer recycled material.

---

**Team Nowhere**
