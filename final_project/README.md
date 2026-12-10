# Final Project

# 🌻 Sunny — An Interactive AI Sunflower Companion


**Physical Computing Final Project | Fall 2026**


**Team Members:** Mandy Mao and Wenqing Pan


**Technologies:** Raspberry Pi 5, Python, OpenCV, MediaPipe, Vosk, OpenAI API, Servo Motors


---


## 1. Project Overview & Motivation


### 1.1 Introduction


Sunny is an interactive AI-powered sunflower companion that combines computer vision, physical movement, voice recognition, and conversational AI.


Unlike traditional voice assistants that mainly respond to commands, Sunny can notice when someone approaches, follow their movement, recognize hand gestures, and start conversations on its own.


Sunny uses a sunflower-shaped design to create a friendly and expressive character. Just as a real sunflower turns toward sunlight, Sunny turns toward people.


Our goal was to explore how physical movement and natural conversation can make interactions with AI feel more engaging, personal, and emotionally expressive.

### 1.2 Motivation


Most AI assistants exist on phones, computers, or smart speakers. They can answer questions, but they often lack physical expressions and awareness of their surroundings.


We wanted to create an AI companion that feels more present in a user's environment.


Instead of waiting for someone to press a button or type a question, Sunny can:


- Notice when a person approaches.
- Physically turn toward the person.
- Greet people through voice and gestures.
- Maintain a natural conversation.
- React when the user becomes quiet.
- Return to a resting position when no one is nearby.


We believe small physical interactions can make technology feel warmer and more approachable.


### 1.3 Target Users and User Experience


Sunny is designed for students and people who spend long periods studying or working at their desks.


We wanted Sunny to feel like a friendly desk companion rather than a traditional assistant.


A typical interaction looks like this:


1. A user approaches Sunny.
2. Sunny detects the user's face and raises its head.
3. Sunny turns toward the user and may start a friendly conversation.
4. The user waves, and Sunny recognizes the gesture and responds.
5. The user says "Hey" and asks Sunny a question.
6. Sunny answers using its AI-generated voice.
7. The user continues talking without repeating the wake word.
8. If the user becomes quiet, Sunny may make a playful comment.
9. The user says "Goodbye, Sunny" to end the conversation.
10. When the user leaves, Sunny eventually lowers its head and rests.


Our main design question was:


**Can physical movement, gesture recognition, and conversational AI make a simple desk companion feel more alive and engaging?**


---
## 2. Planning & Initial Concept

Our initial project concept was developed and submitted
on November 9, 2026.
[View Original Project Proposal](<final_project/Final Project Concept.pdf>)

### 2.1 Original Concept


Our initial concept was to create a sunflower-shaped interactive device powered by a Raspberry Pi.


The original design included a camera, two servo motors, a microphone, and a speaker.


We wanted Sunny to recognize people and physically respond to their presence.


Our initial planned features included:


- **Face Detection:** Recognize when someone appears in front of Sunny.
- **Face Tracking:** Rotate the sunflower head left and right to follow the user.
- **Resting and Waking:** Lower its head when no one is present and raise it when someone approaches.
- **Voice Interaction:** Listen to spoken questions and provide AI-generated responses.
- **LED Feedback:** Use lights to indicate states such as listening, thinking, or resting.
- **Additional Interaction Ideas:** Explore touch input, weather information, and expressive movements if time allowed.


As the project developed, we changed some of these ideas to focus more on natural conversation, gesture recognition, and Sunny's personality.

<p align="center">
  <img src="final_project/initial.jpg" width="600">
  <br>
  <em>Figure 1. Concept sketch of Sunny.</em>
</p>

### 2.2 Project Timeline


| Date | Planned Tasks |
|---|---|
| November 9 | Develop and submit the original project concept, motivation, materials, and fallback plan. |
| November 11–16 | Set up Raspberry Pi, camera, and servo motors. Develop initial face detection and tracking. |
| November 17–22 | Implement microphone input, speech recognition, AI responses, and voice output. |
| November 23–30 | Integrate hardware and software. Develop the physical sunflower structure. |
| Week of December 1 | Complete functional check-off and demonstrate the core technical interaction. |
| December 2–6 | Test interactions, improve recognition accuracy, resolve integration problems, and prepare the final system. |
| December 7 | Present and demonstrate Sunny in class. |
| December 8–14 | Finish documentation, user testing evidence, technical archive, and reflection. |


### 2.3 Materials and Components


| Component | Purpose |
|---|---|
| Raspberry Pi 5 | Main computing device that runs Sunny's software. |
| USB Webcam | Captures images for face detection, tracking, and gesture recognition. |
| Microphone | Records wake words and user questions. |
| USB Speaker | Plays Sunny's AI-generated voice. |
| Two Servo Motors | Control horizontal rotation and vertical head movement. |
| SparkFun Pi Servo pHAT v2 | Controls the servo motors through the Raspberry Pi. |
| Sunflower Structure | Gives Sunny its physical appearance and personality. |
| Wires and Power Supply | Connect and power the electronic components. |


