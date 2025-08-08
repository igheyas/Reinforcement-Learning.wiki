Week 9: Actor–Critic Architectures
Topics

Advantage Actor–Critic (A2C / A3C)

[Deterministic Policy Gradient (DDPG)](https://github.com/igheyas/Reinforcement-Learning/wiki/DPG)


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
<img width="1734" height="1030" alt="image" src="https://github.com/user-attachments/assets/0b57a983-b2ee-4e53-bbac-2aaddb1eb66f" />
<img width="1590" height="284" alt="image" src="https://github.com/user-attachments/assets/7789f3a7-2555-4e0e-8cb4-a8c7f6a3d529" />
<img width="1616" height="818" alt="image" src="https://github.com/user-attachments/assets/6a81ddd3-b271-4916-b53a-fcf69a0f2b6a" />
<img width="724" height="164" alt="image" src="https://github.com/user-attachments/assets/264d5759-c00f-4896-ae79-656f78a06714" />

```bash
for each iteration:
    for each worker in parallel:  # Synchronous parallelization
        reset environment
        while not done:
            a = sample from π_θ(s)  # Actor selects action
            s', r, done = env.step(a)
            store (s, a, r, s')
            s = s'
    
    # After all workers finish
    for each trajectory:
        compute n-step returns G
        compute advantages A = G - V_φ(s)
    
    # Actor update
    loss_actor = -mean( log π_θ(a|s) * A + β * entropy(π_θ(s)) )
    optimize θ to minimize loss_actor
    
    # Critic update
    loss_critic = mean( (G - V_φ(s))^2 )
    optimize φ to minimize loss_critic
```

<img width="1458" height="688" alt="image" src="https://github.com/user-attachments/assets/d343374b-ccc9-41f8-8168-6fe13e30a493" />
<img width="1724" height="844" alt="image" src="https://github.com/user-attachments/assets/c2d1614f-028b-478b-8a71-03b22a67e6dc" />
<img width="1748" height="854" alt="image" src="https://github.com/user-attachments/assets/ee678974-0b3d-4832-af56-5f61e65f6f8d" />


```bash
# Global shared networks: θ_global, φ_global

def worker_thread():
    θ_local = copy(θ_global)
    φ_local = copy(φ_global)
    while not done:
        reset environment
        for t in 1 to t_max:  # Short rollout
            a = sample from π_θ_local(s)
            s', r, done = env.step(a)
            store (s, a, r, s')
            s = s'
            if t == t_max or done:
                # Compute advantages and returns
                R = V_φ_local(s') if not done else 0
                for i in reversed(range(len(trajectory))):
                    R = r_i + γ * R
                    A_i = R - V_φ_local(s_i)
                
                # Compute gradients
                grad_θ = policy_gradient(θ_local, trajectory, A)
                grad_φ = value_gradient(φ_local, trajectory, R)
                
                # Async update global
                apply_grad_to_global(θ_global, grad_θ)
                apply_grad_to_global(φ_global, grad_φ)
                
                # Resync local
                θ_local = copy(θ_global)
                φ_local = copy(φ_global)
                break
```
<img width="1348" height="788" alt="image" src="https://github.com/user-attachments/assets/6af873f5-8b33-49ab-bdec-f348cc20ab88" />
<img width="1552" height="942" alt="image" src="https://github.com/user-attachments/assets/0d2329e7-2351-4fa1-8e01-c2e2f244ee76" />
<img width="1618" height="718" alt="image" src="https://github.com/user-attachments/assets/0fad2a70-bb84-41d0-947c-c8b33bec594c" />

Student: "Critic Update: The Critic (value function V_φ(s), with parameters φ) is updated to minimize the squared TD error: (r + γ V_φ(s') - V_φ(s))^2." What id TD error--can you explain the equation symbol by symbol


Teacher G:

<img width="1626" height="710" alt="image" src="https://github.com/user-attachments/assets/d7b1c192-f449-4a7f-8cc8-fda59b5e53f3" />
<img width="1792" height="894" alt="image" src="https://github.com/user-attachments/assets/dc4bdced-7979-446d-9060-b2b809c17a80" />
<img width="1658" height="768" alt="image" src="https://github.com/user-attachments/assets/871234c0-1f60-4289-aca2-1f2d631e0092" />
<img width="1678" height="546" alt="image" src="https://github.com/user-attachments/assets/fd770a57-42af-4f48-9c6d-8e66251a7c65" />
<img width="1652" height="622" alt="image" src="https://github.com/user-attachments/assets/d18b6a85-7853-46f9-b5fd-48346867b309" />

Student: "The Actor optimizes the policy parameters θ using policy gradients: ∇_θ J(θ) ≈ E[∇_θ log π_θ(a|s) * " Please explain the above equation symbol by symbol


Teacher G:

<img width="1710" height="920" alt="image" src="https://github.com/user-attachments/assets/44d2ada9-538c-46ef-ba23-e4171ba0ce0f" />
<img width="1800" height="1036" alt="image" src="https://github.com/user-attachments/assets/89a95718-0efa-4009-9c51-80e2c80c8ef3" />
<img width="1620" height="970" alt="image" src="https://github.com/user-attachments/assets/99cdbcea-f304-4d22-97b1-06092aac0771" />
<img width="1736" height="776" alt="image" src="https://github.com/user-attachments/assets/9509d9fa-20e7-4d54-b4a5-d1563a074849" />

Student: can you explain actor's and critic's update functions/rules in plain english? what factors --each update function takes into account


Teacher G:
<img width="1702" height="850" alt="image" src="https://github.com/user-attachments/assets/81575884-a014-4870-b4ab-45b585a771f6" />
<img width="1712" height="998" alt="image" src="https://github.com/user-attachments/assets/cdd19dd0-ab84-4d5f-8d52-60b28959c508" />
<img width="1714" height="812" alt="image" src="https://github.com/user-attachments/assets/c0ee69a8-13f3-4ffb-b83f-8a9bfed5508e" />
<img width="1604" height="876" alt="image" src="https://github.com/user-attachments/assets/1d96b269-9bb7-4bf5-aea8-3be1e4206515" />
<img width="1598" height="200" alt="image" src="https://github.com/user-attachments/assets/9bc0484e-65b2-4d6a-ab7e-bfd62ea64bd8" />


Student:
can you teach me:  Actor–Critic Architectures Topics

Advantage Actor–Critic (A2C / A3C):

Teacher L:
<img width="1710" height="406" alt="image" src="https://github.com/user-attachments/assets/441fe6e9-41b7-4f1b-bfd3-ae89e5c75f62" />

<img width="1714" height="802" alt="image" src="https://github.com/user-attachments/assets/e4bd23d7-195e-48b6-9e21-289e74fc992d" />
<img width="1670" height="418" alt="image" src="https://github.com/user-attachments/assets/b6a326c0-ead1-4d0f-9b15-b3f9bcf23f27" />
<img width="1684" height="922" alt="image" src="https://github.com/user-attachments/assets/9e34fbfc-9860-46bd-a7e3-4d9e2cd33b75" />
<img width="1734" height="942" alt="image" src="https://github.com/user-attachments/assets/edd012e8-2ea4-4237-82d0-ec46069621ee" />
<img width="1736" height="946" alt="image" src="https://github.com/user-attachments/assets/69b2affe-583e-43df-b9cd-9b632dc88dde" />
<img width="1680" height="900" alt="image" src="https://github.com/user-attachments/assets/55bee9bb-cd3c-4449-982c-a843492fa051" />
