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
This chart yields interesting data. First, one thing we can all deduce is that the more complex a game is, the less popular it tends to be. Second. The largest cluster holds 329,767 voters with a complexity of 1. Thus, the less complex the game is, the more likely it is

--------------------------------------------------
Complexity vs Price Bubble Chart

The complexity column ranges from NULL to 5 (with decimals like 1.3, 4.5, etc).
We need to group them into whole-number bins (1–5), excluding the NULL value. I created a bin to acomplish that 
<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/b03ca0b3-97cf-49c0-9b38-dfe7b181f00f" />

Insight:
Higher complexity games (closer to 5) generally cost more, which is logical since they require more components, design, and are targeted at a niche audience. Meanwhile, casual games (Complexity 1–2) are cheaper and more popular



Complexity vs Price: Most Challenging & Costly Games (per Year)
<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/b63fc340-7f27-4f40-866c-b74cb9c38fdd" />
I added this visual, essentially it's the same as the previous but, with the Year as another dimension to consider

--------------------------------------------------
Voters Age

For this visual, I created a new measure called #Age groups
<img width="1880" height="853" alt="image" src="https://github.com/user-attachments/assets/b9467b80-ae1c-412e-a3d9-2780e88db766" />

Here we can see that the largest group to participate in this ranking was Pre-Teens (9 to 12 years ald)

--------------------------------------------------

Complexity vs. Playtime Category heatmap

For this last visual, let’s bin the Max time into categories 
<img width="1880" height="853" alt="image" src="https://github.com/user-attachments/assets/58051bb3-8f31-459b-92f1-9e7d15e09faa" />

This #Measure will bin the categories by the duration of the game

Then I'll be creating another bin for the complexity... I know, I know, I already have a bin for it, but this time, it will be a text bin

<img width="1880" height="853" alt="image" src="https://github.com/user-attachments/assets/fcec403e-fce1-460b-a492-55772bcbb26f" />


And that's it! 

This is the end result
<img width="1880" height="1074" alt="image" src="https://github.com/user-attachments/assets/1f37c6c5-5df8-4cd5-b342-40e5c985c156" />


Feel free to check it out in https://public.tableau.com/app/profile/alan.garcia2259/viz/Board_games_17564896179710/BoardGamesDashboard?publish=yes






