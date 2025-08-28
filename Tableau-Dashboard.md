Top 10 Games by Weighted Rating
* Let's start Weighted Score for the Geek rating and the Avg rating. Please note how 123,256 voters for Catan are not representative of 7403 voters for Rivals for Catan, and they still manage to be around 7 in rating
<img width="682" height="150" alt="image" src="https://github.com/user-attachments/assets/fa1f84f4-1001-4b3e-b824-0c8cc3177f6f" />

* Now I'll create a Weighted formula to help us with that issue
<img width="940" height="756" alt="image" src="https://github.com/user-attachments/assets/fc4d432c-47cd-428a-8805-5597a7478d86" />

As a good practice, I like to call my measures with a distinctive "#" so that I can access them easily 

I'm also adding an INDEX in the filter to make the TOP 10
<img width="1022" height="755" alt="image" src="https://github.com/user-attachments/assets/dba46f52-2919-44ce-8a93-17ccb91aca87" />

--------------------------------------------------
Complexity vs Popularity Analysis
<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/f3417fa9-ec98-40f2-8906-ea99913b7913" />
This chart yields interesting data. First, one thing we can all deduce is that the more complex the game is, the less popular it is. Second. The largest cluster holds 329,767 voters with a complexity of 1. Thus, the less complex the game is, the more likeble is

--------------------------------------------------
Complexity vs Price Bubble Chart

The complexity column ranges from NULL to 5 (with decimals like 1.3, 4.5, etc).
We need to group them into whole number bins (1–5), excluding NULL. I created a bin to acomplish that 
<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/b03ca0b3-97cf-49c0-9b38-dfe7b181f00f" />

Insight:
Higher complexity games (closer to 5) generally cost more, which is logical since they require more components, design, and are targeted at a niche audience. Meanwhile, casual games (Complexity 1–2) are cheaper and more popular



--------------------------------------------------







