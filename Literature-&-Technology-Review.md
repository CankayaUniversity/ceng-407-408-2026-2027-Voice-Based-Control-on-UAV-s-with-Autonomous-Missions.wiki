<div align="justify">

### Abstract
 
This project mainly aims to implement and research application of voice based control on unmanned aerial vehicles (UAVs). Beside in main goal, the project aims to research autonomous applications of UAVs (like swarm UAVs) and a control interface for autonomous missions and voice control. Below this page, used methods and algorithms in the both academic and professionally fields are reviewed and represented. 

# 1. Introduction
In recent development and research about unmanned aerial vehicles (UAVs) allows to use UAVs become more popular and usable in many different fields like search & rescue, agriculture, surveillance and many other tasks of our daily lives. In today, a normal human that are not expertized on UAVs, can buy basic UAV from common electronic shop and fly it. However, UAV technology is developing rapidly. This speed of development adds more feature day by day. More feature means more metrics to look, more options to select and etc. This causes more cognitive load on operator. With this expansion, only graphical interface to controlling UAVs will be not enough because of the cognitive load on operator. Our projects aims to solve this problem with adding one more interface to control. This interface is the one of the most used interface for every human. The our Voice.

Graphical interfaces uses buttons, texts, symbols, bulletboxes and maps to interact with operator. Buttons and other things are directly connected with some function or value. When operator controls by their voice, the system don't have any connection with the some function or value. The system need to transcribe the voice, determine the intent of operator and create a link for some function or value. In Section 2, we are investigated previous and related works in academic and professional field for determining our methodology to solve these requirements and our methodology.

<p align="center">
  <img src="images/mission_planner.png" alt="Mission Planner" width="700" />
</p>

The project also focuses on autonomous features to utilize voice controlling. As we said before, in recent developments allows too much thing. However, still there is some limitations on hardware technology like limited flying time on multicopters. This time limitation occurs problem on accomplishing tasks. One multicopter cannot scan desired area with its flying time limitation. Our projects aims to solve this problem with using more than one multicopter on one mission with collaborative purposes.

While controlling single UAV, main engineering focus is flying it. However, when using multi UAVs (Swarm) other focuses appears like mode synchronizations between UAV members, formation movements of swarm, collision avoidance between members and obstacles avoidance between members and obstacles and etc. To satify these, the system needs to have swarm movement controller, mode synchronity method and formation controller. In Section 3, we are investigated previos and related works in academic and professional field for determining our methodology to solve these requirements and our methodology.

<p align="center">
  <img src="images/swarm_image.png" alt="Swarm Image" width="700" />
</p>

---
# 2. Voice Based Intent Recognition System

## 2.1 Literature Review

Automatic Speech Recognition is a process that converts speech to text. ASR converts the operator’s speech to text that can be interpreted as a command in later stages.

#### 2.1.1 Classical Methods
 
Early classical speech recognition systems utilized various information sources, including acoustic, phonetic, lexical, syntactic, and semantic information. These sources were used to generate and evaluate possible interpretations of speech inputs. Reddy (1976) examined these roles and explained how they work together to support speech performance or the proliferation of errors. The study also addressed listed systems for specific task domains with limited vocabulary [24]. When evaluating UAV voice commands, vocabulary variety and vocabulary are of significant importance. Therefore, special attention may need to be paid to UAV-specific command requirements when preparing reading resources.[24]

#### 2.1.2 End to End Deep Learning
 
In deep learning-based speech recognition approaches, the neural network learns speech features and the relationships between them. In the wav2vec 2.0 model of Baevski et al. the raw audio is first fed into a convolutional neural network which converts it into speech representations. The Transformer then learns the relationships between these representations across the sequence via a self-attention mechanism [25].

Self supervised learning allows speech representations to be learned from untranscribed audio recordings. wav2vec 2.0 works by masking out certain portions of the speech representations during the pre-training phase and then having the model try to reconstruct the correct representations for those masked portions. The model is then fine-tuned for the speech recognition task using transcribed audio and the CTC loss function [25].

In the study, the large model (pre-trained on ~53k hours of unlabeled audio) was fine-tuned on just 10 minutes of transcribed audio. When assessed using an external Transformer language model the WERs were 4.8% and 8.2% on the LibriSpeech test-clean and test-other sets respectively. This shows that pre-training on a large amount of unlabeled audio can be very useful for speech recognition when you have very little labeled data [25].

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc98da3a-ecdf-40b6-9d5d-c38c9ec9c30d" alt="Voice Wac2Vec" width="700" />
</p>
 
#### 2.1.3 Pre-trained Models: Whisper
 
Techniques above are used to build ready models that anyone can download. One of the best known is Whisper released by OpenAI as open source. It was trained on a very large amount of audio collected from the internet. Because of this it handles accents and background noise quite well and works without extra training. It takes an audio clip and gives back the spoken words as text.
 
Whisper comes in five sizes from tiny to large. Bigger models are more accurate but slower and need more memory. Smaller ones can run on a normal laptop. There are also lighter versions like whisper.cpp that are written in C++ and run on CPU without a GPU. This is useful for a ground control station that must work offline.
 
One limit must be kept in mind. Whisper always tries to write some text. For silence or noise it can sometimes produce words that nobody said. Because of this the output should never be trusted blindly in a flight control system. A command matching step after SR is needed.
 
#### 2.1.1.4 Fine Tuning for Small Domains
 
Fine tuning means training a ready model a little more on data of our own domain. For UAV control this data would be short recorded commands like "takeoff" and "land". It can help the model with short domain words that it may confuse. Methods like LoRA make this cheaper by training only a small part of the model.

## 2.2 Spoken Language Understanding
## 2.2.1 What is Intent Recognition
 
STT only gives the words operator said. It doesnt specify what operator wants to do. Intent recognition is finding meaning of those words. In literature this  is called Spoken Language Understanding (SLU).
 