### 2.4 Fallback Plan


We understood that combining physical hardware with AI could create technical challenges.


We developed several fallback options:


| Potential Problem | Fallback Plan |
|---|---|
| Face tracking is unreliable | Use simpler left, center, and right movement positions. |
| Servo movement is unstable | Reduce the number of movements and focus on basic rotation. |
| Speech recognition does not work consistently | Use a limited set of predefined voice commands. |
| AI conversation has too much latency | Use shorter responses or predefined conversational interactions. |
| Physical construction takes longer than expected | Use a simplified temporary structure while preserving the working interaction. |
| Additional features cannot be completed | Prioritize face tracking and voice interaction over optional features. |


Our main priority was to complete a functioning system before adding more advanced interactions.


---

## 3. Initial Design Exploration


### 3.1 Early Design Ideas


We explored how a sunflower could communicate attention and personality through simple physical movements.


The sunflower head was designed to rotate horizontally to follow people. A second servo would control the vertical movement of the flower, allowing Sunny to appear awake or asleep.


We also considered how users would recognize Sunny's current state without relying on a screen.


The design focused on three main ideas:


**Physical Awareness**


Sunny should recognize when someone is nearby and physically react to their presence.


**Natural Interaction**


Users should be able to interact through everyday actions such as speaking and waving.


**Expressive Personality**


Sunny should feel like a friendly character rather than a collection of electronic components.


### 3.2 Original Sketches


The following sketches and notes document our original design exploration before implementation.


**Initial Concept Sketch**


<p align="center">
  <img src="final_project/initial%20idea%20sketch.jpg" width="600">
  <br>
  <em>Figure 1. Concept sketch of Sunny.</em>
</p>


**Hardware and Component Layout**

<p align="center">
  <img src="final_project/Hardware%20sketch.jpg" width="600">
  <br>
  <em>Figure 2. Hardware and component layout of Sunny.</em>
</p>


**Mechanical Movement Design**


<p align="center">
  <img src="final_project/servo%20movement%20sketch.jpg" width="600">
  <br>
  <em>Figure 3. Servo movement sketch illustrating Sunny's pan and tilt mechanisms.</em>
</p>


These materials show how we explored the physical design, component positions, and possible user interactions.


---

## 4. First Prototype & Technical Exploration


### 4.1 First Hardware Prototype


Our first prototype focused on the core hardware interaction.


We connected the Raspberry Pi, webcam, and two servo motors. We used OpenCV to detect faces through the camera and controlled the motors using the SparkFun Servo pHAT.


The initial prototype could:


- Detect a face through the webcam.
- Identify the approximate horizontal position of the face.
- Rotate the sunflower head toward the detected face.
- Raise or lower the head depending on whether a face was present.


This prototype helped us confirm that camera input could control physical movement in real time.


**[Insert photo of the first Raspberry Pi, camera, and servo prototype here]**


**[Insert early face-tracking demonstration video here]**


### 4.2 First Voice Interaction Prototype


After completing the basic movement system, we started developing Sunny's voice interaction.


We experimented with local speech recognition and basic text-to-speech.


Our initial approach could recognize simple spoken input and generate responses, but several problems affected the experience.


**Problems We Identified**


1. **Speech Recognition Accuracy:** The local recognition system sometimes struggled with longer questions or natural sentences.
2. **Mechanical Voice:** Early text-to-speech output sounded robotic and did not match Sunny's friendly personality.
3. **Limited Conversation:** Users had to repeat the wake word to ask follow-up questions.
4. **Slow Interaction:** Recording, processing, and audio playback created noticeable delays.
5. **Disconnected Behaviors:** Face tracking and voice interaction worked independently, but they did not yet feel like one coordinated character.


These problems helped us identify which aspects of Sunny needed further development.


### 4.3 Functional Check-Off


Our central technical challenge was connecting user input to a meaningful physical or spoken response.


The core interaction loop was:


**User Presence → Camera Detection → Software Processing → Servo Movement**


We also developed a voice interaction loop:


**User Speech → Speech Recognition → AI Response → Audio Playback**


These two loops became the foundation of Sunny's final integrated system.


**[Insert functional check-off date, evidence, and outcome here]**


---
---


## 5. Design Iterations


During development, we revised Sunny's recognition, voice, interaction flow, personality, and physical design.


Our goal was not only to add more features, but also to improve the overall interaction experience.


### Iteration 1 — Improving Speech Recognition


**Initial Design**


We experimented with Vosk for local speech recognition.


**Problem**


Vosk was useful for simple commands, but recognizing longer and more conversational questions was less reliable in our setup.


**Improvement**


