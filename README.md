# Memory-Augmented Federated Learning (MAFL)

A decentralized federated learning framework that enables selective knowledge sharing through structured knowledge capsules and improves learning stability using Elastic Weight Consolidation (EWC).

## Overview

Traditional Federated Learning enables multiple clients to collaboratively train a shared model without directly sharing their raw data. However, conventional approaches can struggle when client data is heterogeneous, imbalanced, and non-IID.

This project proposes **Memory-Augmented Federated Learning (MAFL)**, a knowledge-centric federated learning framework designed to improve collaboration between decentralized clients.

Instead of relying only on complete model parameter exchange, MAFL enables clients to selectively share structured knowledge through:

- Data Capsules
- Model Capsules
- Selective Gossip-Based Knowledge Exchange
- PCA-Based Feature Filtering
- EWC-Based Knowledge Retention

The framework was evaluated under a feature-skewed non-IID setting using multiple clients and compared against traditional Federated Learning and decentralized learning approaches.

---

## Key Idea

                    Client 1
                       │
                       │
              ┌────────▼────────┐
              │ Local Training  │
              └────────┬────────┘
                       │
                       ▼
                 Data Capsules
                       │
                       │
                       ▼
              Selective Knowledge
                  Exchange
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
       Client 2     Client 3     Client N
          │            │            │
          └────────────┼────────────┘
                       │
                       ▼
                 Model Capsules
                       │
                       ▼
             EWC-Regularized Learning
                       │
                       ▼
               Knowledge Retention

The central idea is to exchange valuable knowledge representations rather than relying exclusively on full model updates.


System Architecture
                  Distributed Clients
        ┌──────────────┬──────────────┬──────────────┐
        │              │              │
        ▼              ▼              ▼
    Client 1       Client 2       Client N
        │              │              │
        ▼              ▼              ▼
   Local Dataset   Local Dataset   Local Dataset
        │              │              │
        ▼              ▼              ▼
  PCA Feature Extraction
        │              │              │
        ▼              ▼              ▼
  Data Capsule Creation
        │              │              │
        └──────────────┼──────────────┘
                       ▼
              Selective Gossip Exchange
                       │
                       ▼
              Knowledge Capsule Sharing
                       │
                       ▼
                Model Capsule Updates
                       │
                       ▼
             EWC-Regularized Training
                       │
                       ▼
              Stable Collaborative Learning
              
Knowledge Capsules

1. Data Capsules

Data capsules represent important information extracted from local client data.

A data capsule can contain:

PCA-filtered feature representations
Labels
Confidence information
Rarity information
Source/client metadata

This enables clients to selectively identify and share useful knowledge, particularly information associated with underrepresented or rare classes.

2. Model Capsules

Model capsules contain information related to the learned model state, including:

Model weights
Performance metrics
Associated data capsule information
Provenance and source information

This allows knowledge to be exchanged in a more structured manner.

Learning Workflow

1. Local Data Preparation

Each client receives its own local dataset partition.

The data is distributed in a non-IID manner to simulate realistic federated learning conditions where different clients may have different data distributions.

2. PCA-Based Feature Processing

Principal Component Analysis (PCA) is used to filter and represent important information from the local data.

3. Data Capsule Creation

Each client generates structured data capsules containing useful information extracted from its local data.

4. Local Model Training

Clients independently train their local models using their own private data.

Raw client data is not directly shared with other clients.

5. Selective Knowledge Exchange

Clients participate in a gossip-based communication process and selectively exchange valuable knowledge capsules.

6. Model Capsule Generation

Clients generate model capsules containing learned model information and relevant performance metadata.

7. Knowledge Integration

Received knowledge is integrated into the local learning process.

8. EWC Regularization

Elastic Weight Consolidation (EWC) is used to protect important previously learned parameters and reduce catastrophic forgetting during knowledge integration.

9. Evaluation

The proposed MAFL framework is compared with different federated learning configurations under non-IID conditions.

-Compared Approaches

The experimental evaluation compares:

Approach	Description
FedAvg	Centralized federated averaging baseline
Decentralized Gossip FL	Peer-to-peer model exchange
MAFL without EWC	Capsule-based learning without memory regularization
MAFL with EWC	Full proposed framework
Experimental Setup

The framework was evaluated using:

A public cardiovascular disease dataset
Feature-skewed non-IID data distribution
15 decentralized clients
Multiple communication and training rounds
Comparative evaluation across different federated learning approaches

The experiments analyze:

Accuracy
Standard deviation across clients
Minority-class performance
Recall and F1-score
Recall gap
Communication cost
Training time
Convergence stability
Results

The experiments show that the proposed MAFL framework provides more stable collaborative learning under heterogeneous non-IID conditions.

The framework demonstrates:

->Improved stability across training rounds
->Lower inter-client accuracy variation
->Better handling of minority-class information
->Improved fairness across clients
->Reduced impact of catastrophic forgetting
->More selective knowledge exchange compared with full model sharing

Key Comparison

Metric	                MAFL
Recall Gap	            0.11
Communication Cost	    0.62

The MAFL framework combines capsule-based knowledge exchange with EWC regularization to achieve a more stable learning process under heterogeneous client distributions.

Technologies Used
Python
PyTorch
NumPy
Pandas
Scikit-learn
PCA
Federated Learning
Decentralized Learning
Gossip Communication
Elastic Weight Consolidation (EWC)
Jupyter Notebook

Research Publication

This project was developed as a research-oriented implementation of Memory-Augmented Federated Learning.
The complete research paper is included in this repository:
Memory-Augmented Federated Learning: A Knowledge-Centric Approach for Stable and Efficient Decentralized Learning

The paper discusses the proposed architecture, capsule-based knowledge exchange, EWC-based knowledge retention, experimental setup, and comparative evaluation.

Future Improvements

Potential future extensions include:

1.Fully decentralized client discovery
2.Improved capsule selection strategies
3.Privacy-preserving capsule encryption
4.Differential privacy mechanisms
5.Secure aggregation
6.Adaptive capsule exchange policies
7.Large-scale client experimentation
8.Deployment across real-world distributed healthcare environments

Author

R Rahul
Computer Science Engineering Student
