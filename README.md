# Naruto YOLOv8 Jutsu App

A real-time computer vision project that detects Naruto hand signs and triggers visual effects such as **Rasengan**, **Fireball Jutsu**, **Shadow Clone Jutsu**, and **Summoning Jutsu**.

## Overview

This project was developed during a workshop using a provided base code and dataset. My main focus was on:

- setting up the environment
- debugging installation and path issues
- understanding how the detection system works
- integrating and running the application successfully

## Features

- Real-time hand sign detection
- Hand landmark tracking with MediaPipe
- Visual effects triggered after successful jutsu detection
- Interactive desktop UI with Tkinter
- Multiple jutsu effects including:
  - Rasengan
  - Fireball Jutsu
  - Shadow Clone Jutsu
  - Summoning Jutsu
  - Chidori

## Tech Stack

- Python
- YOLOv8
- OpenCV
- MediaPipe
- NumPy
- Tkinter
- Roboflow

## How It Works

1. The webcam captures the user's hand.
2. YOLOv8 detects Naruto hand signs.
3. MediaPipe tracks hand landmarks.
4. The system checks the required hand sign sequence.
5. Once the correct sequence is completed, the app triggers a matching visual effect.

## Model File (Important)

The model file (`best.pt`) is not included in this repository.

To run this project:
1. Create a folder named `model`
2. Place your model file inside:
   model/best.pt

## Project Structure

```text
gdgoc-yolo-jutsu-kickstart/
├── main.py
├── detector.py
├── game_state.py
├── vfx_processor.py
├── assets/
├── model/
├── requirements.txt
└── README.md