We kept Vosk for detecting the short wake word "Hey" and introduced OpenAI speech-to-text to transcribe full user questions.


**Reasoning**


This hybrid approach allowed us to keep a lightweight local wake-word mechanism while improving the accuracy of natural-language questions.


**Result**


Sunny became better at understanding more varied user questions during development.


### Iteration 2 — Creating a More Expressive Voice


**Initial Design**


Sunny used basic text-to-speech that sounded mechanical.


**Problem**


The voice did not match the friendly personality we wanted Sunny to express.


**Improvement**


We integrated OpenAI text-to-speech and adjusted the voice instructions to create a brighter, warmer, and more conversational speaking style.


We also kept eSpeak as a fallback.


**Reasoning**


Voice is an important part of Sunny's personality. A more expressive voice could make the interaction feel less mechanical.


### Iteration 3 — Making Conversations More Natural


**Initial Design**


The user needed to use a wake word for each question.


**Problem**


Repeatedly saying "Hey" interrupted the flow of a conversation.


**Improvement**


We introduced continuous conversation behavior.


After the first wake word, Sunny could listen for additional questions without requiring the user to repeat "Hey."


We also added short-term conversation history so Sunny could respond with some awareness of previous messages.


**Reasoning**


Natural conversations involve multiple turns and shared context. We wanted Sunny to feel like a companion rather than a command-response device.


### Iteration 4 — Adding Gesture Interaction


**Initial Design**


Sunny mainly responded to faces and spoken input.


**Problem**


The interaction depended heavily on speaking, and Sunny had limited ways to recognize nonverbal communication.


**Improvement**


We integrated MediaPipe gesture recognition to detect an open palm or waving gesture.


Sunny could respond to the gesture with a spoken greeting.


**Challenge**


When a user waved in front of the camera, their hand sometimes blocked their face. This affected face detection and could interfere with gesture recognition.


**Solution**


We improved gesture handling so hand recognition could work more reliably when the face was briefly obscured.


We also adjusted gesture timing and cooldown behavior to reduce repeated or unwanted greetings.


**Relevant Code:** `gesturetest.py`, `sunny_social_wavefix.py`


### Iteration 5 — Developing Sunny's Personality


**Initial Design**


Sunny mainly waited for user commands.


**Problem**


Even with face tracking and speech recognition, Sunny sometimes felt passive.


**Improvement**


We added several social behaviors:


- Spontaneous comments when Sunny detects someone nearby.
- A cheerful sunflower personality.
- Context-aware conversational responses.
- Playful reactions when the user becomes quiet.
- Short-term conversation memory.
- A goodbye command that clearly ends the conversation.


**Reasoning**


We wanted Sunny to have a stronger sense of personality and create a more engaging experience.


However, we also had to consider timing. Sunny should not interrupt users while they are speaking or repeatedly react to the same gesture.


### Iteration 6 — Final System Integration


**Problem**


Individual features could work correctly during isolated tests but behave differently when running simultaneously.


For example, gesture recognition, voice recording, and speech playback could compete for attention.


**Improvement**


We refined the coordination among the different components and added clearer interaction states.


We also adjusted microphone sensitivity, conversation timing, gesture cooldowns, and goodbye handling.


**Result**


The final system combined computer vision, movement, voice interaction, gesture recognition, and personality into one interactive device.


### Summary of Design Changes


| Area | Initial Version | Final Version |
|---|---|---|
| Speech Recognition | Mainly local recognition | Vosk wake word + OpenAI transcription |
| Voice | Basic mechanical speech | More expressive AI-generated voice |
| Conversation | Separate question-and-answer interactions | Continuous conversation with short-term memory |
| Gestures | No integrated hand greeting | Open-palm / wave recognition |
| Personality | Mostly reactive | Proactive comments and playful responses |
| Silence | No special behavior | Context-aware silence reactions |
| Conversation Ending | Less explicit session control | Dedicated goodbye behavior |
| Physical Design | Exposed hardware prototype | Sunflower-shaped interactive companion |


**[Insert before-and-after prototype photos here]**


**[Insert development screenshots or relevant GitHub commit links here]**

---


## 6. Final System & Implementation


### 6.1 Final System Overview


Sunny integrates computer vision, natural-language processing, gesture recognition, and physical actuation.


The Raspberry Pi acts as the central controller.


The camera and microphone provide environmental inputs. The software processes these inputs and decides how Sunny should respond.


The response may involve moving the sunflower head, speaking, or both.


### 6.2 System Architecture


