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


<img width="886" height="908" alt="image" src="https://github.com/user-attachments/assets/3efdacf4-fb95-4150-b739-7c446cf63678" />


<img width="1614" height="684" alt="image" src="https://github.com/user-attachments/assets/645ec0c2-4192-4c42-8903-92fe994cbef3" />
👉 Can you guess:
Why might TD(λ) be helpful in long episodes with delayed rewards (where reward only comes at the end)?
<img width="1734" height="776" alt="image" src="https://github.com/user-attachments/assets/e65a5613-a484-4471-9311-08cd853c5e22" />
Ready for Step 3: What is SARSA?
We’ll learn how to apply TD ideas to action-values next.

# SARSA
<img width="1608" height="936" alt="image" src="https://github.com/user-attachments/assets/8d3740d7-c1fe-45a1-abe1-70ef58fc7b4f" />
<img width="1784" height="918" alt="image" src="https://github.com/user-attachments/assets/2d5cae49-88ba-41b5-8d9c-3395071cc114" />

Yes — exactly! 🎯 Let's make that idea super clear:

## ✅ SARSA learns from what really happened:
It uses the action the agent actually took (which may be random, due to ε-greedy exploration), not the best possible action.

So if the agent explores, SARSA learns the value of being exploratory — it reflects real behavior.

That’s why it’s called on-policy.

## 📌 Why this matters:

If your agent is still exploring, SARSA learns:

“What happens if I keep exploring like this?”

Whereas Q-learning (coming next) says:

“What would happen if I always picked the best action?”

✅ Ready for Step 4: Q-learning (off-policy)?


<img width="1582" height="934" alt="image" src="https://github.com/user-attachments/assets/2b042154-533f-43a5-b0a6-4a9eaece6e4d" />

<img width="1782" height="800" alt="image" src="https://github.com/user-attachments/assets/2c7e1eb9-ffd6-4e61-a2dd-15293592f0c8" />

<img width="1390" height="892" alt="image" src="https://github.com/user-attachments/assets/16ec561b-2f63-4bb4-ab81-174a173c0ccc" />

<img width="1688" height="816" alt="image" src="https://github.com/user-attachments/assets/1afcaa0f-d5ec-42b9-a456-e2a8a936b7f3" />

<img width="1774" height="900" alt="image" src="https://github.com/user-attachments/assets/ee5270ce-487e-4c3a-8ff5-fb69c0f3509e" />

<img width="1802" height="900" alt="image" src="https://github.com/user-attachments/assets/0931a7c7-0cbc-4e13-afcc-6f4dd089ce0b" />
✅ You now understand:

TD(0)

TD(λ)

SARSA

Q-learning

Want to do a quick mini-quiz to test your understanding? Or go on to Week 6: Function Approximation?

---
### Student1: Ok before proceeding further lets work on a few confusions I have on the what I have learnt so far--what is the difference between SARSA and Q-learning? Q learning always takes the next best approach it thinks and learn from it--right?

### Teacher_C: Yes — great question! Let’s clear up the difference between SARSA and Q-learning clearly and simply. 🌟

<img width="1612" height="688" alt="image" src="https://github.com/user-attachments/assets/f847ffa6-b123-454a-a5ca-3e2c0a0dbcb0" />

###  Summary in your words:
SARSA = “Learn from what I actually did”

Q-learning = “Learn from what I should have done (best action)”

### 🎯 So yes — you're right:
Q-learning always learns from the next best action, even if it didn't take it.

That’s what makes it off-policy — it behaves randomly sometimes, but learns as if it acted greedily.

### 👉 Question for you:
Can you think of a situation where SARSA might be safer than Q-learning?

Student1: no you explain
Teacher_C:Great! Let me walk you through it. 🧠

### ✅ When is SARSA safer than Q-learning?
Imagine an agent is learning to walk on a cliff edge (like in the Cliff Walking environment from Sutton & Barto). If it falls off the cliff, it gets a huge negative reward.

Now compare:
### 🔹 Q-learning:
Learns the optimal greedy path — right along the edge of the cliff (it gives the highest reward)

But during exploration (ε-greedy), it might randomly step off the cliff

Q-learning ignores that risk when learning, because it assumes greedy behavior

📌 Risky during training

🔹###  SARSA:
Learns the value of the actual exploratory behavior

It sees that exploring near the cliff is dangerous

So it learns to take a safer path, even if it's a little longer

