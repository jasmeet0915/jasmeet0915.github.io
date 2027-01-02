---
title: "2026 Year Recap: The Uncharted Territories Arc Begins 🧭"
weight: 1
draft: false
description: "This blog is a recap of what happened in my life this year"
tags: ["blogs", "recap", "2026", "year", "career", "projects", "hobbies", "books", "art"]
series_order: 1
---

{{< lead >}}
As we start this new year, I have also succumbed to the urge of writing a "2026 Year Recap" blog because, *spoiler alert*, it was a freakin' wild ride 
{{< /lead >}}

To make sense of 2026, we have to start with a quick prologue of what happened in 2025.

## **Prologue:** Planning for Master's, Taking the GRE & Buying a PS5

I know, I know. "Buying a PS5" looks like an outlier above, but lemme explain

Back in mid 2025, I decided to leave my full time job as a Robotics Engineer after roughly 2 years so I could focus on preparing for the GRE in order to apply for international grad schools in Robotics.

For those of you who don't know, GRE is a competitive exam that tests your quantitative and verbal skills and is (now, was) needed by many of the elite universities. Going back to studying was absolutely not an easy decision. Especially after leaving a stable income and the onset of periodic flashbacks of JEE (another competitive exam in India). 

So, like Reinforcement Learning, I created a reward system for myself. I decided that if I score 320+ out of 340 in GRE, I would buy myself a PS5. Big brain move, huh?

Fast forward to September 2025 I took the exam and...drumroll please... I scored 313 out of 340 - so, no PS5 just yet :\

After some analysis, I quickly shifted my focus on training my brain for solving questions quickly and with high accuracy. Brain is also a muscle, right? So, like any other muscle, I started doing "quantitative training" 10-15 sets of 20 reps each, targeting 20 minutes per set every day.

With this, I made my second attempt in October 2025 and...drumroll again... I finally scored a 324/340 🎉 !! Now what's next? As you might have guessed, weeks of *Ghost of Tsushima*, *The Last of Us Series*, *The God of War Series*, *The Uncharted Series*, the *Spider-Man Series*, and so so much more. And don't worry, somewhere in between I did manage to send in all my Master's applications as well.

{{<figure src="ps5_edited.jpg" alt="Holding a PS5 controller in front of a monitor showing a game's start screen" caption="A photo commemorating the end of The Last of Us Part II for me. It remains, to this day, the best game for me :')">}}

## **Chapter 1:** Cafes, Contracts & Remote Robotics

This chapter covers all the way from November 2025 to the end of May 2026.

With the GRE done in October 2025 and the first semester not starting until August or September 2026, I had almost a year with nothing planned.

So, while I waited for the results of my applications, I decided I would start applying for full time contractual roles in robotics with a clear timeline and preferably fully remote. This is tough to find in robotics, but not impossible. Luckily, after some time, I was able to find what I was looking for with a Singapore-based startup. 

During my contract, I led the development of a ROS 2-based iDAS (Intelligent Driver Assistance System) for Material Handling Equipment in warehouses and also got a chance to work with ANYbotics (yes, The ANYbotics from Zurich) on migrating their whole robotics software stack from ROS 1 to ROS 2. And I was able to do all of that fully remote.

Now when I say fully remote, I do not mean a home office. I mean I worked from a cafe near my house. And it was awesome! The routine of going to a cafe casually in the morning, ordering a "Classic Cold Coffee", working on my Gazebo Simulations while also meeting other fellow remote workers was definitely the highlight.

{{<figure src="cafe_work_edited.jpg" alt="Laptop running a forklift simulation in Gazebo and RViz, with a cafe counter in the background" caption="My office for the day: A Macbook, Gazebo, RViz and a cafe counter within walking distance ☕">}}

## **Chapter 2:** Back to Open Source & My First 3D Printed Product (kind of)

This time period also allowed me to get back to the world of open source robotics.