```text
                      USER
                        |
            +-----------+-----------+
            |                       |
          CAMERA                MICROPHONE
            |                       |
     +------+-------+         +-----+------+
     |              |         |            |
   OpenCV        MediaPipe    Vosk     Voice Recording
     |              |         |            |
Face Detection   Gesture    Wake Word    OpenAI STT
     |           Recognition    |            |
     |              |           +------+-----+
     |              |                  |
     |              |             AI Conversation
     |              |                  |
     |              |             Conversation Memory
     |              |                  |
     |              |              OpenAI TTS
     |              |                  |
     +-------+------+------------------+
             |
      SUNNY CONTROLLER
             |
     +-------+--------+
     |                |
  SERVO MOTORS      SPEAKER
     |                |
 Physical Movement   Voice Response
     |                |
     +-------+--------+
             |
      USER INTERACTION
```


### 6.3 Hardware Implementation


**Raspberry Pi 5**


The Raspberry Pi runs Sunny's Python application and coordinates the camera, microphone, speaker, and servo controller.


**Webcam**


The webcam provides video frames for face and gesture recognition.


**Servo Motors**


Two servo motors control Sunny's head movement:


- **Channel 0 — Pan:** Rotates the sunflower head horizontally.
- **Channel 1 — Tilt:** Raises or lowers the sunflower head.


**Servo Controller**


We used the SparkFun Pi Servo pHAT v2 to control the servo motors through I²C.


**Microphone**


The microphone captures the initial wake word and subsequent spoken questions.


**Speaker**


The USB speaker plays Sunny's greetings and AI-generated responses.


<p align="center">
  <img src="final_project/final%20hardware%20wiring%20diagram.png" width="600">
  <br>
  <em>Final hardware wiring diagram of Sunny, illustrating the connections between the Raspberry Pi, servo controller, webcam, speaker, and two servo motors.</em>
</p>

<p align="center">
  <img src="final_project/internal%20components.jpg" width="600">
  <br>
  <em>Internal hardware assembly of Sunny, showing the electronic components and custom 3D-printed servo mounting structure.</em>
</p>


<p align="center">
  <img src="final_project/final%20device.jpg" width="600">
  <br>
  <em>Final assembled Sunny prototype — an interactive AI-powered sunflower companion.</em>
</p>


### 6.4 Software Implementation


| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Face detection and tracking |
| MediaPipe | Hand gesture recognition |
| Vosk | Local wake-word recognition |
| OpenAI Speech-to-Text | Transcription of spoken questions |
| OpenAI Chat Model | Generates conversational responses |
| OpenAI Text-to-Speech | Generates Sunny's spoken voice |
| eSpeak | Fallback speech synthesis |
| SparkFun Servo Library | Controls pan and tilt servo motors |
| Raspberry Pi OS | Operating environment |


### 6.5 Final Interactive Features


**1. Face Detection and Tracking**


Sunny detects a user's face through the webcam and rotates horizontally to follow the user's movement.


**2. Resting and Waking**


Sunny raises its head when a person appears and lowers its head after the person leaves.


**3. Wake-Word Detection**


Users can say "Hey" to begin a voice interaction.


**4. Natural AI Conversation**


Sunny records the user's speech, transcribes it, generates a conversational response, and plays the response aloud.


**5. Continuous Conversation**


Users can ask follow-up questions without repeating the wake word during an active conversation.


**6. Conversation Memory**


Sunny keeps a limited amount of recent conversation history to support contextual responses.


**7. Gesture Recognition**


Sunny can recognize an open palm or wave and respond with a greeting.


**8. Spontaneous Interaction**


In demo mode, Sunny can initiate a short conversation when someone is nearby.


**9. Silence Reaction**


Sunny can make a playful comment when the user remains silent during an active conversation.


**10. Goodbye Detection**


When the user says "Goodbye, Sunny," the conversation closes and Sunny waits for a new wake word.


### 6.6 Features Not Included in the Final Version


Our original concept included additional possibilities such as LED status indicators, a touch sensor, and weather information.


We decided not to include these features in the final implementation.


Instead, we focused on improving the reliability and naturalness of the core interaction.


This decision helped us prioritize features that directly contributed to Sunny's personality and user experience.


---

## 7. Functional Testing & Verification


We tested the individual components before integrating them into the final Sunny program.


### 7.1 Hardware Testing


| Component | Testing Objective | Development Outcome |
|---|---|---|
| Webcam | Detect and track a user's face | Face tracking was implemented. |
| Pan Servo | Move the head horizontally | Pan movement was implemented. |
| Tilt Servo | Support resting and waking behavior | Tilt movement was implemented. |
| Microphone | Capture spoken input | Recording was integrated into the voice system. |
| Speaker | Play generated responses | Audio playback was integrated. |
| Gesture Recognition | Detect an open palm or wave | Gesture recognition was implemented and refined. |


### 7.2 Software Testing


We tested wake-word recognition, speech transcription, text-to-speech, conversation management, and interaction timing.


We also implemented logic-only tests for goodbye detection and conversation state handling.


The development self-test reported:


- 8 positive goodbye phrase tests passed.
- 7 negative goodbye phrase tests passed.
- Conversation termination worked as expected in the logic test.
- The silence reaction was not triggered after the simulated goodbye.


