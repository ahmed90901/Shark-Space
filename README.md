<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071A36,45:075985,100:06B6D4&height=240&section=header&text=SHARK%20SPACE&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=Connecting%20Innovation%20with%20Intelligent%20Investment&descSize=15&descAlignY=60&animation=fadeIn" width="100%"/>

# Shark Space

### Where Bold Ideas Meet Smart Capital

**An AI-powered investment matchmaking platform connecting entrepreneurs with forward-thinking investors.**

<br/>

<img src="https://img.shields.io/badge/Flutter-Mobile%20Development-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
<img src="https://img.shields.io/badge/Dart-Programming%20Language-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-AI%20Development-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white"/>

<br/>

<img src="https://img.shields.io/badge/BERT-NLP-8A2BE2?style=flat-square"/>
<img src="https://img.shields.io/badge/BiLSTM-Deep%20Learning-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/Ensemble-Machine%20Learning-0891B2?style=flat-square"/>
<img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>

<br/><br/>

[Overview](#-project-overview) •
[Features](#-key-features) •
[AI Architecture](#-artificial-intelligence-architecture) •
[Performance](#-model-performance) •
[Tech Stack](#-technology-stack) •
[Installation](#-getting-started)

<br/>

<img src="https://img.shields.io/badge/Status-Academic%20Graduation%20Project-0EA5E9?style=flat-square"/>

</div>

---

# 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Key Features](#-key-features)
4. [Artificial Intelligence Architecture](#-artificial-intelligence-architecture)
5. [Model Performance](#-model-performance)
6. [Dataset Overview](#-dataset-overview)
7. [Technology Stack](#-technology-stack)
8. [Application Screenshots](#-application-screenshots)
9. [System Architecture](#-system-architecture)
10. [Project Structure](#-project-structure)
11. [Getting Started](#-getting-started)
12. [Database Configuration](#-database-configuration)
13. [Research Methodology](#-research-methodology)
14. [Future Development](#-future-development)
15. [Author](#-author)
16. [License](#-license)

---

<a id="project-overview"></a>

# 01. 🚀 Project Overview

**Shark Space** is an intelligent cross-platform investment matchmaking application designed to bridge the gap between entrepreneurs and potential investors.

Inspired by investment platforms such as Shark Tank, the application provides a digital ecosystem where entrepreneurs can present their startup ideas, showcase their business models, and connect with investors.

Investors can explore promising ventures, evaluate opportunities, and discover projects aligned with their interests.

The project combines modern mobile application development with Artificial Intelligence, Natural Language Processing (NLP), Deep Learning, and Ensemble Machine Learning.

### Our Vision

To make investment opportunities more accessible through intelligent technology, transparent communication, and data-driven recommendations.

### Main Objectives

- Connect entrepreneurs with potential investors.
- Improve investment opportunity discovery.
- Analyze project descriptions and investor preferences.
- Support intelligent investor-project recommendations.
- Facilitate communication between entrepreneurs and investors.
- Build a transparent and user-friendly investment ecosystem.

---

<a id="problem-statement"></a>

# 02. 🎯 Problem Statement

Traditional investment matchmaking often depends on manual searching, personal networks, and basic keyword-based filtering.

These approaches may fail to understand the semantic meaning of business descriptions and investor preferences.

Shark Space addresses this challenge by combining a modern investment platform with a hybrid AI architecture designed to analyze textual information and support intelligent investment recommendations.

---

<a id="key-features"></a>

# 03. ✨ Key Features

<table>
<tr>
<td width="50%">

### 👨‍💼 Dual Account System

Dedicated experiences for entrepreneurs and investors, with role-specific dashboards and functionalities.

### 🚀 Project Management

Create, publish, manage, and showcase investment projects.

### ❤️ Likes & Matching

Mutual-interest matching mechanisms that help connect users.

### 💬 Real-Time Messaging

Instant communication powered by Supabase Realtime.

</td>

<td width="50%">

### 🔍 Advanced Search

Explore projects and investor profiles using search and filtering tools.

### ⭐ Ratings & Reviews

Build credibility through user feedback and ratings.

### 👤 Profile Management

Manage personal information, avatars, and professional profiles.

### 🔐 Secure Authentication

Email authentication, persistent sessions, and database-level access policies.

</td>
</tr>
</table>

---

<a id="artificial-intelligence-architecture"></a>

# 04. 🧠 Artificial Intelligence Architecture

## Hybrid BERT-BiLSTM Model

One of the main research components of Shark Space is a hybrid deep learning architecture designed to analyze textual information and support investor-project matching.

The proposed architecture combines:

- BERT for contextual language representation.
- BiLSTM for bidirectional sequential learning.
- Adaptive Attention for identifying relevant contextual information.
- Multi-Source Feature Fusion for combining different feature representations.
- Weighted Ensemble Learning for final classification.

## AI Processing Pipeline

The following diagram illustrates the proposed hybrid AI model architecture used for investor-project matching.

```mermaid
flowchart TD
    A["Investor Profiles"] --> C["Text Preprocessing"]
    B["Project Descriptions"] --> C

    C --> D["BERT Contextual Encoding"]
    D --> E["Bidirectional LSTM"]
    E --> F["Adaptive Attention Pooling"]

    F --> G["Multi-Source Feature Fusion"]

    H["Investor Identity Embeddings"] --> G
    I["Auxiliary Features"] --> G

    G --> J["288-Dimensional Feature Vector"]
    J --> K["Ensemble Classification"]

    K --> L["Random Forest"]
    K --> M["Extra Trees"]
    K --> N["Logistic Regression"]

    L --> O["Weighted Probability Fusion"]
    M --> O
    N --> O

    O --> P["Decision Threshold"]
    P --> Q["Investment Recommendation"]
```
## 4.1 BERT — Contextual Language Understanding

**Bidirectional Encoder Representations from Transformers**

BERT is responsible for extracting contextual and semantic representations from textual information.

Unlike traditional keyword-based approaches, BERT considers the surrounding context of words to understand their meaning.

In Shark Space, the model processes information such as:

- Startup project descriptions.
- Business models.
- Investor preferences.
- Investment criteria.

### Reported Architecture Specifications

| Parameter | Value |
|---|---:|
| Transformer Layers | 12 |
| Hidden Dimension | 768 |
| Maximum Sequence Length | 512 |
| Model Parameters | Approximately 110M |
| BERT Weights | Frozen during the described training procedure |

---

## 4.2 BiLSTM — Sequential Feature Learning

**Bidirectional Long Short-Term Memory**

BiLSTM is a recurrent neural network architecture that processes sequential information in two directions:

- Forward direction.
- Backward direction.

This allows the model to capture contextual relationships from both preceding and following elements in a sequence.

### Reported Architecture Specifications

| Parameter | Value |
|---|---:|
| Number of Layers | 2 |
| Units per Direction | 128 |
| Output Dimension | 256 |
| Dropout | 0.3 |

---

## 4.3 Adaptive Attention Pooling

The attention mechanism assigns different importance weights to contextual representations produced by the BiLSTM network.

Instead of treating all representations equally, the mechanism emphasizes information that contributes more significantly to the final representation.

**Output Dimension:** 256

---

## 4.4 Multi-Source Feature Fusion

The feature fusion component combines multiple information sources into a unified representation.

| Feature Component | Dimension |
|---|---:|
| BiLSTM Attention Representation | 256 |
| Investor Identity Embedding | 16 |
| Auxiliary Features | 16 |
| **Total Feature Vector** | **288** |

The resulting feature vector is passed to the ensemble classification stage.

---

## 4.5 Weighted Ensemble Classification

The final classification stage combines three machine learning classifiers.

| Classifier | Configuration | Weight |
|---|---|---:|
| Random Forest | 200 Trees | 40% |
| Extra Trees | 200 Trees | 40% |
| Logistic Regression | L2 Regularization, C=1.0 | 20% |

### Weighted Probability Formula

The final probability is calculated using a weighted combination of the three classifiers:

```text
P_final =
    0.40 × P_RandomForest
  + 0.40 × P_ExtraTrees
  + 0.20 × P_LogisticRegression
```

The reported optimized decision threshold is:

```text
Threshold = 0.47
```

### Decision Process

```text
IF P_final >= 0.47:

    Recommendation = INVEST

ELSE:

    Recommendation = SKIP
```

The threshold was optimized through grid search to maximize the F1-Score, according to the project report.

---

<a id="model-performance"></a>

# 05. 📊 Model Performance

The proposed hybrid architecture was evaluated using a dataset of 10,200 labeled investor-project interaction records.

The reported evaluation methodology used Stratified 5-Fold Cross-Validation.

## Evaluation Results

<div align="center">

<table>
<tr>
<td align="center" width="20%">
<h2>93.14%</h2>
<b>Accuracy</b>
</td>
<td align="center" width="20%">
<h2>92.38%</h2>
<b>Precision</b>
</td>
<td align="center" width="20%">
<h2>95.00%</h2>
<b>Recall</b>
</td>
<td align="center" width="20%">
<h2>92.84%</h2>
<b>F1-Score</b>
</td>
</tr>
</table>

<h2>0.9860</h2>

<b>ROC-AUC Score</b>

</div>

## Visual Performance Overview

| Evaluation Metric | Result | Performance |
|---|---:|---|
| Accuracy | 93.14% | ██████████████████░░ |
| Precision | 92.38% | ██████████████████░░ |
| Recall | 95.00% | ███████████████████░ |
| F1-Score | 92.84% | ██████████████████░░ |
| ROC-AUC | 98.60% | ████████████████████ |

## Architecture Ablation Study

The research evaluated the incremental contribution of different architectural components.

| Architecture Stage | F1-Score |
|---|---:|
| BERT Baseline | 0.610 |
| BERT + BiLSTM | 0.732 |
| + Attention Pooling | 0.874 |
| + Multi-Source Feature Fusion | 0.901 |
| Full Hybrid Ensemble | **0.928** |

The reported results indicate progressive improvements as additional architectural components were introduced.

> **Research Note:** These metrics represent the experimental results documented in the academic graduation project. They are not presented as independently reproduced benchmarks.

---

<a id="dataset-overview"></a>

# 06. 🗂️ Dataset Overview

The AI research component used a dataset of investor-project interaction records.

### Dataset Characteristics

| Characteristic | Description |
|---|---|
| Total Records | 10,200 |
| Data Sources | Shark Tank US and Crunchbase |
| Shark Tank Seasons | 1–14 |
| Investor Profiles | 28 |
| Industry Categories | 16 |
| Temporal Coverage | 2009–2024 |
| Positive Class | 40% |
| Negative Class | 60% |
| Validation Strategy | Stratified 5-Fold Cross-Validation |

---

<a id="technology-stack"></a>

# 07. 🛠️ Technology Stack

## Mobile Application Development

<div align="center">

<img src="https://skillicons.dev/icons?i=flutter,dart" />

</div>

- Flutter
- Dart
- Riverpod
- GoRouter

## Artificial Intelligence & Machine Learning

<div align="center">

<img src="https://skillicons.dev/icons?i=python,tensorflow" />

</div>

- Python
- BERT
- BiLSTM
- Natural Language Processing
- Deep Learning
- Ensemble Learning

## Backend & Database

<div align="center">

<img src="https://skillicons.dev/icons?i=supabase,postgres" />

</div>

- Supabase
- PostgreSQL
- Supabase Authentication
- Supabase Realtime
- Supabase Storage
- Row Level Security

## Development Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=git,github,vscode,visualstudio" />

</div>

- Git
- GitHub
- Visual Studio Code
- Visual Studio

---

<a id="application-screenshots"></a>

# 08. 📱 Application Screenshots

The following section is prepared for actual screenshots from the Shark Space application.

**Add your screenshots to a folder named `screenshots` in the repository root.**

Recommended file organization:

```text
screenshots/
├── login.png
├── register.png
├── entrepreneur_dashboard.png
├── investor_dashboard.png
├── project_details.png
├── investor_profile.png
└── chat.png
```

### Authentication

<!-- Add actual screenshot when available -->

### Entrepreneur Dashboard

<!-- Add actual screenshot when available -->

### Investor Dashboard

<!-- Add actual screenshot when available -->

### Project Details

<!-- Add actual screenshot when available -->

### Real-Time Messaging

<!-- Add actual screenshot when available -->

---

<a id="system-architecture"></a>

# 09. 🏗️ System Architecture

The mobile application follows a feature-based architecture with separation between presentation, state management, services, and backend communication.

```mermaid
flowchart TB

    A["Flutter Mobile Application"]

    A --> B["Presentation Layer"]

    B --> C["State Management"]
    C --> D["Business Logic & Services"]

    D --> E["Supabase Backend"]

    E --> F["Authentication"]
    E --> G["PostgreSQL Database"]
    E --> H["Realtime Messaging"]
    E --> I["File Storage"]
```

### Architectural Principles

- **Modularity:** Features are organized into independent modules.
- **Maintainability:** Clear separation of responsibilities.
- **Reactive State:** Riverpod manages application state.
- **Security:** Row Level Security policies protect database access.
- **Scalability:** The architecture supports future feature expansion.

---

<a id="project-structure"></a>

# 10. 📁 Project Structure

```text
Shark-Space/
│
├── android/
├── ios/
├── linux/
├── macos/
├── web/
├── windows/
│
├── lib/
│   ├── main.dart
│   ├── app.dart
│   │
│   ├── core/
│   │   ├── constants/
│   │   ├── router/
│   │   ├── supabase/
│   │   └── theme/
│   │
│   ├── models/
│   ├── providers/
│   ├── features/
│   └── widgets/
│
├── test/
│
├── pubspec.yaml
├── pubspec.lock
├── analysis_options.yaml
├── supabase_schema.sql
├── README.md
└── .gitignore
```

---

<a id="getting-started"></a>

# 11. 🚀 Getting Started

## Prerequisites

Before running the project, ensure that you have:

- Flutter SDK 3.x or later.
- Dart SDK 3.x or later.
- Android Studio or Visual Studio Code.
- A Supabase account.

## Installation

### Step 1 — Clone the Repository

```bash
git clone https://github.com/ahmed90901/Shark-Space.git
```

### Step 2 — Navigate to the Project

```bash
cd Shark-Space
```

### Step 3 — Install Dependencies

```bash
flutter pub get
```

### Step 4 — Configure Supabase

Configure your Supabase project credentials using the project's configuration files.

Never publish private service-role keys, database passwords, or other sensitive credentials.

### Step 5 — Initialize the Database

Open:

```text
supabase_schema.sql
```

Copy its contents into the Supabase SQL Editor and execute the schema.

### Step 6 — Run the Application

```bash
flutter run
```

---

<a id="database-configuration"></a>

# 12. 🗄️ Database Configuration

Shark Space uses Supabase as its backend infrastructure.

| Supabase Component | Purpose |
|---|---|
| Authentication | User registration and login |
| PostgreSQL | Application data storage |
| Row Level Security | Database access protection |
| Realtime | Instant messaging |
| Storage | User images and project documents |

### Storage Configuration

The application may use the following storage buckets, depending on the configured database environment:

| Bucket | Purpose |
|---|---|
| avatars | User profile images |
| pitch-decks | Project presentation documents |

---

<a id="research-methodology"></a>

# 13. 🎓 Research Methodology

The project follows an iterative software development process.

The research and development activities include:

1. Problem identification.
2. Requirements analysis.
3. Dataset collection and preprocessing.
4. Hybrid AI architecture design.
5. Model training and evaluation.
6. Mobile application development.
7. Backend integration.
8. System testing and evaluation.

---

<a id="future-development"></a>

# 14. 🗺️ Future Development

Potential directions for future development include:

- Push notifications.
- Multilingual support.
- Advanced investment analytics.
- Explainable AI recommendations.
- Additional investor and startup datasets.
- Further optimization of the AI model.
- Improved application scalability.
- Expanded web application capabilities.

---

<a id="author"></a>

# 15. 👨‍💻 Author

<div align="center">

<img src="https://github.com/ahmed90901.png" width="120" style="border-radius:50%"/>

## Ahmed Faisal Saleh Mabkhot

**Software Developer | AI & Machine Learning Enthusiast**

Interested in building software applications, intelligent systems, and practical AI solutions.

<br/>

<a href="https://github.com/ahmed90901">
<img src="https://img.shields.io/badge/GitHub-ahmed90901-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://www.linkedin.com/in/ahmed-mabkhot-261537240">
<img src="https://img.shields.io/badge/LinkedIn-Ahmed%20Mabkhot-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

<a href="mailto:ahmedmapkhot@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</div>

---

<a id="license"></a>

# 16. 📄 License

The repository license has not yet been formally documented.

A license file should be added to clarify the permissions and conditions for using, modifying, and distributing this project.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071A36,45:075985,100:06B6D4&height=150&section=footer"/>

## SHARK SPACE

### Turning Ideas Into Opportunities Through Artificial Intelligence.

**Where Innovation Meets Intelligent Investment.**

<br/>

<sub>Developed with dedication and a passion for technology.</sub>

</div>
