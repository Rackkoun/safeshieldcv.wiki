# SafeShieldCV (SSCV) 🛡️👷‍♂️
Real-time AI-Powered PPE Detection & Reporting System

## Logo

![SSCV Logo](./sscv_docs_images/SafeShieldCV_Logo.png)

## 📝 Project Overview

**Real-Time AI-Powered PPE Detection & Reporting System**

SafeShieldCV (SSCV) is a proactive industrial safety solution designed to automate PPE (Personal Protective Equipment) compliance monitoring using Computer Vision and Large Language Models. The system detects PPE violations in real-time, logs incidents, and generates structured safety reports — all while integrating with standard video feeds.

## SSCV Architecture

```mermaid

flowchart TB



User((User))



%% =============

%% FRONTEND

%% =============



subgraph FRONTEND



UI[PyQt6 Dashboard]



Camera[Camera Stream]



Detection[Yolo26n + OpenCV<br/>PPE Detection]



end



%% =============

%% MIDDLEWARE

%% =============



subgraph MIDDLEWARE



API[FastAPI Server<br/>localhost:8000/sscv/api]



end



%% ===========

%% BACKEND

%% ===========



subgraph BACKEND



DB[(PostgreSQL<br/>localhost:5432)]



LLM[Ollama Server<br>Llama3:8b<br/>localhost:11434]



SMTP[Python SMTP Alert Service]



end



%% Connections



User --> UI



Camera ==> UI

Detection ==> UI



UI u1@==>|HTTP REST| API

API a1@==>|HTTP REST| UI



API a2@==>|SQL Query| DB

API a3@==>|LLM Requests| LLM

API a4@==>|Send Alert| SMTP



DB b1@==>|Query Results| API

LLM b2@==>|LLM Response| API



u1@{animate: true}

a1@{animate: true}

a2@{animate: true}

a3@{animate: true}

a4@{animate: true}

b1@{animate: true}

b2@{animate: true}

```

## Showcase 
<video 
    controls preload="metadata"
    width=600 height="460"
    type="video/mp4"
    src="./videos/ppe_detection_output_02_v2.mp4">
</video>