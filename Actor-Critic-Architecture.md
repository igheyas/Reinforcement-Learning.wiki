Week 9: Actor–Critic Architectures
Topics

Advantage Actor–Critic (A2C / A3C)

Deterministic Policy Gradient (DDPG)


Student: Teach me Actor–Critic Architectures
Topics

Advantage Actor–Critic (A2C / A3C)



Teacher C: 
<img width="1632" height="970" alt="image" src="https://github.com/user-attachments/assets/db667ee9-30ef-4e78-8bd1-0002818e0f00" />
<img width="1100" height="668" alt="image" src="https://github.com/user-attachments/assets/5e2effce-97e5-4466-ba22-05d3a3421e32" />
<img width="1208" height="740" alt="image" src="https://github.com/user-attachments/assets/ecd0b0a5-4626-437f-9ffa-8f5b5c4a90c3" />
<img width="1228" height="686" alt="image" src="https://github.com/user-attachments/assets/ede210df-a910-43eb-93e3-238f580d10d5" />
<img width="1250" height="650" alt="image" src="https://github.com/user-attachments/assets/f46f79a2-5313-4654-8cb8-549f3f496aad" />
<img width="1374" height="746" alt="image" src="https://github.com/user-attachments/assets/126c7bf6-d626-4a41-a81a-4e7575fd50de" />
<img width="1632" height="906" alt="image" src="https://github.com/user-attachments/assets/7f952cc7-cd03-446e-87ab-de618e445aba" />


Teacher P:
<img width="1690" height="604" alt="image" src="https://github.com/user-attachments/assets/9a1bbc27-7253-46a9-9b7b-4dd088dff011" />

<img width="1516" height="482" alt="image" src="https://github.com/user-attachments/assets/65d8f9ba-36d4-4a58-9472-6dcca44b6c87" />
<img width="1676" height="642" alt="image" src="https://github.com/user-attachments/assets/fe74631b-5d59-4d48-a70d-55280b3abefb" />
<img width="1414" height="626" alt="image" src="https://github.com/user-attachments/assets/27b73061-ca92-4c94-83c9-e16cc260eac1" />
<img width="1430" height="510" alt="image" src="https://github.com/user-attachments/assets/330d3d05-63ec-4488-a383-4554c3fb966d" />
<img width="1886" height="838" alt="image" src="https://github.com/user-attachments/assets/f76dcbbe-6cd6-447b-b545-9458e9e18437" />
<img width="1538" height="898" alt="image" src="https://github.com/user-attachments/assets/757753ea-d5d2-4ffd-a0d7-ffe31be7f981" />
<img width="1426" height="218" alt="image" src="https://github.com/user-attachments/assets/8b50d260-4b6c-4d23-ba9c-4b1331accf9a" />

```bash
# Pseudocode outline
for each worker:
    while not done:
        # Actor samples actions, Critic computes value
        action = actor(state)
        value = critic(state)
        # Step environment, collect reward
        next_state, reward, done = env.step(action)
        # Compute advantage
        advantage = reward + gamma * critic(next_state) - value
        # Update actor and critic
        actor_loss = -log_prob(action) * advantage
        critic_loss = (reward + gamma * critic(next_state) - value) ** 2
        update(actor, actor_loss)
        update(critic, critic_loss)

```

Teacher G:
<img width="1678" height="470" alt="image" src="https://github.com/user-attachments/assets/43143de6-b260-4432-a684-d8c112e19921" />
<img width="1594" height="626" alt="image" src="https://github.com/user-attachments/assets/dbc7e417-338c-437e-8bdf-8a97d1d96ab3" />
<img width="1662" height="654" alt="image" src="https://github.com/user-attachments/assets/d058cb4d-e8c1-45ef-babe-2257a353220c" />
