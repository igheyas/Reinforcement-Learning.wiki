Part II: Deep Reinforcement Learning (Weeks 7–12) Week 7: Deep Q-Networks (DQN) Topics

Experience replay, target networks

ε-greedy exploration

Student: can you teach me the following concept of deep reinforcement learning: Experience replay, target networks

Teacher C:
Alright — let’s go step by step, because experience replay and target networks are two of the core tricks that make Deep Reinforcement Learning (Deep RL) stable and effective.

## 1. Experience Replay
(Sometimes called a "Replay Buffer")

### The Problem It Solves
In basic Q-learning or policy updates, you learn from experiences in the order they happen.
But in Deep RL, this causes issues:

Highly correlated data (consecutive states are similar) makes neural networks overfit to recent patterns.

Inefficient use of data — each experience is used only once.

Unstable updates due to the strong correlations.

### The Idea
Instead of training immediately from the latest experience:

Store each experience tuple:
<img width="554" height="178" alt="image" src="https://github.com/user-attachments/assets/bd435de1-eaec-463f-9073-38bd44acac6c" />
<img width="1056" height="630" alt="image" src="https://github.com/user-attachments/assets/af3da765-ed0e-4fe9-8a48-de7cb70a902b" />
<img width="1258" height="1094" alt="image" src="https://github.com/user-attachments/assets/8ec4adfc-0726-4b07-8814-0d5cc153ab9d" />
<img width="1364" height="966" alt="image" src="https://github.com/user-attachments/assets/7d0123a3-2e6d-4f48-a1e8-6de19c1b6959" />

<img width="1704" height="976" alt="image" src="https://github.com/user-attachments/assets/f8d547ce-abfb-4f97-ae6a-dd64c2a87245" />
<img width="1708" height="994" alt="image" src="https://github.com/user-attachments/assets/2d2580db-381f-4aea-a58e-22a20aa2c945" />


Student: Are their many main networks each is trained on step or a few consecutive step and then target network learn from all these main networks?

<img width="1662" height="652" alt="image" src="https://github.com/user-attachments/assets/fc7783ee-b994-4cf4-85da-f0a82a0422d5" />
<img width="1442" height="724" alt="image" src="https://github.com/user-attachments/assets/d81bd2f3-3543-47f2-8102-7c91a1509461" />
<img width="1650" height="760" alt="image" src="https://github.com/user-attachments/assets/71dbe88d-1d9f-497d-bd8e-c79d6408df7a" />


Student: So if main network is update every step then main network will be destabilised--Right? Then Target networks will learn from the destable main networks--how that solves the problem?

Teacher C:

<img width="1660" height="820" alt="image" src="https://github.com/user-attachments/assets/387b4aaa-e9ac-4d0d-a6d1-889e76c622e3" />

<img width="1488" height="792" alt="image" src="https://github.com/user-attachments/assets/0827d8b7-9738-49d8-ab02-4d7539059497" />
<img width="1560" height="626" alt="image" src="https://github.com/user-attachments/assets/5444df25-a4e6-4dc9-b818-6dbb89b33230" />
<img width="1770" height="684" alt="image" src="https://github.com/user-attachments/assets/be468131-00b0-43d3-9647-ea9621bc4c06" />
<img width="1790" height="698" alt="image" src="https://github.com/user-attachments/assets/9cb2bd2d-bde4-437e-a831-d2557033ae32" />

Student: what is prediction (LHS) and target calculation (RHS).


<img width="1666" height="888" alt="image" src="https://github.com/user-attachments/assets/f4298d25-93e0-47dc-84c0-d82e798d5bb9" />
<img width="1012" height="506" alt="image" src="https://github.com/user-attachments/assets/2caa0faf-5950-4ce9-8bef-34225135a571" />
<img width="1754" height="536" alt="image" src="https://github.com/user-attachments/assets/6e2e8a27-1e18-4ab6-b8f6-e8dfd6ab8b95" />
<img width="1632" height="686" alt="image" src="https://github.com/user-attachments/assets/7a114f6a-313b-4adb-ac23-ad8c7d857be0" />

Student: explain ε-greedy exploration?

Teacher C: 
<img width="1586" height="654" alt="image" src="https://github.com/user-attachments/assets/8ab289fe-19f2-42b5-a0bc-ef7d9495f672" />

<img width="1696" height="570" alt="image" src="https://github.com/user-attachments/assets/0e1bad0f-1836-40dc-a10b-7a92e034ddf1" />
<img width="1528" height="512" alt="image" src="https://github.com/user-attachments/assets/05a5ef7f-c424-433b-a6ac-48a19c3abf1c" />
<img width="1408" height="732" alt="image" src="https://github.com/user-attachments/assets/6815d9a1-3ad9-4624-beb3-43f21ddf5eae" />
<img width="1688" height="788" alt="image" src="https://github.com/user-attachments/assets/2d731dc3-1713-4a76-bc1e-a100f0362370" />