### 📌 Safer during training

So:

SARSA is better when exploration itself is risky, because it learns about the real (ε-greedy) behavior.

Want to try a small quiz question to test your understanding of SARSA vs Q-learning? Or keep going to Week 7 (Deep Q-Networks)?


Student 1: I am trying to understand SARSA learning and Q learning --can you explain them to me in simple language--what they are

Teacher G: <html>
<body>
<!--StartFragment--><style>[stylesheet-group="0"]{}
body{margin:0;}
button::-moz-focus-inner,input::-moz-focus-inner{border:0;padding:0;}
html{-ms-text-size-adjust:100%;-webkit-text-size-adjust:100%;-webkit-tap-highlight-color:rgba(0,0,0,0);}
input::-webkit-search-cancel-button,input::-webkit-search-decoration,input::-webkit-search-results-button,input::-webkit-search-results-decoration{display:none;}
[stylesheet-group="1"]{}
.css-146c3p1{background-color:rgba(0,0,0,0.00);border:0 solid black;box-sizing:border-box;color:rgba(0,0,0,1.00);display:inline;font:14px -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;list-style:none;margin:0px;padding:0px;position:relative;text-align:start;text-decoration:none;white-space:pre-wrap;word-wrap:break-word;}
.css-175oi2r{align-items:stretch;background-color:rgba(0,0,0,0.00);border:0 solid black;box-sizing:border-box;display:flex;flex-basis:auto;flex-direction:column;flex-shrink:0;list-style:none;margin:0px;min-height:0px;min-width:0px;padding:0px;position:relative;text-decoration:none;z-index:0;}
.css-1jxf684{background-color:rgba(0,0,0,0.00);border:0 solid black;box-sizing:border-box;color:inherit;display:inline;font:inherit;list-style:none;margin:0px;padding:0px;position:relative;text-align:inherit;text-decoration:none;white-space:inherit;word-wrap:break-word;}
.css-9pa8cd{bottom:0px;height:100%;left:0px;opacity:0;position:absolute;right:0px;top:0px;width:100%;z-index:-1;}
[stylesheet-group="2"]{}
.r-13awgt0{flex:1;}
.r-1adg3ll{display:block;}
.r-1jkafct{border-bottom-left-radius:2px;border-bottom-right-radius:2px;border-top-left-radius:2px;border-top-right-radius:2px;}
.r-1phboty{border-bottom-style:solid;border-left-style:solid;border-right-style:solid;border-top-style:solid;}
.r-1udh08x{overflow-x:hidden;overflow-y:hidden;}
.r-4iw3lz{border-bottom-width:0;border-left-width:0;border-right-width:0;border-top-width:0;}
.r-4qtqp9{display:inline-block;}
.r-6koalj{display:flex;}
.r-bztko3{overflow-x:visible;overflow-y:visible;}
.r-crgep1{margin:0px;}
.r-hvic4v{display:none;}
.r-krxsd3{display:-webkit-box;}
.r-rs99b7{border-bottom-width:1px;border-left-width:1px;border-right-width:1px;border-top-width:1px;}
.r-sdzlij{border-bottom-left-radius:9999px;border-bottom-right-radius:9999px;border-top-left-radius:9999px;border-top-right-radius:9999px;}
.r-t60dpp{padding:0px;}
.r-wwvuq4{padding:0;}
.r-xoduu5{display:inline-flex;}
.r-ywje51{margin:auto;}
.r-z2wwpe{border-bottom-left-radius:4px;border-bottom-right-radius:4px;border-top-left-radius:4px;border-top-right-radius:4px;}
[stylesheet-group="2.1"]{}
.r-1559e4e{padding-bottom:2px;padding-top:2px;}
.r-1fkl15p{padding-left:32px;padding-right:32px;}
.r-3o4zer{padding-left:12px;padding-right:12px;}
.r-3pj75a{padding-left:16px;padding-right:16px;}
.r-cxgwc0{padding-left:24px;padding-right:24px;}
.r-dd0y9b{padding-bottom:20px;padding-top:20px;}
.r-ddtstp{margin-bottom:0px;margin-top:0px;}
.r-dp7rxi{padding-bottom:40px;padding-top:40px;}
.r-f8sm7e{margin-left:auto;margin-right:auto;}
.r-n7gxbd{padding-left:4px;padding-right:4px;}
.r-s49dbf{margin-bottom:1px;margin-top:1px;}
.r-sjygvo{padding-left:1em;padding-right:1em;}
[stylesheet-group="2.2"]{}
.r-1ca1ndr{margin-left:0.5em;}
.r-1ez5h0i{margin-left:4px;}
.r-1gs4q39{margin-right:4px;}
.r-1kkk96v{margin-left:8px;}
.r-1kpi4qh{margin-left:0.075em;}
.r-1l2kgy{margin-right:0.5em;}
.r-1q6cnnd{right:-2px;}
.r-1wron08{margin-right:8px;}
.r-3t4u6i{margin-left:2px;}
.r-45ll9u{left:50%;}
.r-5f1w11{left:-2px;}
.r-k4bwe5{margin-right:0.075em;}
.r-o59np7{padding-right:8px;}
.r-ocobd0{right:50%;}
.r-qjj4hq{padding-left:8px;}
.r-x1x4zq{margin-right:2px;}
[stylesheet-group="3"]{}
.r-105ug2t{pointer-events:auto!important;}
.r-109y4c4{height:1px;}
.r-10ptun7{height:16px;}
.r-10v3vxq{transform:scaleX(-1);}
.r-117bsoe{margin-bottom:20px;}
.r-11c0sde{margin-top:24px;}
.r-11j9u27{visibility:hidden;}
.r-12181gd{box-shadow:0 0 2px rgba(0,0,0,0.03) inset;}
.r-12sks89{min-height:22px;}
.r-12vffkv>*{pointer-events:auto;}
.r-12vffkv{pointer-events:none!important;}
.r-12ym1je{width:18px;}
.r-135wba7{line-height:24px;}
.r-13qz1uu{width:100%;}
.r-13wfysu{-webkit-text-decoration-line:none;text-decoration-line:none;}
.r-146iojx{max-width:300px;}
.r-1472mwg{height:24px;}
.r-14j79pv{color:rgba(83,100,113,1.00);}
.r-14lw9ot{background-color:rgba(255,255,255,1.00);}
.r-15ysp7h{min-height:32px;}
.r-16dba41{font-weight:400;}
.r-16y2uox{flex-grow:1;}
.r-176fswd{transform:translateX(-50%) translateY(-50%);}
.r-1777fci{justify-content:center;}
.r-17bb2tj{animation-duration:0.75s;}
.r-17leim2{background-repeat:repeat;}
.r-17s6mgv{justify-content:flex-end;}
.r-18jsvk2{color:rgba(15,20,25,1.00);}
.r-18tzken{width:56px;}
.r-18u37iz{flex-direction:row;}
.r-18yzcnr{height:22px;}
.r-19wmn03{width:20px;}
.r-19yznuf{min-height:52px;}
.r-1abnn5w{animation-play-state:paused;}
.r-1acpoxo{width:36px;}
.r-1ad0z5i{word-break:break-all;}
.r-1awozwy{align-items:center;}
.r-1b43r93{font-size:14px;}
.r-1betnmo{max-width:672px;}
.r-1blnp2b{width:72px;}
.r-1blvdjr{font-size:23px;}
.r-1ceczpf{min-height:24px;}
.r-1cwl3u0{line-height:16px;}
.r-1d2f490{left:0px;}
.r-1ddef8g{-webkit-text-decoration-line:underline;text-decoration-line:underline;}
.r-1dn12g7{line-height:48px;}
.r-1ebb2ja{list-style:none;}
.r-1ff274t{text-align:right;}
.r-1gkfh8e{font-size:11px;}
.r-1h0z5md{justify-content:flex-start;}
.r-1h8ys4a{padding-top:4px;}
.r-1hjwoze{height:18px;}
.r-1iln25a{word-wrap:normal;}
.r-1inkyih{font-size:17px;}
.r-1ipicw7{width:300px;}
.r-1iusvr4{flex-basis:0px;}
.r-1janqcz{width:16px;}
.r-1jaylin{width:-webkit-max-content;width:-moz-max-content;width:max-content;}
.r-1k78y06{font-family:Tahoma, Arial, sans-serif;}
.r-1kihuf0{align-self:center;}
.r-1ldzwu0{animation-timing-function:linear;}
.r-1loqt21{cursor:pointer;}
.r-1mlwlqe{flex-basis:auto;}
.r-1mrlafo{background-position:0;}
.r-1muvv40{animation-iteration-count:infinite;}
.r-1mwlp6a{height:56px;}
.r-1nao33i{color:rgba(231,233,234,1.00);}
.r-1niwhzg{background-color:rgba(0,0,0,0.00);}
.r-1ny4l3l{outline-style:none;}
.r-1oifz5y{background-color:rgba(170,17,0,1.00);}
.r-1oszu61{align-items:stretch;}
.r-1otgn73{touch-action:manipulation;}
.r-1p0dtai{bottom:0px;}
.r-1pi2tsx{height:100%;}
.r-1ps3wis{min-width:44px;}
.r-1qd0xha{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;}
.r-1qi8awa{min-width:36px;}
.r-1r5jyh0{min-height:130px;}
.r-1r8g8re{height:36px;}
.r-1s2hp8q{min-height:26px;}
.r-1sxrcry{background-size:auto;}
.r-1tl8opc{font-family:"Segoe UI",Meiryo,system-ui,-apple-system,BlinkMacSystemFont,sans-serif;}
.r-1to6hqq{background-color:rgba(255,212,0,1.00);}
.r-1ttztb7{text-align:inherit;}
.r-1udbk01{text-overflow:ellipsis;}
.r-1v2oles{top:50%;}
.r-1vmecro{direction:rtl;}
.r-1vr29t4{font-weight:800;}
.r-1wb8bfx{text-decoration-thickness:2px;}
.r-1wbh5a2{flex-shrink:1;}
.r-1wyyakw{z-index:-1;}
.r-1xcajam{position:fixed;}
.r-1xk2f4g{clip:rect(1px, 1px, 1px, 1px);}
.r-1xnzce8{-moz-user-select:text;-webkit-user-select:text;user-select:text;}
.r-1xvli5t{height:1.25em;}
.r-1y7e96w{min-width:22px;}
.r-1ye8kvj{max-width:600px;}
.r-1yef0xd{animation-name:r-11cv4x;}
.r-1yjpyg1{font-size:31px;}
.r-1ykxob0{top:60%;}
.r-2o02ov{margin-top:40px;}
.r-2tavb8{background-color:rgba(0,0,0,0.60);}
.r-2yi16{min-height:36px;}
.r-36ujnk{font-style:italic;}
.r-37tt59{line-height:32px;}
.r-3s2u2q{white-space:nowrap;}
.r-417010{z-index:0;}
.r-4gszlv{background-size:cover;}
.r-4wgw6l{min-width:32px;}
.r-54znze{color:rgba(239,243,244,1.00);}
.r-56xrmm{line-height:12px;}
.r-6026j{background-color:rgba(255,255,255,0.85);}
.r-633pao{pointer-events:none!important;}
.r-6416eg{-moz-transition-property:background-color, box-shadow;-webkit-transition-property:background-color, box-shadow;transition-property:background-color, box-shadow;}
.r-64el8z{min-width:52px;}
.r-7q8q6z{cursor:default;}
.r-8akbws{-webkit-box-orient:vertical;}
.r-8jfcpp{top:-2px;}
.r-92ng3h{width:1px;}
.r-a023e6{font-size:15px;}
.r-adyw6z{font-size:20px;}
.r-agouwx{transform:translateZ(0);}
.r-ah5dr5>*{pointer-events:none;}
.r-ah5dr5{pointer-events:auto!important;}
.r-aqfbo4{backface-visibility:hidden;}
.r-b88u0q{font-weight:700;}
.r-bcqeeo{min-width:0px;}
.r-bnwqim{position:relative;}
.r-bt1l66{min-height:20px;}
.r-bvlit7{margin-bottom:-12px;}
.r-clrlgt{animation-name:r-imtty0;}
.r-deolkf{box-sizing:border-box;}
.r-dflpy8{height:1.2em;}
.r-dnmrzs{max-width:100%;}
.r-ehq7j7{background-size:contain;}
.r-emqnss{transform:translateZ(0px);}
.r-eqz5dr{flex-direction:column;}
.r-ero68b{min-height:40px;}
.r-fdjqy7{text-align:left;}
.r-fm7h5w{font-family:"TwitterChirpExtendedHeavy","Verdana",-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;}
.r-h9hxbl{width:1.2em;}
.r-icoktb{opacity:0.5;}
.r-ifefl9{min-height:0px;}
.r-impgnl{transform:translateX(50%) translateY(-50%);}
.r-iphfwy{padding-bottom:4px;}
.r-ipm5af{top:0px;}
.r-jmul1s{transform:scale(1.1);}
.r-jwli3a{color:rgba(255,255,255,1.00);}
.r-kemksi{background-color:rgba(0,0,0,1.00);}
.r-lp5zef{min-width:24px;}
.r-lrsllp{width:24px;}
.r-lrvibr{-moz-user-select:none;-webkit-user-select:none;user-select:none;}
.r-m6rgpd{vertical-align:text-bottom;}
.r-majxgm{font-weight:500;}
.r-n6v787{font-size:13px;}
.r-nhe8su{animation-duration:0.5s;}
.r-nvplwv{animation-timing-function:ease-out;}
.r-nwxazl{line-height:40px;}
.r-o7ynqc{transition-duration:0.2s;}
.r-peo1c{min-height:44px;}
.r-poiln3{font-family:inherit;}
.r-pp5qcn{vertical-align:-20%;}
.r-q4m81j{text-align:center;}
.r-qlhcfr{font-size:0.001px;}
.r-qvk6io{line-height:0px;}
.r-qvutc0{word-wrap:break-word;}
.r-rjixqe{line-height:20px;}
.r-rki7wi{bottom:12px;}
.r-s67bdx{font-size:48px;}
.r-sb58tz{max-width:1000px;}
.r-tjvw6i{text-decoration-thickness:1px;}
.r-u6sd8q{background-repeat:no-repeat;}
.r-u8s1d{position:absolute;}
.r-ueyrd6{line-height:36px;}
.r-uho16t{font-size:34px;}
.r-vkv6oe{min-width:40px;}
.r-vlxjld{color:rgba(247,249,249,1.00);}
.r-vqxq0j{border:0 solid black;}
.r-vrz42v{line-height:28px;}
.r-vvn4in{background-position:center;}
.r-wy61xf{height:72px;}
.r-x3cy2q{background-size:100% 100%;}
.r-x572qd{background-color:rgba(247,249,249,1.00);}
.r-xigjrr{-webkit-filter:blur(4px);filter:blur(4px);}
.r-yc9v9c{width:22px;}
.r-yfoy6g{background-color:rgba(21,32,43,1.00);}
.r-yn5ncy{animation-fill-mode:both;}
.r-yy2aun{font-size:26px;}
.r-yyyyoo{fill:currentcolor;}
.r-z7pwl0{max-width:700px;}
.r-z80fyv{height:20px;}
.r-zchlnj{right:0px;}
@-webkit-keyframes r-11cv4x{0%{transform:rotate(0deg);}100%{transform:rotate(360deg);}}
@-webkit-keyframes r-imtty0{0%{opacity:0;}100%{opacity:1;}}
@keyframes r-11cv4x{0%{transform:rotate(0deg);}100%{transform:rotate(360deg);}}
@keyframes r-imtty0{0%{opacity:0;}100%{opacity:1;}}
.r-3qd6yo{position:absolute;visibility:hidden;top:0;width:50px;pointer-events:none}
.r-3qd6yo.loaded{visibility:visible;top:50vh;width:50px}</style><div style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-adyw6z r-135wba7 r-b88u0q" style="display: block; margin-bottom: 0.5em; color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Reinforcement Learning Basics</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1adg3ll r-1g7jtus r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Before diving into SARSA and Q-learning, let's quickly cover the basics. Reinforcement learning (RL) is a type of machine learning where an agent (like a robot or AI) learns to make decisions by interacting with an environment. The agent takes actions, receives rewards (or penalties), and aims to maximize total rewards over time. Think of it like training a dog: good behaviors get treats, bad ones don't.</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1adg3ll r-1g7jtus r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Key terms:</span></span></span></span><ul dir="ltr" style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0px 1.25em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">State (S)</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: The current situation or position (e.g., a dog's location in a room).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Action (A)</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: What the agent does (e.g., sit, run, or jump).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Reward (R)</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Feedback from the environment (e.g., +1 for a treat, -1 for a scolding).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Policy</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: A strategy or rule for choosing actions in states.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Q-value (Q(S, A))</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: An estimate of how good a specific action is in a specific state, based on expected future rewards.</span></span></span></li></ul><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1adg3ll r-1g7jtus r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Both SARSA and Q-learning are algorithms that help the agent learn these Q-values to make better decisions. They're part of "temporal difference" learning, meaning they update estimates based on differences between predicted and actual rewards.</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-adyw6z r-135wba7 r-b88u0q" style="display: block; margin-top: 1.5em; margin-bottom: 0.5em; color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Q-Learning: The "Optimistic Explorer"</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1adg3ll r-1x3r274 r-p1pxzi" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Q-learning is an </span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">off-policy</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"> RL algorithm. "Off-policy" means it learns the best possible actions even if the agent isn't following the best policy right now—it's like planning for the ideal future while exploring randomly.</span></span></span></span><ul dir="ltr" style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0px 1.25em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">How it works in simple steps</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">:</span></span></span><ol start="1" style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0.75em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">The agent is in state S and picks an action A (often exploring randomly at first).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">It performs A, moves to a new state S', and gets a reward R.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">To update the Q-value for (S, A), it looks at the </span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">best possible action</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"> in S' (the one with the highest Q-value) and uses that to estimate future rewards.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Update formula (in plain English): New Q(S, A) = Old Q(S, A) + learning rate * (R + discount * max Q(S', best A') - Old Q(S, A)).</span></span></span><ul style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0.75em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">"Discount" is a factor (like 0.9) to value immediate rewards more than distant ones.</span></span></span></li></ul></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Repeat this over many episodes (trials) until Q-values stabilize.</span></span></span></li></ol></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Analogy</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Imagine you're lost in a maze looking for treasure. Q-learning assumes you'll always take the absolute best path from the next room onward, even if you're currently wandering aimlessly. It's optimistic and learns the shortest path quickly but might ignore risks in real exploration.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Pros</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Converges to the optimal policy if explored enough. Great for environments where you can afford to dream big.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Cons</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Can be over-optimistic in risky settings (e.g., if the "best" action sometimes leads to a cliff).</span></span></span></li></ul><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-adyw6z r-135wba7 r-b88u0q" style="display: block; margin-top: 1.5em; margin-bottom: 0.5em; color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">SARSA: The "Realistic Follower"</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1adg3ll r-1x3r274 r-p1pxzi" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">SARSA stands for State-Action-Reward-State-Action. It's an </span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">on-policy</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"> algorithm, meaning it learns based on the policy the agent is actually following—including its exploratory mistakes.</span></span></span></span><ul dir="ltr" style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0px 1.25em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">How it works in simple steps</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">:</span></span></span><ol start="1" style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0.75em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">The agent is in state S and picks action A (based on its current policy, like epsilon-greedy: mostly best action, sometimes random).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">It performs A, moves to S', gets R, and immediately picks the next action A' in S' (again, based on the same policy).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Update the Q-value for (S, A) using the actual A' chosen (not the best one).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Update formula: New Q(S, A) = Old Q(S, A) + learning rate * (R + discount * Q(S', A') - Old Q(S, A)).</span></span></span><ul style="display: block; padding-inline-start: 2em; list-style-type: disc; margin-block: 0.75em; color: black; background-color: transparent; font-family: sans-serif;"><li style="font-family: sans-serif; margin-top: 0px; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Notice the difference: It uses Q(S', A') instead of max Q(S', best A').</span></span></span></li></ul></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Repeat, and the policy improves as Q-values get better.</span></span></span></li></ol></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Analogy</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Back to the maze—you update your map based on the path you're actually taking, including detours. It's more cautious and realistic, learning safer paths if your policy involves some randomness.</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Pros</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Safer in dangerous environments because it accounts for the policy's exploration (e.g., avoids cliffs if you're prone to slipping).</span></span></span></li><li style="font-family: sans-serif; margin-top: 0.5em; color: black; background-color: transparent;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-b88u0q r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Cons</span></span></span></span><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">: Might converge slower to the absolute best policy since it sticks to what it's doing.</span></span></span></li></ul><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-adyw6z r-135wba7 r-b88u0q" style="display: block; margin-top: 1.5em; margin-bottom: 0.5em; color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3 r-1x3r274" style="color: black; background-color: transparent; font-family: sans-serif;"><span class="css-1jxf684 r-bcqeeo r-1ttztb7 r-qvutc0 r-poiln3" style="color: black; background-color: transparent; font-family: sans-serif;">Key Differences</span></span></span></span><div class="css-175oi2r r-xoduu5 r-lltvgl r-1l7z4oj r-13qz1uu" style="color: black; background-color: transparent; font-family: sans-serif;">
 
--


</div></div><!--EndFragment-->
</body>
</html>






