# Introduction

This is the list of ideas for students wishing to apply for [Google Summer of Code 2019](https://summerofcode.withgoogle.com). For more information on how to apply, see the [GSoC Student Guide](https://google.github.io/gsocguides/student/). This list is here for inspiration and to give students an idea of what directions may be good for [NiftyNet](http://niftynet.io). We are also welcome to student-led proposals!

# Project Ideas

Random thoughts are being collected in issue [#307](https://github.com/NifTK/NiftyNet/issues/307) and consolidated here.

## Project #1: Integration of TensorFlow Hub for modular inference and transfer learning

**Project description:**

TensorFlow Hub (https://www.tensorflow.org/hub/) provides interfaces 
for handling 'checkpoints' of a trained network which includes a TensorFlow graph and the corresponding trained weights/assets. The checkpoint is itself a self-contained module, and the TF Hub APIs will make it relatively easy to publish, discover, and reuse the module.

The goal of this project is to make NiftyNet compatible with these interfaces,
so that we can:
- load a TF Hub module using NiftyNet's engine, and make inference;
- finetune TF Hub module with training samples generated using NiftyNet's IO;
- enhance NiftyNet's model zoo design using TF Hub.

**Minimal programming language requirement:** Python

**Difficulty level:** Easy/Medium

**Potential Mentor(s):** Wenqi Li

## Project #2: Streaming Interventional Data for Network Inference

**Project description:** 

This project aims to link NiftyNet to one of the open source data acquisition libraries used in medical image guided interventions and surgeries, such as OpenIGTLink (openigtlink.org), such that machine learning models built in NiftyNet can be used, without substantially extra coding effort, with real-time acquired images, or other types of data such as spatial tracking. This enables applications such as medical procedure simulations and surgical guidance to utilise many readily available NiftyNet models.

**Minimal programming language requirement:** Python

**Difficulty level:** Medium

**Potential Mentor(s):** Yipeng Hu


# Proposing Your Own Idea
You can apply with something completely different if you like. The best project for you is one you are interested in, and are knowledgeable about. That way, you will be the most successful in your project and have the most fun doing it, while we will be the most confident in your commitment and your ability to complete it.

If you do want to suggest your own idea, please [discuss it](https://groups.google.com/forum/#!forum/niftynet) with us first, so we can determine if it is already been implemented, if it is enough work to constitute a summer's worth of coding, if it is not too much work, and if it is within the scope of our project.

# How to submit
To do