These checks verified specific software behaviors. They did not replace real-world hardware testing or testing with human participants.


### 7.3 Functional Interaction Loop


The final system demonstrates two connected technical loops:


**Physical Interaction**


```text
Camera Input
   ↓
Face Detection
   ↓
Position Calculation
   ↓
Servo Control
   ↓
Sunflower Head Movement
```


**Conversational Interaction**


```text
Microphone Input
   ↓
Speech Recognition
   ↓
AI Response Generation
   ↓
Text-to-Speech
   ↓
Speaker Output
```


[Watch Sunny's Functional Check-off Video](https://drive.google.com/file/d/1uSN-nadb_1E_X4hMEHWbaO0G_Z36IzQR/view?usp=sharing)

## 8. User Testing with Real Participants

### 8.1 Testing Objective and Plan

The goal of our user testing was to evaluate whether Sunny's interactions were intuitive, engaging, and natural.

We invited participants to interact with Sunny without explaining all of its functions in advance. We focused on the following interactions:

- Approaching Sunny and observing its waking and face-tracking behaviors.
- Waving at Sunny to trigger a greeting.
- Initiating a voice conversation and asking follow-up questions.
- Observing Sunny's spontaneous comments and reactions to silence.
- Exploring Sunny's personality and overall interaction experience.

**Testing Date:** December 1–6, 2026

**Testing Location:** Tata Innovation Center and a residential setting

**Participants:** 3 participants

### 8.2 User Testing Photos

### 8.2 User Testing Photos

<p align="center">
  <img src="final_project/p1.jpg" width="30%">
  <img src="final_project/p2.jpg" width="30%">
  <img src="final_project/p3.jpg" width="30%">
  <br>
  <em>Three participants interacting with Sunny during user testing.</em>
</p>

### 8.3 Observations and User Feedback

| Interaction | Observations and Evaluation |
|---|---|
| Face tracking and movement | Sunny's ability to follow a person's face provides immediate physical feedback. |
| Gesture recognition | Waving provides an additional way to initiate interaction without relying entirely on voice commands. |
| Voice interaction | Continuous conversation allows users to ask follow-up questions without repeatedly using the wake word. Background noise remains a challenge for speech recognition. |
| Personality and spontaneous behaviors | Spontaneous comments and reactions to silence are designed to make Sunny feel more expressive and less like a conventional voice assistant. |
| Overall experience | The combination of physical movement, conversation, and personality supports the experience of interacting with a companion rather than simply operating a device. |

**Paraphrased Participant Feedback**

> I like how Sunny follows me when I move around. It makes the sunflower feel alive rather than just being a decoration.
>
> — Participant 1

> The waving interaction is really cute and intuitive. However, sometimes Sunny has difficulty hearing me when there is background noise.
>
> — Participant 2

> I think Sunny has an interesting personality. I especially like how it starts talking on its own and asks me why I stopped talking. It feels more like a little companion.
>
> — Participant 3

### 8.4 Design Improvements and Reflection

Throughout the development and testing process, we made several improvements to Sunny's interaction design.

| Design Limitation | Design Improvement |
|---|---|
| Inconsistent speech recognition | Improved the audio input and speech recognition pipeline. |
| Limited conversational continuity | Enabled follow-up conversations without requiring users to repeat the wake word. |
| Limited ways to initiate interaction | Added wave recognition as an alternative to voice-based interaction. |
| Passive behavior when users were not speaking | Introduced spontaneous comments and prompts during periods of silence. |

**Reflection**

Through the development and testing process, we learned that creating an engaging interactive companion requires more than implementing individual technical functions. The timing of responses, physical movements, and personality all contribute to the overall interaction experience.

We also recognized that environmental conditions, particularly background noise, can affect the reliability of voice interaction. In future iterations, we would further improve speech recognition in noisy environments and refine the timing of Sunny's spontaneous behaviors to make interactions feel more natural.

---


## 9. Code Archive & Reproduction Guide

This section provides the source code, 3D printing files, and assembly instructions needed to reproduce Sunny.

### 9.1 GitHub Repository

**GitHub:** [WenqingPan-Lucy / Interactive-Lab-Hub](https://github.com/WenqingPan-Lucy/Interactive-Lab-Hub/tree/WenqingPan_Lab)

**Project Directory:** [final_project/](https://github.com/WenqingPan-Lucy/Interactive-Lab-Hub/tree/WenqingPan_Lab/final_project)

**Branch:** `WenqingPan_Lab`

**Project Documentation:** [FinalProject.md](https://github.com/WenqingPan-Lucy/Interactive-Lab-Hub/blob/WenqingPan_Lab/FinalProject.md)

All source code, fabrication files, and supporting documentation are archived in the GitHub repository.

### 9.2 Source Code Archive

**Final Implementation**

| File | Description |
|---|---|
| [sunny_final.py](final_project/sunny_final.py) | Final application entry point and integrated interaction logic. |
| [ai_service.py](final_project/ai_service.py) | AI-related helper functions. |

**Development and Iteration Files**

| File | Description |
|---|---|
| [sunny_social_wavefix.py](final_project/sunny_social_wavefix.py) | Integration of gesture recognition and social interactions. |
| [sunny_social_fixed.py](final_project/sunny_social_fixed.py) | Conversation control, timing, voice activity detection, and memory handling. |
| [sunny_stt.py](final_project/sunny_stt.py) | Speech-to-text processing. |
| [sunny_tts.py](final_project/sunny_tts.py) | AI-generated voice output and fallback speech. |
| [sunny_wave.py](final_project/sunny_wave.py) | Wake-word and foundational interaction functionality. |
| [sunny_full.py](final_project/sunny_full.py) | Earlier integrated implementation of Sunny's core features. |

**Hardware and Interaction Testing Files**

| File | Description |
|---|---|
| [gesturetest.py](final_project/gesturetest.py) | Hand gesture recognition testing with MediaPipe. |
| [tracking.py](final_project/tracking.py) | Face-tracking development and testing. |
| [tilttest.py](final_project/tilttest.py) | Servo tilt movement testing. |

These files document both the final implementation and the technical development process.

### 9.3 3D Models and Fabrication

Sunny's physical structure was designed using Fusion 360, and the models were prepared for 3D printing using Bambu Studio.

The physical structure consists of three main 3D-printed components: the flowerpot base, the flowerpot top, and the internal servo support.

<p align="center">
  <img src="final_project/3D.png" width="600">
  <br>
  <em>3D models of Sunny's physical components.</em>
</p>

**3D Printing Files**

| Component | Description | File |
|---|---|---|
| Flowerpot Base | Bottom structure of the flowerpot. | [vase base2.3mf](final_project/vase%20base2.3mf) |
| Flowerpot Top | Top cover of the flowerpot. | [vase top1.3mf](final_project/vase%20top1.3mf) |
| Internal Servo Support | Internal structure for mounting and supporting the servo motors. | [support2.gcode.3mf](final_project/support2.gcode.3mf) |

These files can be used to reproduce Sunny's custom physical structure. Review the printer compatibility and printing settings before fabrication.


### 9.4 Software Setup


The project was developed on a Raspberry Pi 5 using Python.


**Step 1 — Clone the Repository**


```bash
git clone https://github.com/manrongm/Interactive-Lab-Hub.git
cd Interactive-Lab-Hub
git checkout Fall2026
cd final_project
```


**Step 2 — Create a Python Virtual Environment**


```bash
python3 -m venv .venv
source .venv/bin/activate
```


**Step 3 — Install Python Dependencies**


```bash
python -m pip install openai python-dotenv vosk opencv-python mediapipe
```


Install the compatible SparkFun Pi Servo pHAT Python driver separately.


The Raspberry Pi also needs the audio utilities used by the project, including `arecord`, `pw-play`, and fallback speech synthesis.


**Step 4 — Prepare the AI Models**


Download the Vosk small English model and extract it into the project directory:


```text
final_project/
   vosk-model-small-en-us-0.15/
```


Download the MediaPipe gesture recognizer model and save it as:


```text
final_project/
   gesture_recognizer.task
```


These large model files are not required to be committed to GitHub. They can be downloaded separately.


**Step 5 — Configure the OpenAI API Key**


Create a `.env` file in the project directory:


```dotenv
OPENAI_API_KEY=your_api_key_here
```


Do not upload the actual `.env` file or API key to GitHub.


**Step 6 — Confirm Audio Devices**


Check available recording and playback devices:


```bash
arecord -l
aplay -l
```


Update the microphone device configuration in the appropriate Python module if the device number differs.


**Step 7 — Run the Logic Tests**


```bash
python sunny_final.py --selftest
```


**Step 8 — Run Sunny**


```bash
SUNNY_SILENCE_SECONDS=5 SUNNY_VOICE_THRESHOLD=300 python -u sunny_final.py --demo
```


This starts the integrated demo version of Sunny.


### 9.5 Important Configuration Notes


- The microphone card number may change depending on connected USB devices.
- Face detection depends on camera positioning and lighting conditions.
- Servo angles and movement limits depend on the physical structure.
- OpenAI-powered features require an internet connection and a valid API key.
- The Vosk and MediaPipe model files must be available in the expected locations.
- The servo controller should use an appropriate power arrangement for the connected motors.

-------

## 10. Final Product Demonstration

The final version of Sunny integrates physical movement, face tracking, gesture recognition, AI-powered conversation, and expressive personality into an interactive sunflower companion.

The demonstration showcases Sunny's core interactions, including:

- Resting and waking behavior
- Real-time face tracking
- Wave recognition and greeting
- Natural conversation with contextual memory
- Proactive interaction and reactions to silence

### Final Demo Video

[Watch Sunny's Final Product Demonstration](https://drive.google.com/file/d/1uSN-nadb_1E_X4hMEHWbaO0G_Z36IzQR/view?usp=sharing)

For detailed system implementation, hardware assembly, and user testing, please refer to Sections 6–9.

---
## 11. Reflection & Future Work


### 11.1 What We Learned


**Hardware and Software Integration**


One of the biggest challenges was integrating multiple features into a single system.


Face tracking, gesture recognition, audio recording, AI responses, and servo movement all required different processing steps.


A feature could work correctly by itself but behave differently when other features were running.


We learned that building a complete interactive system requires careful coordination between hardware and software.


**The Importance of Interaction Timing**


We initially focused on making the different features work.


Later, we realized that timing was just as important as technical correctness.


If Sunny responded too slowly, repeated a greeting, or interrupted the user, the interaction could feel unnatural even when the code worked correctly.


This led us to improve conversation flow, gesture timing, and response behavior.


**Personality and User Experience**


We also learned that an interactive device needs more than technical functions.


Sunny's sunflower appearance, movements, speaking style, and spontaneous comments all contribute to its personality.


We tried to make these elements work together so that Sunny felt like one consistent character.


**The Value of Iteration**


Our final system was different from our original concept.


We removed some planned features and introduced new ones based on technical exploration and interaction goals.


For example, we prioritized gesture recognition, conversation memory, and proactive behavior instead of adding LED indicators and weather information.


This process taught us that improving the quality of existing interactions can be more valuable than adding more features.


### 11.2 Current Limitations


Although Sunny supports multiple forms of interaction, the final system still has some limitations.


**1. Response Latency**


AI speech transcription, response generation, and voice synthesis depend on network requests. This can create delays.


**2. Microphone Sensitivity**


Voice recognition can be affected by speaking distance, microphone volume, and background noise.


**3. Gesture Recognition**


Hand gestures may not always be recognized consistently, especially when the user's hand moves quickly or blocks the camera.


**4. Camera and Lighting Conditions**


Face tracking depends on camera visibility and lighting conditions.


**5. Mechanical Movement**


Servo motors have physical limitations. Their motion can sometimes appear less smooth than the movement of a real sunflower.


**6. Conversation Memory**


Sunny currently uses short-term conversation history rather than persistent long-term memory.


### 11.3 Future Improvements


If we had more time, we would focus on the following improvements:


- **Faster Responses:** Reduce audio processing and AI response latency.
- **Better Microphone Input:** Improve voice detection and reduce background noise.
- **More Reliable Gesture Recognition:** Support different lighting conditions and a wider variety of gestures.
- **Smoother Movement:** Improve servo transitions and physical stability.
- **Visual Feedback:** Add LED indicators for listening, thinking, and sleeping states.
- **Long-Term Memory:** Allow Sunny to remember previous interactions across sessions.
- **More User Testing:** Evaluate how different people interact with Sunny and refine the experience based on their feedback.


### 11.4 Final Reflection


Sunny began as an idea for a sunflower that could detect and follow people.


As we developed the project, it became a more interactive AI companion with movement, voice, gestures, and personality.


The most important lesson was that technical functionality and interaction design need to develop together.


We learned how to connect sensors, physical outputs, and AI services, but we also learned how small details such as timing, voice, and movement influence the user's experience.


Sunny demonstrates how a familiar physical object can become a more expressive and engaging interface for interacting with AI.


---
## 12. Team Contributions

Sunny was developed collaboratively, with each team member focusing on different aspects of the system.

| Team Member | Contributions |
|---|---|
| Wenqing Pan | Raspberry Pi hardware, webcam integration, face tracking, servo movement, 3D modeling, and physical assembly. |
| Mandy Mao | Speech recognition, AI conversation, text-to-speech, gesture recognition, and personality design. |
| Both Members | Project planning, interaction design, system integration, user testing, iterative improvements, final presentation, and documentation. |

---

## Description

Your project is to design and build an interactive device to suit a specific application of your choosing, and ***test the interaction with people*****.**

## Deliverables

1. **Concept** (due Nov 9): Big idea, timeline, parts needed, fall-back plan.  
     
2. **Functioning project**: The finished project should be a device, system, interface, etc. that people can interact with.  
     
3. **Documentation of design process**  
     
4. **Archive of all code, design patterns, etc.** used in the final design. (As with labs, the standard should be that the documentation would allow you to recreate your project if you woke up with amnesia.)  
     
5. **Video** demonstrating your testing your product with people.  
     
6. **Reflections on process** (What have you learned or wish you knew at the start?)  
     
7. **Group work distribution questionnaire**

## What We Mean by "Functional"

The functional check-off is not a final presentation. We want to see that the core technical problem is solved — the hard part that everything else depends on. Design can still be rough, content can be placeholder, and the enclosure can be tape and cardboard. What we need to see is that the main technical loop closes.

Ask yourself: *what is the one thing that has to work for this project to be possible at all?* That's what we're checking. For example:

- A device controlled by EEG signals → the headset reliably reads a signal and the arm moves in response  
- A device that plays content triggered by a physical action → the trigger is detected and the right content plays  
- A device that shows real-time data → the data is fetched, parsed, and displayed correctly  
- A device that responds to a sensor → the sensor reading drives the output in the intended way

If your core loop is working, we can help you sort out the rest. If it isn't working yet, we need to know that too — that's the whole point of doing this before the final week.

## Change of Design

It is fine to change your project goals, but please resubmit the concept plan for the new design when you do that.

**Final Project Rubric**

| Component | % | Rubric |
| :---- | :---- | :---- |
| Planning: Performed work in advance to ensure project success | 10% | 0: missing<br>
1: present |
| Project selection: topic, motivation, and user experience outlined | 10% | 0: missing<br>1: present<br>2: thorough |
| Exploration of ideas: Initial conceptual sketches/notes (No AI assistance) | 10% | 0: missing/lack of original work<br>1: present<br>2: copious, thorough |
| Documentation of idea development: sketches, photos, videos showing advancement of ideas, can be breadth or depth | 10% | 0: missing<br>1: present<br>2:  thorough |
| Functional Interaction: Demonstrate or document that system capable of interaction with users either through autonomous or wizarded mechanisms (must include human participants) | 10% | 0: missing/lack of original work<br>1: present<br>2:  thorough |
| Evidence of technical development: Code, files, schematics needed for functional interaction linked on **your** GitHub | 10% | 0: missing<br>1: present<br>2:  thorough |
| Evidence of iteration: revision of code, update of design, reflection on direction following functional or interactive test  | 10% | 0: missing<br>1: present<br>2:  compelling |
| Test with Users: Plan, execution and documentation of iterative test of design and system with non-simulated human users | 20% | 0: missing<br>1: present<br>2:  thorough |
| Communication/Documentation of Final Design: Text, video, and photo of project illustrating system capability and documenting plans and process (such that another person can replicate) | 10% | 0: missing/lack of original work<br>1: present<br>2:  thorough |

 

## Teams

You can and are not required to work in teams. Be clear in documentation who contributed what. The total project contributions should reflect the number of people on the project.

## Examples of Strong Projects from Fall 2025

[**Digital Fortune Cookie**](https://github.com/siruiii/Interactive-Lab-Hub/tree/Fall2025/Final%20Project) (Sirui Wang) — Interactive fortune cookie that generates context-aware fortunes through physical interaction. ([video 1](https://www.youtube.com/shorts/n1d6INIUhoI), [video 2](https://youtube.com/shorts/EoMCtYKqthA))

[**FridgeMind**](https://github.com/D-Tony2020/Interactive-Lab-Hub/blob/Fall2025/Final/) (Haotian Xu) — Smart fridge assistant that tracks contents and reduces food waste through an interactive display and reminders. ([video](https://youtube.com/shorts/d3GhI3BP0K0))

[**NYC Skyline Jukebox**](https://github.com/nopharshalom/Interactive-Lab-Hub/blob/Fall2025/FinalProject/README.md) (Nophar Shalom, Kyle Li, Angela Bi) — Scan a QR code to play a song while its album cover is projected onto a NYC skyline silhouette backdrop. ([video 1](https://drive.google.com/file/d/1paV4NpYWIWsTyBRG5n4qti43AxIXps6V/view), [video 2](https://drive.google.com/file/d/1jKgiAGw1eiiBCnUjCLtnjzUOQv13hL-a/view?usp=drive_link))

[**Brain-Controlled Robot Arm**](https://github.com/Bxvu/CS-5424---Final-Project) (Benthan Vu) — EEG/BCI headset controls a physical robot arm via interpreted brainwave signals. ([video 1](https://youtu.be/bEdHWzW3KOQ), [video 2](https://youtu.be/nCsQuOMSU3k), [video 3](https://www.youtube.com/watch?v=iJYPonsWY54))

[**RailReady**](https://github.com/KarlVM12/Interactive-Lab-Hub/tree/Fall2025/FinalProject) (Karl Muller) — Helps commuters prepare for their transit journey with real-time status, reminders, and departure alerts. ([video](https://drive.google.com/file/d/1BOdsJX5ugSePaEptHgJ0PKAaXFxyf3lU/view?usp=sharing))

[Here is a list of good final projects from previous classes.](https://github.com/FAR-Lab/Developing-and-Designing-Interactive-Devices/wiki/Previous-Final-Projects)