2 things are extracted from sentence. First one is the action speakers wants which called intent .Second one is the parameter values that belong to the action. Below is an example
 
| Sentence | Intent | Slots |
| --- | --- | --- |
| "Take off to ten meters" | takeoff | altitude = 10 m |
| "Go twenty meters north" | move | distance = 20 m and direction = north |
| "Come back home" | return to launch | none |
 
The major challange is people can say the same thing with various different ways such as "Take off", "start flying" and "go up" are all mean same thing. Predefined, hardcoded command list can not cover all of them but with an intent recognition system can understand them.
Spoken language understanding (SLU) extracts a semantic frame from a spoken request and is a core part of task oriented dialogue systems.
Three architectures appear across the studies reviewed here:
| Architecture | How it works | Reported strength | Reported weakness |
| --- | --- | --- | --- |
| Cascade | Speech is transcribed, then text is classified and slots are filled | Each module can be improved on its own ([Henry et al., 2026](https://arxiv.org/abs/2606.24910)) | Transcription errors carry into the understanding step ([Bastianelli et al., 2020](https://arxiv.org/abs/2011.13205)) |
| End-to-end | One model maps audio directly to intent | Joint modelling; much lower latency in a drone study ([Henry et al., 2026](https://arxiv.org/abs/2606.24910)) | Needs paired audio and intent data ([Lugosch et al., 2019](https://arxiv.org/abs/1904.03670)) |
| Transcript plus LLM | A language model reads the transcript, or alternatives, via a prompt | Few examples needed; new functions are easy to add ([Simões et al., 2024](https://arxiv.org/abs/2407.08658)) | Weaker slot filling and sensitivity to ASR errors ([He and Garner, 2023](https://arxiv.org/abs/2305.13512)) |

### 2.2.2 Cascade Architecture 
In Cascade architecture, speech is transcribed first using an automatic speech recognition (ASR) module and then a natural language understanding module turns that text into a semantic frame consisting of an intent and any associated slots. An intent identifies the requested action. A slot holds a value needed to interpret that action. As an example, “Go to waypoint three” might become GO_TO_WAYPOINT with waypoint_id = 3. The defining feature of a cascade architecture is the text interface between speech and understanding. While this separation allows ASR and NLU to be improved independently [26], it suffers from accumulated latency and transcription errors propagating into the semantic output [27]. For example, if the phrase "waypoint three" is transcribed as "waypoint two", the module might identify the correct intent with a falsely extracted waypoint number.

### 2.2.3 End to End Architecture
End to End architecture aims to unify ASR and NLU into a single deep neural architecture, trained using combinations of ASR and NLU level of recognition units[]. It maps speech directly to meaning without requiring a transcript at runtime. This is a crucial feature since it lowers latency which is important in the time important environments[]. The trade off between cascade and end to end architecture is that, in End to End architecture a wrong transcript can't be passed downstream as if it were correct. The model is trained to get the meaning right even if it misses some words. However, it can still mishear a critical detail such as the word "three", this the main advantage of End to End architecture compared to Cascade. The main problem regarding end to end architecture is the lack of data pairing audio and intent with semantic labels. Errors can also be harder to diagnose because there is no intermediate script to check. Pre training on larger speech datasets can reduce the amount of task specific labeled data needed[]. 

### 2.2.4 Transcript plus LLM 
This architecture is similar to the Cascade architecture in which a Large Language Model (LLM) performs the natural language understanding step. An ASR first transcribes the sentences spoken, then the LLM receives the transcript in a prompt that describes the supported intents and commands with parameters and expected outcome format. The main advantage of this architecture is that the LLM can classify intents using a task description and a few labeled examples in the prompt without needing a task specific fine tuning[]. However, this architecture is still prone to errors of ASR such as if a command is transcribed as “waypoint two” instead of “waypoint three” it can recognize the correct intent of going to waypoint but extract the wrong one. Thus, prompting an LLM model can reduce the task specific training but it doesn’t remove the dependence of transcription quality.

## 2.2.5 Comparison of the Architectures
 
| Architecture | How it works | Strong side | Weak side |
| --- | --- | --- | --- |
| Rule based | Keywords are searched in the text | Simple and predictable [37] | Understands only the expected phrases |
| Cascade | Speech recognizer then text classifier | Each model can be improved alone | Recognition errors pass to the next step [45] |
| End to end | One model from audio to intent | Fast and accurate on a fixed command set [47] | Needs audio labeled with intents [46] |
| Transcript with LLM | Speech recognizer then LLM with a prompt | New commands are added without training | Slower and weaker at slots [48], [49] |
 
The table shows that there is no single best architecture. Rule based and end to end systems are strong when the command set is small and fixed. The LLM based way is better when the commands change often or when the operator speaks freely. For a flying vehicle the output of every architecture should be checked before it is sent because a wrong intent becomes a wrong movement.
 



Our system sits in the third row. 

## 2.4 Technology Review
The system has two parts, a voice/intent layer and a vehicle control layer, joined by a confirmed and validated command.
| Component | Role |
| --- | --- |
| Gazebo | Physics and world simulation |
| PX4 SITL | Flight controller software running per vehicle |
| Qwen3 1.7B | extracting actions and parameters |
| QGroundControl | Ground station; provides the GCS heartbeat PX4 expects before arming |
| Voice module | Speech-to-text, LLM intent extraction, schema mapping, operator confirmation |

**Data flow:** microphone → speech-to-text → local LLM (intent and parameters) → structured command → operator confirmation → PX4 offboard topics → Gazebo.

---
#new part 2
# 2. Intent Recognition
 
## 2.1 What is Intent Recognition
 
STT only gives the words operator said. It doesnt specify what operator wants to do. Intent recognition is finding meaning of those words. In literature this  is called Spoken Language Understanding (SLU).
 
2 things are extracted from sentence. First one is the action speakers wants which called intent .Second one is the parameter values that belong to the action. Below is an example
 
| Sentence | Intent | Slots |
| --- | --- | --- |
| "Take off to ten meters" | takeoff | altitude = 10 m |
| "Go twenty meters north" | move | distance = 20 m and direction = north |
| "Come back home" | return to launch | none |
 
The major challange is people can say the same thing with various different ways such as "Take off", "start flying" and "go up" are all mean same thing. Predefined, hardcoded command list can not cover all of them but with an intent recognition system can understand them.
 
## 2.2 Architectures
 
4 architectures are in the literature.
 
### 2.2.1 Rule Based Matching
 
This one is oldest and the most basic . System has list of keywords, phrases for every command and it search them in text. For example if text has the word "land" then intent is landing. Contreras et al. used this dictionary with 48 instructions for 9 drone actions [37].
 
Rules are easy to add and their behavior is known beforehand. This is good for safety.However the weak side is that the operator can only say the phrases that are in the list. Sentence that was not in list can not understood.
 
### 2.2.2 Cascade Architecture
 
In cascade Architecture there are 2 models .first one is speech recognizer that converts the speech to text. Second model is text classifier it takes text and gives extracts intent and the parameters.Common choice for second model is BERT. It can be trained to find intent and parameters together [44].
 
However the good side is the two models are independent. Each one can be trained tested and replaced alone. There are lot of text data available to train the second model. But the weak side is errors can go from first model to the second one. If STT model writes "of" instead of "off" then classifier model works with wrong intent . Bastianelli et al. prepared SLURP dataset for testing this kind of system. It covers 18 domains and it comes with metric that also helps to see which step makes the errors [45].
 
### 2.2.3 End to End Architecture
 
In End to End this architecture there is only one model. It takes audio and extracts intent. Speech text is not recognized in middle so transcription error cannot go to the next step.
 
But problem of this design is the data. Model needs to have a data that is consist of audio recordings that are labeled with their intents so this kind of data is hard to find. Lugosch et al. tells that it is hard to have high accuracy without large amount of training data. They tried to overcome this by first training model to predict words and phonemes. They also published the dataset called Fluent Speech Commands dataset [46].
 
Henry et al. tested this architecture on drone control with users who have no experience on this field. At basic voice commands , end to end model reached 93% accuracy with 7 ms latency. The cascade systems reached 79% with 202 ms [47]. So for a small command set it can be faster and more accurate.
 
### 2.2.4 Transcript with a Large Language Model
 
This is the newest.Speech is converted to text same as in a cascade. Then large language model (LLM) reads text instead of a trained classifier. LLM is not trained for the specific task. It takes prompt which describes available commands explicitly and it gives intent and parameters.
 
It is flexible for example adding a new command can be done by just altering prompt.
 
Studies also depicts weak sides. He and Garner found that only the largest models came close to trained systems on intent classification. Smaller models were not good. Models were weaker at filling the parameters and their results also dropped when the transcript has recognition errors [48]. Simões et al. compared three voice pipelines on Tello drone. STT with LLM pipeline reached 0.81 accuracy in  1.2 seconds and direct voice to function model reached 0.99 in 0.02 seconds [49]. So this way is slower and less accurate than model trained for a fixed command set.
 
Lim et al. connected language models that run on a local computer to a PX4 drone through ROS 2. Some of the models gave accurate flight commands in all tests while another model stayed at 38% [50]. This shows that results depends on which model is selected.
 
## 2.3 Comparison of the Architectures
 
| Architecture | How it works | Strong side | Weak side |
| --- | --- | --- | --- |
| Rule based | Keywords are searched in the text | Simple and predictable [37] | Understands only the expected phrases |
| Cascade | Speech recognizer then text classifier | Each model can be improved alone | Recognition errors pass to the next step [45] |
| End to end | One model from audio to intent | Fast and accurate on a fixed command set [47] | Needs audio labeled with intents [46] |
| Transcript with LLM | Speech recognizer then LLM with a prompt | New commands are added without training | Slower and weaker at slots [48], [49] |
 
The table shows that there is no single best architecture. Rule based and end to end systems are strong when the command set is small and fixed. The LLM based way is better when the commands change often or when the operator speaks freely. For a flying vehicle the output of every architecture should be checked before it is sent because a wrong intent becomes a wrong movement.
 
# 2. Voice Based Control
 
## 2.1 Speech to Text
 
Speech to text is the task of converting a spoken sentence into written words. In the literature it is called Automatic Speech Recognition (ASR). The input is an audio signal from a microphone and the output is a sequence of words.
 
The task looks simple for a human but it is hard for a machine. The same word sounds different from one speaker to another. Speed, accent, emotion and the quality of the microphone change the signal. There is no clear silence between the words in normal speech so the machine does not know where one word ends and the next one begins. Background noise is mixed into the same signal. A recognizer has to deal with all of these at the same time.
 
Early systems solved the problem by making it smaller. Reddy reviewed the systems of that period and showed that the successful ones worked on a specific task with a limited vocabulary [24]. They also used many knowledge sources together such as acoustic, phonetic, lexical, syntactic and semantic information to choose between the possible readings of an input [24]. Modern systems are trained on very large data and can recognize open vocabulary speech. Still the same idea is valid for command based applications because a small vocabulary makes recognition easier and more reliable.
 
## 2.2 How Speech to Text Works
 
### 2.2.1 From Sound to Features
 
A microphone converts sound pressure into a electrical signal and that signal sampled to get digital waveform. For speech; 16 kHz sampling is most common which means that 16000 numbers for every second.
 
The raw waveform is too much detailed for recognition so it has to be cut into overlapping frames of about 25 ms with new frame every 10 ms. Speech is nearly stable inside such short frame.Fourier transform gives frequency content of each frame and a Mel filter bank group those frequencies .Result used as input in one of the 2 forms. Mel Frequency Cepstral Coefficients (MFCC) was the standard feature of classical systems because they give best result in comparison of Davis and Mermelstein [25]. Log Mel spectrogram skips last compression step of MFCC and it is usual input of NN.
 
### 2.2.2 Classical Statistical Recognition
 
Classical systems divides the work into 3 models. Acoustic model match the features to a small sound units which called phonemes. Every phoneme modeled with Hidden Markov Model (HMM) that can handle that the same sound is sometimes short and sometimes long [26]. Pronunciation lexicon is dictionary that lists phonemes of every word.Language model knows which word sequences are probable so it prefers "take off" to "take of". Then decoder combines 3 models and search for most likely sentence.
 
This design was used for many years. It's weak side is: every parts are build and trained separately and lexicon has to be prepared for each language.
 
### 2.2.3 Deep Neural Networks in Hybrid Systems
 
Deep neural networks (DNN) first entered these systems as a better acoustic model. Hinton et al. reported the results of 4 research group that used a DNN for this part and those systems were better than the older ones on many benchmarks [27]. Rest of the pipeline stayed the same so they are called hybrid systems.
 
### 2.2.4 End to End Models
 
Next step was to replace whole pipeline with one neural network which take only an audio and gives the text. There isnt a  separate lexicon or language model. NN learns everything from audio and its transcript.
 
The most significant challange is the training data doesnt specify which part of the audio maps to which letter. 2 methods solve this. Connectionist Temporal Classification (CTC) let NN give output for every short frame then combine repeated letters to get text [28]. Attention based models read all audio first and then write text letter by letter. For Every letter the attention mechanism choos which part of the audio to check at [29]. Many of current models are built on Transformer architecture that is also based on attention [30].
 The figure below shows what the output of such a network looks like. For every time step the network gives a probability for each character and the text is produced from these probabilities.



<p align="center"> <img src="images/asr_acoustic_model_output.png" alt="Output of the acoustic model for each time step" width="700" /> </p> <p align="center"><em>(https://developer-blogs.nvidia.com/wp-content/uploads/2022/07/Fig-5.png buraya buradaki image gelcek eklemek lazım)Output of an acoustic model as character probabilities for each time step. Source: [43]</em></p>
End to end models are simpler to build but they need a lot of transcribed audio for training.

<p align="center">
<img width="800" height="550" alt="voice_classical_vs_end_to_end" src="https://github.com/user-attachments/assets/d38e0f42-5372-4cd6-af94-7cfeaf6ad1bd" />
</p>
 
### 2.2.5 Self Supervised Pre-training
 
Transcribing audio is slow and expensive. Self supervised learning reduce that need because model firstly learns from audio that which doesnt have the transcript.
 
The wav2vec 2.0 model of Baevski et al. is best known example. At pre training some parts of audio are hidden and model tries to predict the hidden parts from the other rest. With this way it learns structure of speech by itself. After that its fine tuned for speech recognition with  small number of  transcribed audio [31].
 
At the study the large model was pre trained on about 53000 hours of unlabeled audio and fine tuned with only 10 minutes of transcribed audio. Word error rate was %4.8 on test clean set and %8.2 on test other set of LibriSpeech [31]. it depicts that pretraining is actually very  beneficial when there is very few labeled data.
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/cc98da3a-ecdf-40b6-9d5d-c38c9ec9c30d" alt="wav2vec 2.0 architecture" width="700" />
</p>

### 2.2.6 Large Scale Weak Supervision: Whisper
 
Whisper built in another way. Radford et al. collected 680000 hours of audio from internet and also the transcripts for them[32]. the transcripts werent perfect so method is called weak supervision.
 
Since the training data is very large and mixed the model works on new recordings without any fine tuning and it can handle accents and background noise [32]. same model can also transcribe many languages and can also translate speech to English [32]. Whisper is open source and it comes with 5 size from tiny to large. Bigger models are more accurate but they are slower and they need more memory.
 
One problem is  Whisper can write text even when no one talks. Barański et al. give Whisper an audio that has no speech and it depicted that the model still gives text for most of the sounds [33]. Because of that output should be reviewed before it is utilized in system where wrong understood word can led to problems.
 
### 2.2.7 Measuring Accuracy
 
The standard metric of speech recognition is the Word Error Rate (WER). Output of the system is compared with correct transcript and three types of errors are counted. These are substituted words (S), deleted words (D) and inserted words (I). N is the number of words in the correct transcript.
 
```math
WER = \frac{S + D + I}{N}
```
 
A lower WER is better. Models are usually compared on public datasets. LibriSpeech is the most used one for English. It has about 1000 hours of read speech from audiobooks sampled at 16 kHz [34].
 
## 2.3 Voice Control of UAVs
 
A UAV is normally controlled with the sticks of a remote controller or with a graphical ground control station. Both of them keep the hands and the eyes of the operator busy. Voice control means that the operator gives the commands by speaking. The system recognizes the command and sends the related action to the vehicle.
 
Voice is studied as one of the natural interfaces for drones. Tezza and Andujar surveyed the human drone interaction field and they list speech among the control modalities together with gesture and brain computer interfaces [35]. Suárez Fernández et al. built natural user interfaces for a quadrotor with speech, body position, hand gestures and visual markers and tested them in real indoor flights [36]. The idea behind these works is that a person who is not a trained pilot can also control a drone if the interface is close to how people communicate with each other.
 
Voice control of a UAV is different from voice control of a phone or a home assistant in some important points.
 
- **Noise.** UAVs are used outdoors and the propellers are loud. Choutri et al. state that recognition under noise, especially propeller noise, is still a major challenge [38].
- **Safety.** A wrongly recognized word can move a flying vehicle in a wrong direction. The cost of an error is much higher than in other applications.
- **Speed.** The vehicle keeps moving while the system processes the speech. A long delay makes the command useless.
- **Connection.** Many flights are made in places without internet so a recognizer that runs in the cloud is not always available.
- **Vocabulary.** The commands are short and they come from a small set. This makes recognition easier but short words are also easy to confuse with each other.
## 2.4 How Voice Control of UAVs is Done
 
The studies in the literature follow almost the same steps. The voice is captured and cleaned. Then the command is recognized and mapped to an action of the vehicle. At the end the action is sent to the flight controller.
 
**Typical pipeline:** microphone → noise reduction and voice activity detection → speech recognition → command mapping → flight controller
 
### 2.4.1 Capturing the Voice
 
In most studies the microphone is near the operator such as a headset or the microphone of the ground station computer. This is the easy case because the speech is much louder than the noise.
 
The hard case is a microphone on the vehicle because the propellers are very close to it. Tengan et al. worked on this problem. They put extra microphones near the propellers to record the propeller noise alone and used these recordings to filter the noise out of the speech [40].
 
The system also needs to know when the operator is speaking to it. One way is push to talk where the operator presses a button while speaking. Another way is Voice Activity Detection (VAD) which finds the parts of the audio that contain speech and removes the rest.
 
### 2.4.2 Recognizing the Command
 
Three approaches are used in the literature for the recognition step.
 
##### Keyword Spotting
 
A small model is trained to recognize single words from a fixed list. It does not produce a transcript. The Speech Commands dataset of Warden is the standard data for this task [41]. Choutri et al. used this type of model for commands in English, Arabic and Amazigh and tested it on a real quadrotor with 16 participants. The accuracy was 93.76% for English, 88.55% for Arabic and 82.31% for Amazigh [38]. Keyword spotting is fast and it runs on small hardware. Its limit is that every new command needs new recordings and new training.
 
##### Cloud Recognizer
 
A ready speech to text service on the internet converts the voice to text. Contreras et al. used the Google Cloud Speech service to control a drone in a simulator in Spanish and English [37]. This needs no training but it needs an internet connection and it is not tuned for drone words.
 
##### Local Domain Recognizer
 
The recognizer is built or adapted for the commands and runs on the local computer. Park and Geng developed such a system for pilots who control UAVs by voice from a manned aircraft. For commands of two to five words the recognition rates of their two models were 98.2% and 98.4% [39]. Open models like Whisper also belong to this group because they run locally and can be fine tuned.
 
### 2.4.3 Mapping the Text to a Command
 
A general recognizer gives free text and this text does not always match a command exactly. A word can be recognized as another word that sounds similar. So a mapping step is needed between the text and the command list.
 
The simplest method is a dictionary that keeps the accepted phrases for every action. Contreras et al. used a dictionary of 48 instructions that are mapped to nine actions [37]. They improved it with phoneme matching which selects the instruction that sounds closest to the recognized text. This raised the accuracy for English from 74.81% to 93.33% and for Spanish from 97.04% to 100% [37].
 
Another method is a fixed grammar that defines the allowed order of the words such as an action word followed by a direction and a number. Text that does not fit the grammar is rejected. This reduces wrong commands but the operator has to remember the exact form.
 
### 2.4.4 Sending the Command to the Vehicle
 
After the mapping step the command is only a label like "takeoff" or "land". It has to be converted to a message that the flight controller understands. The common protocol for this is MAVLink. It defines the messages exchanged between unmanned systems and ground stations and it is used in the major autopilots ArduPilot and PX4 [42]. The voice control program sends the related MAVLink message to the autopilot like a ground control station does.

# 3. Swarm UAVs System

## 3.1 Literature Review

### 3.1.1 Swarm Architecture and Topology
A swarm's architecture sets how UAVs share telemetry and coordinate their flight paths [1], [2]. Swarm UAV architectures mainly divided into three parts and these are centralized systems, semi-centralized (Leader-Follower) systems and decentralized systems.

#### Centralized Systems

Early swarm systems are relied on one central control unit, usually a Ground Control Station (GCS) or an internal vehicle on swarm. This center control unit gathers all information collected from the whole members of the swarm. After that, it uses these informations to compute global paths of every members and sends waypoints to each drone. Centralized planning allows to find globally optimal routes, however it creates a single point of failure (SPOF) and increases calculation load on central unit [2], [3]. If the central control unit downs, the entire swarm loses coordination and downs.

<p align="center">
  <img src="images/swarm_centralized.png" alt="Swarm Centralized Architecture" width="900" />
</p>

#### Leader-Follower Systems

To decrease problems of centralized system, leader-follower system came on to table. Many designs use a leader-follower hierarchy [4], [5], [6]. One defined or selected leader follows the flight path or task while the other drones adjust their velocity and heading to keep target positon and separation offsets [7]. This allows to keep local computation low for the followers, however the swarm still hinges on a single aircraft. If the leader fails or loses its link, the followers must either hold position or run a leader election process to pick a new leader.

<p align="center">
  <img src="images/swarm_leader_member.png" alt="Swarm Leader-Follower Architecture" width="700" />
</p>

#### Fully Distributed Systems

Recent trends on swarm research tend to peer-to-peer (P2P) mesh networks based on consensus theory [2], [7]. Each drone computes its own trajectory by their sensors (their state) and neighbors state that published by them, without need to full and latest information about swarm. When a one of the drone disconnects or fails, its neighbors remove it from their local neighbor list and continue the mission [1], [7]. Removing central coordination eliminates single points of failure and the swarm tolerates packet loss.

<p align="center">
  <img src="images/swarm_distributed.png" alt="Swarm Distributed Architecture" width="700" />
</p>



### 3.1.2 Distributed Task Allocation

When swarms are discussed, the main consideration is the synchronization between members. Task allocation means that synchronization between members when GCS sends command that change state of swarm. Task allocation are used in mission waypoints, search sectors, and formation slots across the fleet [1], [3]. In multi-UAV missions, it has two parts. One is spatial assignment and other one is temporal scheduling.

#### Types of Allocation

##### Spatial Allocation

Spatial allocation (slot and target assignment) are used when swarm need sycnhronization on their positions. When the swarm changes formation or surveys an area, swarm members choose slots and these slots are agreed on all swarm members.

<p align="center">
  <img src="images/swarm_slot_allocation.png" alt="Swarm Spatial Slot Allocation" width="700" />
</p>

##### Temporal Allocation

Temporal allocation (timing and synchronization) are used when swarm need synchronization on timing related jobs. Network delays, manager timings and calculation loads can cause packet arrive late one of the drone from another. If member executes directly the command when it receives it, inconsistency can raise in swarm. Instead, they set a shared execution barrier ($T_{sync} = T_{broadcast} + \Delta T$), then start climbs or transitions together at $T_{sync}$.

<p align="center">
  <img src="images/swarm_timing_allocation.png" alt="Swarm Temporal Takeoff Synchronization" width="700" />
</p>

#### Algorithms of Allocation

##### The Hungarian Algorithm (Centralized Benchmark)

Centralized setups often frame task assignment as a bipartite matching problem and solve it with the Hungarian algorithm [2]. This calculates one to one assignment that minimizes cost function that has given, but it requires solving a full global cost matrix on one computer. With this calculation, it requires sending every drone's state to that central node adds telemetry latency and keeps a single point of failure [2], [8].

##### Gossip Based Auctioning and Slot Matching

Market based auction algorithms allows to UAVs  to bid on tasks or formation slots based on remaining battery life and proximity [1]. Each drone calculates its travel cost to available slots and broadcasts bids over gossip protocols. Auctions converge quickly at low compute cost, though transmission delays can still cause conflicting assignments that require consensus resolution [3].

##### Consensus-Based Bundle Algorithm (CBBA)

For multi task missions, the CBBA Algorithm handles assignment without a central coordinator [1], [2]. It runs on two phases: an auction phase, where each drone builds a local bundle of tasks ranked by score improvement, and a consensus phase, where immediate neighbors exchange bid lists to settle conflicts deterministically. CBBA avoids duplicate assignments even when communication links are lossy or the topology changes.



### 3.1.3 Swarm Formation Control

Formation control on swarms means that keeping swarm members on fixed geometrical form both moving and hovering. Swarm formation strategies generally take one of three forms based on how constraints are defined. These are rigid virtual structures, graph based distributed networks, and loose cohesive swarming [1], [2].

#### Virtual Structure Approaches

The virtual structure approach acts the swarm as a single fixed body moving through the space. Each drone tracks fixed coordinate on that virtual frame as though physically coupled [9], [10]. Li and Liu [9] designed synchronized position controllers for these formations that minimize cross-coupling errors between aircraft. Wen et al. [10] attached rotating reference frames to a moving virtual leader to maintain asymptotic stability during complex 3D maneuvers. Tracking points on a fixed frame keeps the formation geometry accurate. Fixed frame occurs problem on narrow spaces. If one drone encounters a local obstacle or severe problem, the whole virtual frame must translate, rotate, or rescale, which increases control effort on control unit.

<p align="center">
  <img src="images/swarm_virtual_formation.png" alt="Swarm Virtual Structure Formation" width="700" />
</p>

#### Graph-Based Approaches

Graph-based methods replace fixed global frames with an interaction graph, where nodes of graph are swarm members and edges are communication or sensing links of the members. These methods split into structural formulations and dynamic consensus protocols.

<p align="center">
  <img src="images/swarm_graph_formation.png" alt="Swarm Graph-Based Formation" width="700" />
</p>

##### Structural and Constraint-Based Graphs

Structural graph methods acts the network topology as static distance constraints, without iterative consensus rounds. Persistent formation control, for example, models the interaction topology as a minimally weighted persistent graph [11], [12]. Each drone enforces these edge weights directly inside its movement controllers contrains or costs as fixed neighbor distances. Because it solves those constraints locally without multi-round consensus messages. With this feature, the swarm avoids convergence delays and inconsistency on lossy links.

##### Consensus-Based Dynamic Graphs

Consensus-based graph methods coordinate drones dynamically by sharing position, velocity, and formation offsets over active communication links [5], [7], [13], [14]. Each swarm member runs a distributed feedback law that tries to reduce tracking error relative to its neighbors.

Liu et al. [13] showed that consensus protocols over fixed graphs guarantee stability and velocity convergence during formation changes. When packet drops or range limits cause time-varying topologies, Dong et al. [7], [14] proved that formation tracking remains stable as long as the communication graph stays connected over time. Han et al. [5] showed that directed containment graphs keep follower drones inside the safe boundary spanned by moving leaders. Consensus allows to the formation deform around obstacles and recover without a central computer, when the network has enough network bandwidth to converge until control loop deadlines end.

#### Loose Formation Approaches

When exact geometric slots are not needed, such as during open-field transit, wide-area search, or loitering, swarms use loose formation control [6], [12]. Decentralized cohesive controllers keep distances between swarm members within a safe minimum and maximum range. Bayezit and Fidan [12] implemented cohesive controllers with smooth switching functions and virtual target tracking to hold the group together without constant high-frequency adjustments. Hafez et al. [6] combined Reynolds flocking rules (separation, cohesion, and alignment) with predictive control so multirotor swarms can deform around obstacles. Loose formations lower actuator control, save battery, and lowers conserns about slot allocation when turbulence or obstacles deform the swarm formation.

<p align="center">
  <img src="images/swarm_loose_formation.png" alt="Swarm Loose Cohesive Formation" width="700" />
</p>



### 3.1.4 Swarm Movement Controller Architectures

Trajectory tracking in multirotor swarms generally uses one of three control strategies [15].

#### Classical Cascaded Linear Tracking (PID and LQR)

Cascaded PID and LQR architectures separate translational tracking from attitude dynamics [15]. They are very light to compute, but they rely on near hover assumptions when on multicopters and cannot handle fast maneuvers accurectly on high drag. Since linear controllers do not enforce hard limits on states or actuators, rapid setpoint changes risk actuator saturation and trajectory overshoot in close formations.

#### Nonlinear and Robust Controllers (SMC and Backstepping)

Nonlinear schemes like Sliding Mode Control (SMC) and backstepping model 6-DOF airframe dynamics directly and reject wind disturbances [15], [16]. However, they are reactive, can cause high-frequency actuator chattering, and lack a built-in way to enforce velocity, acceleration, or separation limits over a future horizon.

#### Distributed Model Predictive Control (DMPC)

Distributed Model Predictive Control (DMPC) avoids central processing bottlenecks by having each drone solve a constrained quadratic optimization problem locally over a receding horizon [6], [17]:

```math
\min_{\mathbf{u}_i} \sum_{k=0}^{N_p} \left( \|\mathbf{x}_i(k) - \mathbf{x}_{ref,i}(k)\|_{\mathbf{Q}}^2 + \|\mathbf{u}_i(k)\|_{\mathbf{R}}^2 \right) \quad \text{s.t.} \quad \mathbf{x}_{min} \le \mathbf{x}_i \le \mathbf{x}_{max}, \quad \mathbf{u}_{min} \le \mathbf{u}_i \le \mathbf{u}_{max}
```

Adding physical airframe tilt lag as a first-order acceleration filter in the state model lets DMPC account for motor and attitude inertia during prediction, which prevents overshoot and maintains safe separation between vehicles [15], [16].


## 3.2 Technology Review & Architecture Rationale

| Component | Evaluated Alternatives | Selected Technology | Rationale |
| :--- | :--- | :--- | :--- |
| Autopilot Firmware | ArduPilot, Betaflight | PX4 (Offboard Mode) | Connects directly to ROS 2 via uXRCE-DDS and accepts high-rate velocity and acceleration commands. |
| Swarm Topology | Centralized GCS, Leader-Follower, Dynamic Leader Election | Leaderless peer to peer mesh | No single point of failure or leader bottleneck. Every drone plans locally and syncs modes and trajectories peer-to-peer.  |
| Swarm Controller | PID/LQR, Sliding Mode (SMC), Full NMPC | Linear DMPC | Ensures high accuracy than PID-LQR, both computationaly and coding is easy to understand and not hard to implement like NMPC |
| Task Allocation | Hungarian Algorithm | Auction Based Allocation and CBBA | Because of we will use decentralized system, hungarian not appliable. First phase auction based allocation will be used on swarm, more complex tasks CBBA will be a substituation |
| Swarm Formation | Virtual Structure | Both Graph Based and Loose Formation | Graph based and loose formations will be supported under different modes, for rigid formation virtual structure are not good enough to apply it on narrow spaces |
| QP Solver | CasADi, qpOASES | OSQP + Eigen3 | Supports C++ and easy to implement in embedded devices |
| Mode Switching | Separate Controller per Mode, Virtual Rigid Frame | Parametric Cost on MPC's Cost Function Weights | Switches between Hold, Formation, Cohesion, and Joystick modes at runtime just by changing cost weights. |
| Middleware | Raw UDP, MAVLink Routing | ROS 2 (DDS) and uXRCE-DDS | ROS both has Python and C++ implementation, uXRCE-DDS gives ability to reach directly PX4 uORB topic with ROS2 |
| Collision Avoidance | Potential Fields (APF), Velocity Obstacles, Intent Prediction | Handled by MPC Cost Function with Future horizon sharing | Drones share planned future steps over ROS 2 topics |
| Simulation | AirSim, Isaac Sim, Webots | Gazebo + PX4 SITL | Has native ROS 2 and PX4 support and also we can run headless mode for low GPU usage |

---

# 4. References

[1] Y. Zhou, B. Rao, and W. Wang, "UAV swarm intelligence: Recent advances and future trends," *IEEE Access*, vol. 8, pp. 183856–183878, 2020, doi: 10.1109/ACCESS.2020.3028865.

[2] Y. Alqudsi and M. Makaraci, "UAV swarms: research, challenges, and future directions," *Journal of Engineering and Applied Science*, vol. 72, no. 1, Art. no. 12, 2025, doi: 10.1186/s44147-025-00582-3.

[3] R. W. Beard and T. W. McLain, "Multiple UAV cooperative search under collision avoidance and limited range communication constraints," in *Proc. 42nd IEEE Int. Conf. Decision and Control (CDC)*, Maui, HI, USA, Dec. 2003, vol. 1, pp. 25–30, doi: 10.1109/CDC.2003.1272530.

[4] K. Choutri, M. Lagha, L. Dala, and M. Lipatov, "Quadrotors UAVs swarming control under leader-followers formation," in *Proc. 22nd Int. Conf. System Theory, Control and Computing (ICSTCC)*, Sinaia, Romania, Oct. 2018, pp. 794–799, doi: 10.1109/ICSTCC.2018.8540702.

[5] T. Han, M. Chi, Z.-H. Guan, B. Hu, J.-W. Xiao, and Y. Huang, "Distributed three-dimensional formation containment control of multiple unmanned aerial vehicle systems," *Asian Journal of Control*, vol. 19, no. 3, pp. 1103–1113, May 2017, doi: 10.1002/asjc.1445.

[6] A. T. Hafez, S. N. Givigi, and S. Yousefi, "Unmanned aerial vehicles formation using learning based model predictive control," *Asian Journal of Control*, vol. 20, no. 3, pp. 1014–1026, May 2018, doi: 10.1002/asjc.1774.

[7] X. Dong, Y. Zhou, Z. Ren, and Y. Zhong, "Time-varying formation control for unmanned aerial vehicles with switching interaction topologies," *Control Engineering Practice*, vol. 46, pp. 26–36, Jan. 2016, doi: 10.1016/j.conengprac.2015.10.002.

[8] Z. Zhou, J. Feng, B. Gu, B. Ai, S. Mumtaz, J. Rodriguez, and M. Guizani, "When mobile crowd sensing meets UAV: Energy-efficient task assignment and route planning," *IEEE Transactions on Communications*, vol. 66, no. 11, pp. 5526–5538, Nov. 2018, doi: 10.1109/TCOMM.2018.2857461.

[9] N. H. M. Li and H. H. T. Liu, "Formation UAV flight control using virtual structure and motion synchronization," in *Proc. American Control Conf. (ACC)*, Seattle, WA, USA, Jun. 2008, pp. 1782–1787, doi: 10.1109/ACC.2008.4586750.

[10] J. Wen, G. Zhao, S. Huang, and C. Zhao, "UAV three-dimensional formation keeping controller design," in *Proc. Chinese Automation Congress (CAC)*, Hangzhou, China, Nov. 2019, pp. 4603–4608, doi: 10.1109/CAC48633.2019.8996921.

[11] D. Yu and C. L. P. Chen, "Distributed generation and control of persistent formation for multi-agent systems," in *Proc. 4th Int. Conf. Information, Cybernetics and Computational Social Systems (ICCSS)*, Dalian, China, Jul. 2017, pp. 142–147, doi: 10.1109/ICCSS.2017.8091401.

[12] İ. Bayezit and B. Fidan, "Distributed cohesive motion control of flight vehicle formations," *IEEE Transactions on Industrial Electronics*, vol. 60, no. 12, pp. 5763–5772, Dec. 2013, doi: 10.1109/TIE.2012.2235391.

[13] L. Liu, X. Liang, C. Zhu, and L. He, "Distributed cooperative control for UAV swarm formation reconfiguration based on consensus theory," in *Proc. 2nd Int. Conf. Robotics and Automation Engineering (ICRAE)*, Shanghai, China, Dec. 2017, pp. 294–298, doi: 10.1109/ICRAE.2017.8291398.

[14] X. Dong, Y. Zhou, Z. Ren, and Y. Zhong, "Time-varying formation tracking for second-order multi-agent systems subjected to switching topologies with application to quadrotor formation flying," *IEEE Transactions on Industrial Electronics*, vol. 64, no. 6, pp. 5014–5024, Jun. 2017, doi: 10.1109/TIE.2016.2627019.

[15] H. Mo and G. Farid, "Nonlinear and adaptive intelligent control techniques for quadrotor UAV – A survey," *Asian Journal of Control*, vol. 21, no. 2, pp. 989–1008, Mar. 2019, doi: 10.1002/asjc.1758.

[16] S. Islam, P. X. Liu, and A. El Saddik, "Robust control of four-rotor unmanned aerial vehicle with disturbance uncertainty," *IEEE Transactions on Industrial Electronics*, vol. 62, no. 3, pp. 1563–1571, Mar. 2015, doi: 10.1109/TIE.2014.2365151.

[17] Y. Liu, J. M. Montenbruck, D. Zelazo, M. Odelga, S. Rajappa, H. H. Bülthoff, F. Allgöwer, and A. Zell, "A distributed control approach to formation balancing and maneuvering of multiple multirotor UAVs," *IEEE Transactions on Robotics*, vol. 34, no. 4, pp. 870–882, Aug. 2018, doi: 10.1109/TRO.2018.2853706.

[18] Y. Fu, Y. Zhang, and X. Yu, "An advanced sense and collision avoidance strategy for unmanned aerial vehicles in landing phase," *IEEE Aerospace and Electronic Systems Magazine*, vol. 31, no. 9, pp. 40–52, Sep. 2016, doi: 10.1109/MAES.2016.150166.

[19] J. Wang and M. Xin, "Integrated optimal formation control of multiple unmanned aerial vehicles," *IEEE Transactions on Control Systems Technology*, vol. 21, no. 5, pp. 1731–1744, Sep. 2013, doi: 10.1109/TCST.2012.2218815.

[20] G.-C. Luo, J.-Q. Yu, Y.-S. Mei, and S.-Y. Zhang, "UAV path planning in mixed-obstacle environment via artificial potential field method improved by additional control force," *Asian Journal of Control*, vol. 17, no. 5, pp. 1600–1610, Sep. 2015, doi: 10.1002/asjc.960.

[21] J. Zhang, J. Yan, and P. Zhang, "Fixed-wing UAV formation control design with collision avoidance based on an improved artificial potential field," *IEEE Access*, vol. 6, pp. 78342–78351, 2018, doi: 10.1109/ACCESS.2018.2885003.

[22] S.-C. Han, H. Bang, and C.-S. Yoo, "Proportional navigation-based collision avoidance for UAVs," *International Journal of Control, Automation, and Systems*, vol. 7, no. 4, pp. 553–565, Aug. 2009, doi: 10.1007/s12555-009-0407-1.

[23] Y. Lin and S. Saripalli, "Sampling-based path planning for UAV collision avoidance," *IEEE Transactions on Intelligent Transportation Systems*, vol. 18, no. 11, pp. 3179–3192, Nov. 2017, doi: 10.1109/TITS.2017.2673778.

[24] D. R. Reddy, “Speech recognition by machine: A review,” Proceedings of the IEEE, c. 64, sayı 4, ss. 501–531, 1976.

[25] A. Baevski, H. Zhou, A. Mohamed ve M. Auli, “wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations,” 2020, arXiv:2006.11477.

[26] A. Henry, S. Rossato, C. Graff, S. Huet, and J.-E. Gomez-Balderas, “End-to-end voice intent recognition for spontaneous human-drone interaction with naive users,” *arXiv preprint arXiv:2606.24910*, Jun. 2026, doi: 10.48550/arXiv.2606.24910.

[27] E. Bastianelli, A. Vanzo, P. Swietojanski, and V. Rieser, “SLURP: A spoken language understanding resource package,” arXiv preprint arXiv:2011.13205, Nov. 2020, doi: 10.48550/arXiv.2011.13205.

</div>