I finally got back to contributing to Gazebo Simulator, a long time after my last contribution during GSoC 2023. This time, I built a system plugin for simulating LEDs, and it got [merged into Gazebo itself](https://github.com/gazebosim/gz-sim/pull/3353) 🎉 You can read all about it with a detailed guide on making system plugins, in this 2-part blog series starting with [Gazebo System Plugins for Beginners - Part 1](/blogs/beginner-gazebo-system-plugin-guide-1/).

{{<figure default=true src="/blogs/beginner-gazebo-system-plugin-guide-1/featured.gif" alt="Tom the cat dancing in Gazebo under a color-changing disco light" caption="Tom dancing under a disco light simulated with the LED plugin. Peak robotics research, obviously.">}}

Hyped by the Artemis mission launches by NASA, I also started (and still am) building [artemis_mission_simulator](https://github.com/jasmeet0915/artemis_mission_simulator) during this period. With this project, I am simulating the whole Artemis missions on the Moon using whatever actual data I can find from open NASA sources: elevations, planetary ephemerides, etc.

{{< alert "bullhorn" >}}
I'll be [giving a talk](https://fosdem.org/2027/schedule/event/fosdem-2027-11544-making-space-robotics-simulations-the-right-way/) on 31 Jan 2027 in the Robotics and Simulation devroom at FOSDEM, Belgium on "Making Space Robotics Simulations the Right Way". Do join in if you can! Would love to meet you!
{{< /alert >}}

{{<figure default=true src="artemis_lroc_vs_sim.gif" alt="Real lunar orbiter images of Shackleton crater next to the same view simulated in Gazebo" caption="Sneak peek to what I'll be showcasing in the talk. Shackleton crater in November 2011: real images from NASA's Lunar Reconnaissance Orbiter (left) vs my simulation in Gazebo (right)">}}

This year, I also got to something that I had been planning for a long time: launch my own 3D printed product. It was a very simple fidget toy + keychain combo shaped as a miniature DJ console which I designed as giveaway merch for my brother's DJ event.

During the event, everyone who received the merch was super impressed and that gave me the motivation to finally launch this as my first ever 3D printed product with an official [shop](/shop/dj-console-fidget-keychain/) page on my website. I advertised through an Instagram Reel which reached over 72k views (not completely organic though, had to boost) and received a lot of genuine enquiries but none of them worked out. Either the required quantity was just too much or too little. However, I did manage to sell 2 pieces...to an old friend from school who bought them for himself and his girlfriend. I count this as a win ¯\\\_(ツ)\_/¯

A very big shoutout to my friend from [Soled.objects](https://www.instagram.com/soled.objects/) who lent his Bambu Lab A1 for my prints because my old Ender 3 just isn't capable of it anymore. Sadly, I have stopped the production (for now ;)) but I still have some stock from the last batch remaining so if you are interested, hit me up.

And btw, I love open source so, the designs and the whole assembly tutorial are also open source over at my [Instructables](https://www.instructables.com/A-3D-Printed-Keychain-Fidget-Combo-for-DJ-Lovers/). You can also read the full story behind this project in my blog, [Making The Perfect 3D Printed Giveaway for my Brother's DJ Event](/blogs/dj-console-keychain-event/).

{{<figure src="/shop/dj-console-fidget-keychain/keychains-1.jpg" alt="Hand holding three miniature DJ console keychains in red, purple and yellow" caption="The mini DJ consoles. Yes, the discs actually spin!">}}

## **Chapter 3:** The Rejections, a Much Needed Trip & a Change of Course (pun intended)

Here comes the turning point of 2026. All this fun had to end some day, right? (only for a bit though in hindsight)

It started when I decided to leave my full time contract prematurely around May 2026, since I was somewhat confident that I would get selected in the universities I was hoping for. But the future had other plans, obviously.

I had already received rejections from 3 (my top choices) out of the 6 universities I applied to by that time. However, all my hopes were on the results of the Master's by Research course from NUS (another one of my top choices). Why was I so confident? Well, I was already in conversation with the professor of the lab that I applied to. But, it all came crashing down when I received a rejection even from NUS :|

Now I was at a crossroads: either I go with one of the 2 universities where I got selected (which frankly were not my top choices), or I completely ditch the idea of higher studies and get back to working full time. So, after a lot of thought, I decided to go on a long overdue trip with my cousins to Coorg in Southern India. You weren't expecting that, were you :p?

But, in my defence, this was a much needed trip for me. This was actually my first "actual trip" and break since 2021 and that is 5 FREAKIN' YEARS! So no regrets at all. This trip helped me clear my mind and allowed me to hit up my contacts from the robotics community in India to catch up in Bangalore.

{{<figure src="coorg_edited.jpg" alt="Orange sunset over misty forest hills in Coorg" caption="How could you not think clearly with this view I had from my balcony during my stay in Coorg">}}

Finally, after chatting a lot with different people from different industries and experience levels, I decided to ditch the idea of pursuing a Master's.

## **Chapter 4:** Back to Opportunity Hunting with my AI Agents

This was the most trouble some part. Finding the right opportunities. All the good opportunities I found in India sadly did not offer the compensation I was looking for. Rather than compromising, I decided I would start looking outside. But it was not easy. I decided to take the same pathway I have always taken before: instead of polishing how your profile looks, start doubling down on showcasing your skills with your projects. So thats what I did. I started doubling down on `artemis_mission_simulator`. However, this alone is not enough. You have to do cold outreach, especially if you want to tap into a community outside of your geographical region. And this is the part which troubled me the most. Cold outreach is like a rabbit hole. You can spend all day finding people to reach out to, curating the perfect emails for them, and not pay attention to the other part which matters even more: showcase your work!

So in order to exit this rabbit hole of cold outreach, I built *dhindora*: a cold outreach tool which uses AI agents in the background to find leads and PoCs online based on a profile and description that I provide and writes a curated emails for each of them. The tool ran as a cron job everyday on machine at 11:30 pm in the night so I would have a fixed number of outreach emails and profiles to review the next day. No more falling into a rabbit hole of outreach! Nice!

And it worked! I was able to reach out and connect with a lot of from robotics communities outside of India. And this is where I got in touch with Neura Robotics from Germany for the position of a Robotics Simulations Expert in their Foundations Model Team! After 3 rounds of interviews spanning a duration of 2 months, I finally got an offer in my hand that felt right. 

So I finally, I took the hard decision of changing countries and moving to Germany in September this year!

## **Chapter 5:** Entering Uncharted Territories: Hallo Germany, Humanoids & AI!

Finally, welcome to the present where I am navigating "The Uncharted Territories Arc" of my year. Firstly, I started my work as a Robotics Simulation Engineer in the Testing, Benchmarking and Evaluation team of foundation models at Neura Robotics on 1st of October and I am loving it!! Below is my favorite photo from the first few days at Neura with our own Humanoid, 4NE1 Gen3:

But what do I mean by "Uncharted Territories"? Is just about moving to a new completely new country? Well, that is a part of it, sure. But it doesn't end there. There are many levels to it.

First, yes, definitely moving to a completely new country is the biggest part of the uncertainties. This was my first time travelling outside of India. This is my first time living alone, away from my family, away from comfort. I don't know the language. I don't know how to cook. Basically the whole package of living alone. I have never done this before! And not knowing the language definitely does not make things easier :( Everything from understanding the paperwork for basically everything (that's how Germany does it) to grocery shopping has a learning curve. And to top it all off, I spent arguably the best part of the whole year aways from my home! I missed Diwali. I missed Christmas. I am missing New Year. I missed a major family event :\ 

Secondly, the work. Leaving the world of classic mobile robots (which is a very well researched are of robotics), I have suddenly landed at the frontier of robotics with AI & Founation Models. And this is a very very big paradigm shift for me. I have never worked on AI before. I mean, I have done some computer vision and image processing work but I have only went as far as object detection. But this world of VLAs. Man this is completely new. It took me several weeks even to make sense of the things that my fellow collegues were talking about!

To top it all of, this is my first time working in a company as big as Neura Robotics - in terms of scale and in terms of workforce. Before this, I have only worked in teams that were less than 10 in quantity and more or less focused on building one product. Neura is over 1500 employees focusing on a whole catalogue of products. And if you don't realise it yet, let me tell you. It is definitely not the same. This difference changes a lot.

But, all that said, all this is clearly very daunting but at the end of the day, I enjoy having so many new challenges at my hand. And I am absolutely loving it!

## **Side Quests:** The Much Needed Escapes

This year, luckily, I also had a chance to indulge myself into a lot side quests. And, even though I call them side quests, they are arguably one of the major highlights and I hope I can continue with them the next year as well. Here is a summary of all the side quests:

### Started **Calisthenics**: From 0 to a Full Backlever

Believe it or not, this year I started doing Calisthenics!

From roughly Arpil to July, I joined a Calisthenics Academy and started training on various calisthenics skills and in general push/pull strenght workouts with some mobility sessions in between. And this was awesome. This has been my most physically active year since, well, I started my college back in 2019. I am so glad, that I finally took this step.

Yes above is photo of me doing a full backlever. Even I cannot believe it. But yes. I unlocked a backlever, elbow lever, L Sit hold, partial planche position, 8 body weight pull ups and a multi second handstand hold. This is definitely not the end and next year I am coming for that Muscle Up. Letsss gooooooooo.

### Finally **Back to Drawing** with Alcohol.... Markers (gotcha :p)

This year I also got a lot of time to get back in touch with my favorite hobby: putting on headphones, forgetting the world, and just start drawing. It became my hobby to just pack all my stationary, go to a cafe, order a hazelnut iced latte and draw like there is no tomorrow. I finally got to put my 6 year old alcohol markers set to good use. Here are some of the best artworks that I made during all this time:

And don't worry, I am still following the same routine here. Only the cafe and the coffee is different :)

### Back to **Books** & Finding a **Book Club**

This is another side quest which very unexpectedly became a major part of my life in just a few weeks. All thanks to my brother who introduced me to the amazing folks at the Delhi NCR Book Club that met every weekend in our favorite cafe. I started attending, quite reluctant of the whole idea if I am being honest. But man, I loved it. The people, the discussions, the vibe and yes obviously the books. It became something to look forward to every week and frankly it had been a long time since I had something like this in my life.

With the help of the bookblub, I was able to read 4 books this year with a 5th one just nearing its end! Here is the list with one line description if anyone is interested:

 * Mindset: a non-fiction book that talks about what mindset is. Came in very handy during my GRE prep
 * World War Z: needs no introduction. But one thing for sure, no hate to the movie (I love the movie) but this book is its own thing. And it is amazing.
 * Full Moon Coffee House: a Japanese fiction about a cafe run by cats that finds you when you need it the most. If that doesn't intrigue you, then I don't know what will ¯\\\_(ツ)\_/¯
 * Upgrade: intriguied in genetics from the latest Spiderman movie, I read this fiction about a person getting genetically upgraded and getting caught in an interesting mess of family, morals, duties, etc.
 * Pompeii (current read): a fictional story around the real volcanic eruption event of Mount Vesuvius in Pompeii.

And I have lots in store for the next year's TBR which obviously I have brought here with myself to Germany. Going to a cafe every with a book in hand or artwork in mind has become something I look forward to every week now!


And this is it! This was a full dump/rant of everything that happened with me this year. And I am definitely looking forward to the next year, with a different even more challenging arc in anime of my life. Until next time!

He-man until next time gif here
