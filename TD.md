Awesome — let’s dive into Week 5: Temporal-Difference (TD) Learning, step by step!

We’ll cover these one at a time:

Step 1: What is TD(0)?

Step 2: What is TD(λ)?

Step 3: What is SARSA?

Step 4: What is Q-learning (off-policy)?

<img width="1414" height="764" alt="image" src="https://github.com/user-attachments/assets/85c34898-0e9d-4de8-96c3-b7e0e6471da0" />

📌 Key differences from Monte Carlo:

TD(0) doesn’t wait for the episode to finish

TD(0) bootstraps — it uses an estimate to update another estimate

👉 Your turn:
Why might it be helpful to update values after just one step, instead of waiting for the episode to end like in Monte Carlo?


 Exactly!! That’s a perfect insight.

## ✅ Why TD(0) is powerful:
It learns in real-time — after every step, not just at the end of the episode.

This means:

It can improve its value estimates while the episode is still going

It can adapt more quickly to changing environments

That’s why TD(0) is widely used in online RL where you don’t want to wait for an episode to finish.

## Ready for Step 2: What is TD(λ)?
(We’ll see how it blends Monte Carlo and TD(0) using “eligibility traces.”)




