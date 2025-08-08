Week 8: Policy Gradient Methods

Topics

REINFORCE algorithm

Variance reduction (baseline functions)


Student: Teach me Policy Gradient Methods 

Teacher C:

<img width="1728" height="906" alt="image" src="https://github.com/user-attachments/assets/aa8f145a-c3fd-4be1-b17d-0d1a3feef532" />

<img width="1652" height="864" alt="image" src="https://github.com/user-attachments/assets/3030e6e2-00e2-4fb1-9dd7-cf0fb338ebae" />
<img width="1334" height="546" alt="image" src="https://github.com/user-attachments/assets/c5bb7b13-496e-469b-8a47-c92b880afce7" />
<img width="1542" height="766" alt="image" src="https://github.com/user-attachments/assets/2e5e4b2a-3c62-4e30-9e08-1564afcde7a2" />
<img width="1466" height="702" alt="image" src="https://github.com/user-attachments/assets/482fdbbd-52ef-46fd-be1f-12b5e9f92292" />
<img width="1476" height="566" alt="image" src="https://github.com/user-attachments/assets/8d50d5ac-440b-48d1-aaa6-a2723282412c" />
<img width="1460" height="882" alt="image" src="https://github.com/user-attachments/assets/724241ce-af3d-470c-8a54-2c5df1232d42" />

Student: can you explain this function step by step symbol by symbol

<img width="1594" height="280" alt="image" src="https://github.com/user-attachments/assets/e91923aa-eeca-40e4-8813-4e052acfd1be" />
<img width="1700" height="964" alt="image" src="https://github.com/user-attachments/assets/23cf8130-69a2-4d3b-8c36-1c4aaa7d98c4" />
<img width="1624" height="1102" alt="image" src="https://github.com/user-attachments/assets/c335b31d-1b34-4a57-8328-2086be9de27c" />
<img width="1666" height="616" alt="image" src="https://github.com/user-attachments/assets/6828c4fa-f501-45c7-b01c-e3b18cba2fda" />

Student: what is a full episode


Teacher C:
<img width="1644" height="838" alt="image" src="https://github.com/user-attachments/assets/7cd0bde1-1f84-4be7-a36a-c359cd9c0709" />
<img width="1664" height="852" alt="image" src="https://github.com/user-attachments/assets/b4e35c78-fc74-4b05-896d-573e45320886" />
<img width="1720" height="676" alt="image" src="https://github.com/user-attachments/assets/b2474ec6-edbb-4997-ab45-b2908b885a90" />


Student: explain REINFORCE algorithm step by step


Teacher C:
<img width="1646" height="1006" alt="image" src="https://github.com/user-attachments/assets/f38fe9ad-b335-4fba-855b-8f290bc5d31f" />

<img width="1572" height="1008" alt="image" src="https://github.com/user-attachments/assets/76f0d3e0-df1d-4db2-8970-2036b23475b7" />
<img width="1364" height="422" alt="image" src="https://github.com/user-attachments/assets/192433a7-b1c0-4d6a-ae49-c468fc1c9dee" />
<img width="1200" height="696" alt="image" src="https://github.com/user-attachments/assets/9921073b-d5ec-4a7a-995b-3912b49a4d2c" />
<img width="1526" height="890" alt="image" src="https://github.com/user-attachments/assets/e5005e4c-36e9-4d11-8498-332460075b78" />

# Pseudocode for REINFORCE

```bash
for episode in range(num_episodes):
    # Generate an episode
    episode_data = []
    state = env.reset()
    done = False
    while not done:
        action = sample_from_policy(state, theta)
        next_state, reward, done = env.step(action)
        episode_data.append((state, action, reward))
        state = next_state
    
    # Compute returns
    returns = []
    G = 0
    for _, _, reward in reversed(episode_data):
        G = reward + gamma * G
        returns.insert(0, G)  # insert at front

    # Update policy parameters
    for (state, action, _), Gt in zip(episode_data, returns):
        grad_log_policy = compute_grad_log_policy(state, action, theta)
        theta += alpha * grad_log_policy * Gt

```
