# SafeShieldCV (SSCV) 🛡️👷‍♂️
Real-time AI-Powered PPE Detection & Reporting System

## 🏢 Developed by Team-TASK (Tchana, Aloknath, Subhadra, Krishna)
Providing AI-automated digital solutions. We offer a full pipeline: Consultation, Implementation, Deployment, and Services.

## 📝 Project Overview
SafeShieldCV is a proactive industrial safety solution designed to automate PPE (Personal Protective Equipment) monitoring. Utilizing Computer Vision and Large Language Models (LLMs), the system identifies safety violations in real-time, documents evidence, and automates the reporting workflow for supervisors.

In high-risk environments, human oversight is often inconsistent. SafeShieldCV provides 24/7 vigilance, ensuring that helmet, vest, and glove violations are caught and reported instantly to maintain a zero-incident culture.

## Showcase

[![Watch the PPE Detection Demo](https://github.com/Rackkoun/safeshieldcv/raw/develop/notebooks/exports/ppe_detection_output_01.png)](https://github.com/Rackkoun/safeshieldcv/raw/develop/notebooks/exports/ppe_detection_output_01.mp4)

## Problem Statement & Motivation
Construction sites are among the most hazardous work environments. A significant number of workplace accidents occur due to the absence or misuse of PPE such as helmets and safety vests. Manual monitoring is inefficient, subjective, and not scalable. SafeShieldCV addresses this problem using AI-driven automation.

## Project Objectives
- Detect PPE usage (helmet, safety vest) in construction environments
- Monitor safety compliance in real time
- Identify PPE violations automatically
- Generate understandable safety reports for stakeholders

## System Architecture
The system follows an end-to-end pipeline:

Video Input → YOLOv26n (PPE Detection) → Violation Logic → Violation Logs → Ollama LLM → Safety Report

Each component is modular, enabling scalability and future enhancements.

## Dataset Description
The dataset consists of annotated construction site images containing workers with and without PPE. Bounding box annotations are provided for helmets and safety vests. The dataset reflects real-world challenges such as occlusion, crowding, and varying lighting.

## Model Selection – YOLOv26n
YOLOv26n was selected due to its balance between speed and accuracy. As a lightweight, single-stage object detector, it is well-suited for real-time construction site monitoring where low latency is critical.

## Training & Evaluation
The model was fine-tuned using transfer learning from pretrained weights. Evaluation metrics include precision, recall, and mean Average Precision (mAP). Baseline results demonstrate effective PPE detection under standard conditions.

## PPE Violation Detection Logic
Violation detection is implemented using rule-based logic. If a worker is consistently detected without required PPE across multiple frames, the system flags it as a violation and logs the event with timestamps.

## NLP & LLM Integration (Ollama)
Raw violation logs are not easily interpretable by safety managers. Ollama is used as a locally deployed LLM to convert these logs into concise, human-readable safety reports, ensuring data privacy and low latency.

## Project Timeline & Milestones
Week 1: Problem definition, dataset analysis, baseline model
Week 2: Model optimization, video inference, violation detection
Week 3: NLP integration, end-to-end system completion
Week 4: Documentation, presentation, and final demo

## Limitations & Future Work
Current limitations include reduced accuracy in extreme occlusion scenarios. Future work includes detecting additional PPE types, deploying on edge devices, and integrating alert dashboards for site supervisors.

## Conclusion
SafeShieldCV demonstrates how computer vision and language models can be combined to create an intelligent, practical safety monitoring system for construction sites. The project highlights the real-world applicability of AI for improving workplace safety.

