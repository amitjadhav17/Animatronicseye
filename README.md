# Animatronics Eye with AI Assistance 
Built animatronic eyes that mimic natural human eye movement using servos, sensors, and Arduino for real-time control. Integrated an AI assistant to understand speech and trigger emotion-based eye responses, making the system interactive, expressive, and lifelike rather than mechanical.


🧠 AI-Driven Animatronic Eye System

This project brings robotics and AI together to animate lifelike eyes that mimic human behavior. The system blinks, tracks, and shifts gaze naturally using servos, while an Arduino handles real-time actuation. The magic comes from the Groq API, which processes speech input and drives emotion-based eye expressions. Instead of random motion, the eyes react to voice tone, context, and intent, making the system feel aware and expressive.


🚀 Key Features

Smooth blinking, gaze tracking, and emotion-based eye motion

Arduino-controlled servos for real-time precision

Groq-powered speech understanding and response logic

Dynamic expression mapping (excited, neutral, surprised, listening, etc.)

Natural movement instead of robotic twitching


🛠️ Tech Stack

Component	Details

Microcontroller	Arduino Uno

AI	Groq API

Actuators	SG90 / MG90S micro-servos

Language	Embedded C (Arduino) + Python (AI interface)

Software	Arduino IDE, Python, Groq SDK


⚙️ How It Works

Arduino generates servo angles and motion profiles

Microphone input → Groq API → sentiment + intent processing

Expression table maps text/emotion → servo behavior

Output triggers smooth life-like eye animation


📈 Future Upgrades

Face tracking + camera input

OLED / LCD pupils for deeper emotion expression

Head tilt + facial muscle animatronics

Fully wireless version

🎥 Demo

https://youtube.com/shorts/jI5ThBmOwF8?feature=shared
