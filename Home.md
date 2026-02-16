# SafeShieldCV (SSCV) 🛡️👷‍♂️
Real-time AI-Powered PPE Detection & Reporting System

## 🏢 Developed by Team-TASK (Tchana, Aloknath, Subhadra, Krishna)
Providing AI-automated digital solutions. We offer a full pipeline: Consultation, Implementation, Deployment, and Services.

## 📝 Project Overview
SafeShieldCV is a proactive industrial safety solution designed to automate PPE (Personal Protective Equipment) monitoring. Utilizing Computer Vision and Large Language Models (LLMs), the system identifies safety violations in real-time, documents evidence, and automates the reporting workflow for supervisors.

In high-risk environments, human oversight is often inconsistent. SafeShieldCV provides 24/7 vigilance, ensuring that helmet, vest, and glove violations are caught and reported instantly to maintain a zero-incident culture.

## Showcase

[![Watch the PPE Detection Demo](https://github.com/Rackkoun/safeshieldcv/raw/develop/notebooks/exports/ppe_detection_output_01.png)](https://github.com/Rackkoun/safeshieldcv/raw/develop/notebooks/exports/ppe_detection_output_01.mp4)

## 🏗️ Problem Statement & Motivation
Construction sites remain high-risk environments where safety oversight is often the difference between a routine day and a workplace tragedy. Despite strict regulations, manual monitoring for Personal Protective Equipment (PPE) is inconsistent, prone to human error, and impossible to scale across large sites. SafeShieldCV bridges this gap by providing an automated, AI-driven "eye in the sky" to ensure every worker remains protected.

## 🎯 Project Objectives
* **Real-Time Detection:** Identify PPE usage (helmets, vests) in dynamic environments.
* **Automated Oversight:** Flag safety violations without the need for constant human supervision.
* **Actionable Intelligence:** Transform raw sensor data into structured safety reports.
* **Scalable Safety:** Design a modular system capable of handling multiple video streams simultaneously.

## 📐 System Architecture
The system utilizes a modern, modular pipeline to transition from raw pixels to structured insights:

Video Input → YOLOv26n (Detection) → Violation Logic → Structured Logs → Ollama LLM → Safety Report

This architecture ensures low-latency processing while maintaining data privacy by keeping LLM inference local.

## 📊 Dataset Description
The model is trained on a curated dataset of construction site imagery. Key features include:

* **Diverse Annotations:** Precise bounding boxes for "Helmet," "No-Helmet," "Vest," and "No-Vest."
* **Real-World Complexity:** Includes edge cases such as partial occlusions, high-density worker crowds, and challenging lighting conditions (glare/low light).

## 🚀 Model Selection – YOLOv26n
**YOLOv26n** was selected due to its balance between speed and accuracy. As a lightweight, single-stage object detector, it is well-suited for real-time construction site monitoring where low latency is critical.

## 📈 Training & Evaluation
Using Transfer Learning, the model was fine-tuned to recognize the specific textures and geometries of safety gear. Performance is measured using:

* **Precision & Recall:** To minimize "false alarms" that cause alert fatigue.
* **mAP (mean Average Precision):** To ensure consistent detection across all PPE categories.

## 🔍 PPE Violation Detection Logic
To prevent false positives caused by momentary occlusions, we implemented **Temporal Filtering**. A violation is only logged if the system detects a lack of PPE over a sustained sequence of frames ($X$ frames). This ensures the logs remain clean and credible for safety managers.

## 🤖 NLP & LLM Integration (Ollama)
Raw violation logs are not easily interpretable by safety managers. **Ollama** is used as a locally deployed LLM to convert these logs into concise, human-readable safety reports, ensuring data privacy and low latency.

## 🗓️ Project Timeline & Milestones
Week 1: Problem definition, dataset analysis, baseline model
Week 2: Model optimization, video inference, violation detection
Week 3: NLP integration, end-to-end system completion
Week 4: Documentation, presentation, and final demo

-------| ------| ----------------
Phase  | Focus | Key Deliverable
------ | ----- | ----------------
Week 1 | Foundation | Dataset cleaning & baseline model training
Week 2 | Core Logic | Video inference pipeline & violation triggers
Week 3 | Intelligence | Ollama integration & report generation
Week 4 | Finalization | System optimization & final demo


## ⚠️ Limitations & Future Work
* **Occlusion:** Heavy machinery or scaffolding can still obscure workers; future iterations will use multi-camera fusion.

* **Expanded Scope:** Plans to include footwear, harness detection, and restricted-zone entry alerts.

* **Edge Deployment:** Optimizing the pipeline for NVIDIA Jetson or similar edge devices for on-site processing.

## 🏁 Conclusion
**SafeShieldCV** demonstrates a powerful synergy between Computer Vision and Large Language Models. By automating the "watchdog" role, this system allows safety officers to focus on high-level risk mitigation rather than manual checking, ultimately fostering a culture of accountability and safety on the job site.

