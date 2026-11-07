### Abstract
 
This project is a voice based control application for unmanned aerial vehicles (UAV) that fly autonomous missions. Operator speaks to the ground control station and application sends commands to vehicles. Several commands can be given in one sentence. Operator sees the understood command on screen and approves it before the vehicles move. In this way the operator controls the UAVs without using hands and stays in charge at every step. This page reviews the literature behind the voice command part of the application.

## 1. Introduction
 
When we look at recent technologies we see that unmanned aerial vehicles (UAV) are used in many different sectors. They help us in search and rescue and agriculture and surveillance and many other tasks of our daily lives. As missions get more autonomous and several vehicles fly together at same time operator has to watch more and less time to react. Because of this the way an operator talks to the vehicles becomes as important as the vehicles themselves. Speech is one of the most natural ways of communication. Speech Recognition (SR) is the technology that turns spoken sentences into text and it has become an important topic at human drone interaction recently. Advances in deep learning such as self supervised models and large weakly supervised models have made SR more robust against noise and accents. Language models are also used between the recognizer and the autopilot to understand natural commands .
 
In our project we want to develop a voice based control application for UAVs that fly autonomous missions. Operator speaks to the ground control station (GCS) and the system converts the speech to text and matches it to a supported flight commands. However most of the existing systems senda recognized command to the vehicle with little checking. Noise from wind and other external affects can alter recognized words. A wrongly recognized word may become  wrong flight command. This study aims to propose a voice command module that works in English and asks for operator approval before any command reaches the vehicles. Thus it is intended to contribute to safer and more accessible UAV operation. All methodologies and technologies we use will be explained in the rest of this page.

## x. Speech Recognition 
 
Speech Recognition (SR) is the task of converting spoken audio into written text. It is also called speech to text (STT). 
 
### x.1 Classical Methods
 
Early SR systems were built from several separate parts. Hidden Markov Models (HMM) were used to match audio features to speech sounds. A pronunciation dictionary and a language model were then used to form words and sentences. Each part had to be prepared by hand. Such systems struggle with words that are not in their dictionary.
 
### x.2 End to End Deep Learning
 
Modern SR models learn directly from audio with a single neural network. Transformer based models improved accuracy further. Self-supervised models like wav2vec 2.0 first learn from audio without transcripts and then need only a small labeled set. This makes SR possible even when labeled data is limited.
 
### x.3 Pre-trained Models: Whisper
 
Techniques above are used to build ready models that anyone can download. One of the best known is Whisper released by OpenAI as open source. It was trained on a very large amount of audio collected from the internet. Because of this it handles accents and background noise quite well and works without extra training. It takes an audio clip and gives back the spoken words as text.
 
Whisper comes in five sizes from tiny to large. Bigger models are more accurate but slower and need more memory. Smaller ones can run on a normal laptop. There are also lighter versions like whisper.cpp that are written in C++ and run on CPU without a GPU. This is useful for a ground control station that must work offline.
 
One limit must be kept in mind. Whisper always tries to write some text. For silence or noise it can sometimes produce words that nobody said. Because of this the output should never be trusted blindly in a flight control system. A command matching step after SR is needed.
 
### x.4 Fine Tuning for Small Domains
 
Fine tuning means training a ready model a little more on data of our own domain. For UAV control this data would be short recorded commands like "takeoff" and "land". It can help the model with short domain words that it may confuse. Methods like LoRA make this cheaper by training only a small part of the model.
 
 
