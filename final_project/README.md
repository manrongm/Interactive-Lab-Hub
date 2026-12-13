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
6. Sunny answers using its humanized warm voice.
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
  <img src="./initial.jpg" width="600">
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
| USB Webcam embedded Microphone | Records wake words and user questions. |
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
  <img src="./initial.jpg" width="600">
  <br>
  <em>Figure 1. Concept sketch of Sunny.</em>
</p>


**Hardware and Component Layout**

<p align="center">
  <img src="./Hardware%20sketch.jpg" width="600">
  <br>
  <em>Figure 2. Hardware and component layout of Sunny.</em>
</p>


**Mechanical Movement Design**


<p align="center">
  <img src="./servo%20movement%20sketch.jpg" width="600">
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


![Sunny First version](first1.JPG)
![Sunny First version](first2.JPG)


early face-tracking demonstration video: https://drive.google.com/file/d/1bL7aRKX7XwEF9L9P6i2K4AtPQKSAtLiV/view?usp=sharing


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


[Watch Sunny's Functional Check-off Video](https://drive.google.com/file/d/1uSN-nadb_1E_X4hMEHWbaO0G_Z36IzQR/view?usp=sharing)

---


## 5. Design Iterations

During development, we revised Sunny's recognition, voice, interaction flow, personality, and physical design.


Our goal was not only to add more features, but also to improve the overall interaction experience.

<a id="iteration-1-speech"></a>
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

<a id="iteration-5-personality"></a>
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

### Iteration 7 — Refining the Physical Design

**Initial Design**

The initial prototype used a simple paper sunflower and a 3D-printed flowerpot base to test the basic movement and interaction.

**Problem**

The original paper sunflower was too small and looked disproportionate to the flowerpot base. Additionally, the opening in the base was too small, and there was no dedicated opening for the power cables to pass through.

**Improvement**

We replaced the paper sunflower with a larger fabric sunflower and redesigned the custom physical enclosure using Fusion 360 and 3D printing.

The flowerpot base, top cover, and internal servo support were redesigned to better accommodate the electronic components and mechanical movement. We also enlarged the opening and added a dedicated opening for the power cables.

**Reasoning**

We wanted Sunny to feel like a friendly desk companion rather than an exposed electronic prototype. The physical design needed to balance visual appearance, hardware accessibility, and mechanical functionality.

**Result**

The final physical design created a more visually balanced sunflower-shaped companion, with improved hardware integration, better cable management, and a more cohesive appearance.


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
| Physical Appearance | Small paper sunflower disproportionate to the base | Larger fabric sunflower with more balanced proportions |
| Structural Design | Initial 3D-printed flowerpot with limited internal space and a small opening | Redesigned flowerpot base, top cover, and internal servo support |
| Cable Management | No dedicated opening for power cables | Dedicated cable opening for easier power connection |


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
  <img src="./final%20hardware%20wiring%20diagram.png" width="600">
  <br>
  <em>Final hardware wiring diagram of Sunny, illustrating the connections between the Raspberry Pi, servo controller, webcam, speaker, and two servo motors.</em>
</p>

<p align="center">
  <img src="./internal%20components.jpg" width="600">
  <br>
  <em>Internal hardware assembly of Sunny, showing the electronic components and custom 3D-printed servo mounting structure.</em>
</p>


<p align="center">
  <img src="./final%20device.jpg" width="600">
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

The goal of our user testing was to evaluate how real people interact with Sunny and whether its behaviors feel natural, intuitive, and engaging.

Although we had already tested Sunny's individual technical functions, we wanted to understand how people would respond to the complete interactive system.

We focused on five main questions:

1. Can users understand Sunny's face-tracking and waking behaviors?
2. Can users naturally interact with Sunny through hand gestures?
3. Can users start and maintain a voice conversation?
4. Do Sunny's spontaneous comments and silence reactions make the interaction more engaging?
5. What technical problems or usability issues do users experience?

We invited participants to interact with Sunny without explaining all its functions in advance. We observed their interactions and collected feedback afterward.

**Testing Procedure**

| Task | User Action | What We Evaluated |
|---|---|---|
| 1. Face Tracking | Approach Sunny and move left and right. | Whether Sunny detects and follows the user. |
| 2. Gesture Interaction | Wave at Sunny. | Whether the gesture is recognized and the greeting feels intuitive. |
| 3. Voice Interaction | Say "Hey" and ask Sunny a question. | Whether Sunny can recognize speech and respond appropriately. |
| 4. Continuous Conversation | Ask follow-up questions. | Whether the conversation feels natural without repeating the wake word. |
| 5. Proactive Interaction | Pause during the conversation. | How users react to Sunny's spontaneous comments and silence reminders. |
| 6. Overall Experience | Interact freely with Sunny. | Whether Sunny feels friendly, engaging, and easy to use. |

### 8.2 Testing Participants and Documentation

We conducted user testing with three real participants in different environments.

- **Testing Date:** December 1–6, 2026
- **Testing Locations:** Tata Innovation Center and a residential setting
- **Number of Participants:** 3
- **Testing Method:** In-person interaction, observation, and participant feedback

These sessions allowed us to evaluate Sunny beyond our own development environment.

**User Testing Photos**

<p align="center">
  <img src="./p1.jpg" width="30%">
  <img src="./p2.jpg" width="30%">
  <img src="./p3.jpg" width="30%">
</p>

<p align="center">
  <em>Figure: Three participants interacting with Sunny during user testing.</em>
</p>

[Watch user testing video](https://drive.google.com/file/d/1YL1IRGv6uI9OvboEHbTEQYrSZczPUiFG/view?usp=sharing)

### 8.3 Observations and User Feedback

During testing, participants provided feedback on Sunny's physical movements, voice interaction, and personality. Their comments helped us identify which interactions were engaging and which areas needed improvement.

| Participant | Feedback | Design Response |
|---|---|---|
| **Participant 1** | The participant enjoyed how Sunny followed their movements and felt that the physical interaction made the sunflower more lifelike. | This positive feedback supported our decision to keep face tracking as a core interaction feature. |
| **Participant 2** | The participant liked the waving interaction but noticed that Sunny sometimes had difficulty understanding speech in noisy environments. | We identified microphone sensitivity and background noise as areas for future improvement. |
| **Participant 3** | During an earlier prototype test, the participant suggested that Sunny should have more personality and occasionally talk on its own instead of only responding to questions. | We developed spontaneous comments, playful silence reactions, and a more expressive personality. See [Iteration 5 — Developing Sunny's Personality](#iteration-5-personality). |

**Participant Feedback and Design Insights**

**Participant 1 — Physical Movement**

The participant enjoyed how Sunny turned toward them when they moved. They felt that the movement made Sunny seem more alive rather than just being a decoration.

This feedback showed us that physical movement was an important part of Sunny's personality and overall interaction experience.

**Participant 2 — Gesture and Voice Interaction**

The participant found the waving feature cute and intuitive. However, they also noticed that Sunny sometimes struggled to recognize speech when background noise was present.

This feedback highlighted the importance of reliable voice input. Our earlier speech-recognition development is documented in [Iteration 1 — Improving Speech Recognition](#iteration-1-speech), while noise sensitivity remains an area for future improvement.

**Participant 3 — Personality and Proactive Interaction**

The participant suggested that Sunny should feel less like a traditional assistant and more like a companion with its own personality. They wanted Sunny to occasionally initiate conversations, make playful comments, and react naturally even when the user was not asking a question.

This feedback motivated us to further develop Sunny's personality and introduce proactive interactions.

As described in [Iteration 5 — Developing Sunny's Personality](#iteration-5-personality), we implemented spontaneous talking, playful reactions to silence, and context-aware conversational responses.

*The feedback above is paraphrased from participant comments rather than presented as verbatim quotations.*

---

### 8.4 Evaluation and Design Implications

The user testing helped us identify both strengths and limitations of Sunny's interaction design.

**What Worked Well**

**1. Physical Movement Made the Interaction More Engaging**

Face tracking provided visible feedback when a person moved around Sunny. Participant feedback suggested that this movement helped communicate attention and made the device feel more lifelike.

**2. Gestures Provided an Intuitive Interaction Method**

The waving feature allowed users to communicate with Sunny without relying only on voice commands. Positive feedback suggested that this interaction was easy to understand and matched Sunny's friendly character.

**3. Personality Made Sunny Feel More Like a Companion**

Sunny's spontaneous comments and silence reactions added personality beyond traditional question-and-answer interactions. One participant particularly enjoyed these proactive behaviors.

**What Needs Improvement**

**1. Voice Recognition in Noisy Environments**

Background noise sometimes made it difficult for Sunny to recognize speech. This showed that audio input reliability is important for creating a smooth user experience.

**2. Consistency of Interaction**

Although individual features worked during development, the complete experience depended on recognition accuracy, response timing, and the coordination of different components.

These factors remain important areas for further improvement.

---

### 8.5 Iterative Design and Response to Feedback

User feedback and prototype testing played an important role in shaping Sunny's interaction design.

Rather than focusing only on whether individual features worked, we considered how the complete interaction felt from a user's perspective.

**Feedback-Driven Design Decisions**

| Feedback or Observation | Design Decision | Related Iteration |
|---|---|---|
| A participant wanted Sunny to initiate conversations and show more personality. | We added spontaneous comments, playful silence reactions, and a more expressive conversational personality. | [Iteration 5 — Personality](#iteration-5-personality) |
| A participant found face tracking engaging and lifelike. | We retained face tracking as a central part of Sunny's interactive behavior. | Section 4.1 — First Hardware Prototype |
| A participant experienced difficulty with speech recognition in noisy environments. | We identified microphone sensitivity and noise handling as priorities for future development. | [Iteration 1 — Speech Recognition](#iteration-1-speech) and Section 11.3 — Future Improvements |

**Additional Improvements During Development**

We also made several improvements through our own prototype testing, including continuous conversation, gesture recognition, and better system coordination. These changes are described in detail in Section 5 — Design Iterations.

The user testing helped us evaluate these design decisions and understand which improvements had the greatest impact on the interaction experience.

**Further Improvements**

Based on the remaining issues identified during testing, we would prioritize improving microphone input, reducing response delays, and making interactions more consistent across different environments.

---

### 8.6 User Testing Reflection

User testing helped us understand that a technically functional device does not always provide a smooth user experience.

For example, Sunny could recognize speech and generate AI responses, but background noise could still interrupt the conversation. This showed us that reliability in real environments matters as much as implementing the feature itself.

We also learned that small behaviors can have a strong effect on how users perceive an interactive device. Face tracking helped Sunny appear more attentive, while waving and spontaneous comments made the interaction feel more personal.

The participants' feedback supported our decision to focus on natural interaction and personality instead of adding more unrelated features.

Overall, testing with real users helped us evaluate Sunny from the user's perspective rather than only from a technical perspective. In future development, we would prioritize more reliable speech recognition, smoother interaction timing, and additional rounds of user testing.

---

## 9. Code Archive & Reproduction Guide

[Sunny Source Code](https://github.com/manrongm/Interactive-Lab-Hub/tree/finalproject/final_project)

### 9.1 Source Code Archive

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

### 9.2 3D Models and Fabrication

Sunny's physical structure was designed using Fusion 360, and the models were prepared for 3D printing using Bambu Studio.

The physical structure consists of three main 3D-printed components: the flowerpot base, the flowerpot top, and the internal servo support.

<p align="center">
  <img src="./3D.png" width="600">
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


### 9.3 Software Setup and Reproduction Guide

This section explains how to set up the Raspberry Pi environment, install the required software, configure the hardware, and run Sunny.

The instructions are based on the final Sunny implementation.

#### Tested Development Environment

| Component | Configuration |
|---|---|
| Main Computer | Raspberry Pi 5 |
| Operating System | Raspberry Pi OS, based on Debian 12 (Bookworm) |
| Python Version | Python 3.11 |
| Servo Controller | SparkFun Pi Servo pHAT v2 |
| Servo Communication | I²C |
| Camera | USB 1080p Webcam |
| Microphone | USB Webcam Microphone |
| Speaker | USB Audio Speaker |
| Speech Recognition | Vosk and OpenAI Speech-to-Text |
| Gesture Recognition | MediaPipe |
| Voice Output | OpenAI Text-to-Speech, with eSpeak fallback |

**Step 1 — Clone the GitHub Repository**

Clone the project and switch to the branch containing Sunny's final implementation.

```bash
git clone https://github.com/manrongm/Interactive-Lab-Hub.git
cd Interactive-Lab-Hub
git checkout finalproject
cd final_project
```

**Step 2 — Install System Dependencies**

Update the Raspberry Pi and install the system packages required for camera detection, audio processing, and I²C communication.

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip i2c-tools alsa-utils pipewire-bin espeak-ng opencv-data curl unzip
```

These packages provide:

- `python3-venv`: Python virtual environments.
- `i2c-tools`: Communication diagnostics for the servo controller.
- `alsa-utils`: Microphone recording through `arecord`.
- `pipewire-bin`: Audio playback through `pw-play`.
- `espeak-ng`: Backup text-to-speech.
- `opencv-data`: Haar Cascade files used for face detection.
- `curl` and `unzip`: Model downloading and extraction.

The face detector requires the following file:

```text
/usr/share/opencv4/haarcascades/haarcascade_frontalface_default.xml
```

Confirm that it exists:

```bash
ls /usr/share/opencv4/haarcascades/haarcascade_frontalface_default.xml
```

**Step 3 — Enable I²C and Verify the Servo Controller**

Sunny communicates with the SparkFun Pi Servo pHAT through I²C.

Enable I²C through the Raspberry Pi configuration tool:

```bash
sudo raspi-config
```

Navigate to:

```text
Interface Options → I2C → Enable
```

If prompted, reboot the Raspberry Pi.

After connecting the servo controller, verify that the Raspberry Pi can detect it:

```bash
sudo i2cdetect -y 1
```

The SparkFun Servo pHAT should appear at I²C address `0x40`.

Sunny uses two servo channels:

| Channel | Function |
|---|---|
| 0 | Horizontal pan — follows the user's face |
| 1 | Vertical tilt — waking and resting movement |

The current implementation uses these configured angles:

| Parameter | Value |
|---|---|
| Pan Center | 90° |
| Pan Minimum | 40° |
| Pan Maximum | 180° |
| Active Tilt | 90° |
| Resting Tilt | 150° |

These angles are defined in `sunny_wave.py`. Adjust them if the mechanical construction differs.

**Important:** Verify servo power connections and movement limits before running the system. Do not force the servos beyond the physical limits of the sunflower structure.

For board assembly and wiring instructions, see the [SparkFun Pi Servo pHAT v2 Hookup Guide](https://learn.sparkfun.com/tutorials/pi-servo-phat-v2-hookup-guide/).

**Step 4 — Create a Python Virtual Environment**

Create and activate a virtual environment inside the project folder.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

**Step 5 — Install Python Dependencies**

Install the main Python packages:

```bash
python -m pip install openai python-dotenv vosk opencv-python mediapipe sparkfun-pi-servo-hat
```

These packages provide:

| Package | Purpose |
|---|---|
| `openai` | Speech transcription, AI conversation, and voice synthesis |
| `python-dotenv` | Loading the OpenAI API key from `.env` |
| `vosk` | Local wake-word recognition |
| `opencv-python` | Camera input and face detection |
| `mediapipe` | Hand gesture recognition |
| `sparkfun-pi-servo-hat` | Servo control using the SparkFun Pi Servo pHAT |

The SparkFun library provides the `pi_servo_hat` Python module used in Sunny's source code.

To verify the imports, run:

```bash
python -c "import cv2, mediapipe, vosk, openai, dotenv, pi_servo_hat; print('Python dependencies imported successfully')"
```

For reproducibility, the tested Python environment can also be exported to a `requirements.txt` file:

```bash
python -m pip freeze > requirements.txt
```

After reviewing and committing the verified requirements file, future installations can use:

```bash
python -m pip install -r requirements.txt
```

**Step 6 — Download the Vosk Speech Recognition Model**

Sunny uses the lightweight Vosk English model for wake-word recognition.

Download the official model:

```bash
curl -fL -o vosk-model-small-en-us-0.15.zip https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
```

Extract the model:

```bash
unzip vosk-model-small-en-us-0.15.zip
```

The folder should be located at:

```text
final_project/
    vosk-model-small-en-us-0.15/
```

The model must remain in this location because `sunny_wave.py` loads it using the project directory.

Official Vosk models: https://alphacephei.com/vosk/models

**Step 7 — Download the MediaPipe Gesture Recognition Model**

Sunny uses MediaPipe to detect open-palm and waving gestures.

Download the model:

```bash
curl -fL -o gesture_recognizer.task https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task
```

Save it directly inside `final_project/`.

The expected file structure is:

```text
final_project/
    sunny_final.py
    sunny_wave.py
    sunny_stt.py
    sunny_tts.py
    sunny_social_fixed.py
    sunny_social_wavefix.py
    gesturetest.py
    ai_service.py
    gesture_recognizer.task
    vosk-model-small-en-us-0.15/
```

The MediaPipe model is used for recognizing hand gestures through the same webcam used for face tracking.

Official MediaPipe documentation: https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer

**Step 8 — Configure the OpenAI API Key**

Sunny uses the OpenAI API for speech transcription, conversational responses, and voice synthesis.

Create a `.env` file inside `final_project/`:

```bash
nano .env
```

Add:

```dotenv
OPENAI_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with a valid OpenAI API key.

Save and close the file.

The project loads this key using `python-dotenv`.

**Security Note:** Never commit `.env` or your actual API key to a public GitHub repository. Add `.env` to `.gitignore`.

**Step 9 — Configure the Microphone and Speaker**

Connect the webcam and USB speaker to the Raspberry Pi.

Check the available recording devices:

```bash
arecord -l
```

Check the playback devices:

```bash
aplay -l
```

Sunny currently defines the microphone device in `sunny_wave.py`:

```python
micdevice = "plughw:2,0"
```

This is the microphone configuration used during development.

If your webcam microphone has a different card number, update this value accordingly.

For example, if the microphone appears as Card 1:

```python
micdevice = "plughw:1,0"
```

Test the microphone before launching Sunny. The following example assumes the microphone is Card 2:

```bash
arecord -D plughw:2,0 -f S16_LE -r 16000 -c 1 -d 5 /tmp/sunny_mic_test.wav
```

Play back the recording:

```bash
pw-play /tmp/sunny_mic_test.wav
```

Sunny uses 16 kHz mono audio for its speech recognition pipeline.

The speaker should also be configured as the appropriate audio output device in Raspberry Pi OS.

**Step 10 — Verify the Components**

Before running the complete system, verify that the required hardware and software are available.

Check the webcam:

```bash
ls /dev/video*
```

Check the servo controller:

```bash
sudo i2cdetect -y 1
```

Check the downloaded AI model files:

```bash
ls gesture_recognizer.task
ls vosk-model-small-en-us-0.15
```

To test hand gesture recognition separately, stop the main Sunny program and run:

```bash
python gesturetest.py
```

The camera should not be used by multiple Sunny processes at the same time.

**Step 11 — Run the Software Self-Test**

Sunny includes logic-only tests for conversation control and goodbye detection.

Run:

```bash
python sunny_final.py --selftest
```

These tests verify software behavior without requiring a live hardware demonstration.

**Step 12 — Run the Final Sunny System**

Start Sunny with the final demonstration configuration:

```bash
SUNNY_SILENCE_SECONDS=5 SUNNY_VOICE_THRESHOLD=300 python -u sunny_final.py --demo
```

The configuration sets:

- `SUNNY_SILENCE_SECONDS=5`: Sunny may react after approximately five seconds of conversational silence.
- `SUNNY_VOICE_THRESHOLD=300`: Voice detection sensitivity for continuous conversation.
- `--demo`: Enables the integrated demonstration mode with proactive interaction.

During the demonstration, Sunny can:

1. Detect a nearby user and raise its head.
2. Track the user's face.
3. Initiate spontaneous conversation.
4. Recognize an open-palm or waving gesture.
5. Respond to spoken questions using AI.
6. Maintain a continuous conversation with short-term memory.
7. React playfully when the user becomes quiet.
8. End the conversation when the user says "Goodbye, Sunny."

To stop the program, press `Ctrl+C`.

**Troubleshooting**

| Problem | Possible Solution |
|---|---|
| Camera cannot be opened | Check the USB connection and confirm that no other program is using the webcam. |
| Servo controller is not found | Verify I²C is enabled, check board power, and confirm address `0x40`. |
| Face detection fails to initialize | Verify that `opencv-data` is installed and the Haar Cascade file exists. |
| Vosk model not found | Confirm `vosk-model-small-en-us-0.15/` is in the project folder. |
| Gesture model missing | Confirm `gesture_recognizer.task` was downloaded to the correct directory. |
| Microphone does not record | Run `arecord -l` and update `micdevice` in `sunny_wave.py`. |
| Sunny cannot speak | Check the speaker output and verify that `pw-play` works. |
| AI response fails | Verify the API key, internet connection, and OpenAI API access. |
| Sunny responds to background noise | Adjust `SUNNY_VOICE_THRESHOLD` according to the recording environment. |

### 9.4 Important Configuration Notes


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
| **Mandy Mao** | Developed and debugged all Python code. Configured the Raspberry Pi and integrated the webcam, microphone, speaker, and servo motors. Implemented face detection and tracking, pan and tilt control, hand gesture recognition, speech recognition, AI conversation, text-to-speech, conversation memory, and proactive interactions. Integrated and tested the complete hardware-software system. |
| **Wenqing Pan** | Worked on the physical construction of Sunny, including preparing and 3D printing the flowerpot and structural components, creating the sunflower decoration, and assembling the physical appearance of the final device. |
| Both Members | Project planning, user testing, final presentation, and documentation. |

---
<details>
<summary><b>Appendix — Final Project Assignment Requirements</b></summary>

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

</details>