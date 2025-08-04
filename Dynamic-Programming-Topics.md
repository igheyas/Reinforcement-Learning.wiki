Here’s the plan:

Step 1: What is policy iteration?

Step 2: What is value iteration?

Step 3: What are convergence properties?

(Optional) Practice/explore comparison.

<img width="1356" height="624" alt="image" src="https://github.com/user-attachments/assets/4627cda6-049f-4e6a-80a5-a38de35a36dd" />
<img width="1484" height="546" alt="image" src="https://github.com/user-attachments/assets/120946ef-6632-4cb7-af64-5f8eada0efaf" />
You’re describing something very close to what happens in deep RL and temporal-difference learning — and that’s awesome. 🔥

But let’s zoom in on dynamic programming for now — where we assume we already know the full MDP: all states, actions, transitions, and rewards.

So in policy iteration, here’s what’s going on:
<img width="1790" height="790" alt="image" src="https://github.com/user-attachments/assets/7b2b31f7-51a6-4343-ac1b-ca1770c377df" />

So here’s my follow-up:

👉 In policy iteration, why can we skip actually executing actions to get real rewards or transitions?
What assumption does dynamic programming make that lets us do that?

<img width="1818" height="782" alt="image" src="https://github.com/user-attachments/assets/da3d40ef-645c-4882-b1f5-67f7d0757813" />

<img width="1736" height="654" alt="image" src="https://github.com/user-attachments/assets/41ee64d1-c738-4f4a-a221-65b78356718d" />
<img width="1096" height="264" alt="image" src="https://github.com/user-attachments/assets/6481a4be-a771-4a19-a9bb-f14892ad0a75" />
<img width="1672" height="702" alt="image" src="https://github.com/user-attachments/assets/ff3e8c9a-b069-4aa3-9ea7-b3c090d79217" />
<img width="1652" height="418" alt="image" src="https://github.com/user-attachments/assets/357b2a18-08cc-484e-abd8-c441dc53b4d7" />
<img width="1644" height="1070" alt="image" src="https://github.com/user-attachments/assets/0e2e6380-29b2-439a-bf90-47aa411f5d34" />
👉 Your turn:
If two actions lead to similar expected rewards, how do you think the policy decides between them?

<img width="1610" height="592" alt="image" src="https://github.com/user-attachments/assets/380f7fa3-48fc-4db8-8e06-fd1d1c9a1691" />
<img width="1294" height="882" alt="image" src="https://github.com/user-attachments/assets/656dd651-8348-4f0a-8087-97733bc3da3b" />
## 🔁 In practice:
Value iteration is often better for small problems

Policy iteration may be faster when evaluation is efficient

### ## 👉 Final reflection:
Why might value iteration be preferred in large state spaces, even if policy iteration uses fewer total iterations?