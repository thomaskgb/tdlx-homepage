---
title: "What's for dinner? An app in one very long day"
date: 2027-01-01T18:00:00+01:00
draft: false
---

There is one question that comes back every single day, no matter how well you answered it yesterday: what's for dinner?

In December I started a chat with Claude to do something about it. The result was one web page for two people, my partner and me, that looked like a red fridge: every planned dinner is a restaurant ticket on a steel rail, held up by a magnet of its main ingredient. You pick a dish, the ticket goes up, the groceries go on a list.

That could have been the end of it. Then came New Year's Day.

![The planning page: a red fridge with five dinner tickets on a steel rail, each with a magnet, a cooking time and the number of groceries still to buy](/images/dinner-planning.png)

## One day later

At half past ten in the morning the page moved out of the chat and into its own repository. A little before one it had its own server, at dinner.tdlx.nl. By half past one I was signed in on my iPhone, with an app from TestFlight. By six there were more than two hundred commits, and dinner planning had become a bit more serious than I had intended.

What it can do now:

- **Plan together.** You send an invitation link, and the other person joins your home.
- **Shop for what is missing.** Pick a dish, tick what is already in the house, and only the rest goes on the list.
- **Cook from it.** One step at a time, in large letters, with timers you start by tapping the time in the recipe.
- **Take in new recipes.** On the web page you paste a link to a recipe, and it fills in a draft for you to check.

![Two phone screens: dinner tickets hanging two next to each other, and the question "What do you already have?" with a list of ingredients to tick](/images/dinner-phone.jpg)

## The kitchen brigade

I did not write this code. I was the product director, which is a nice way of saying that I had opinions and sent screenshots.

The work was done by a small team of Claude sessions. A coordinator hands out the tasks, a web engineer looks after the page, and a tester checks what the others deliver and is not allowed to fix anything. Around them, other sessions each get one task, finish it and close. They send each other mail all day, with subject lines like "GO", "NO-GO" and, once, "STOP".

## The button that hid

That STOP came from the tester. On my phone, the "Start cooking" button was hiding behind the browser's own bar. A fix was ready and the tester had already approved it. Then it built a tiny browser of its own to copy my screenshot, saw that the fix would make things worse, withdrew its own approval and stopped the deploy.

The next fix did go live, and left a big empty space at the bottom of my screen. So one session started measuring my screenshot. The button was 54 points high in the code and about 41 in the picture. My browser was showing the page at 75%. Everything was a quarter smaller than designed, and our clever fix had taken that for hidden bars.

The solution was to throw the clever fix away.

## The phone that said no

The timers had a mystery of their own. In the iPhone simulator they refused to ring. Part of that was a real bug, now fixed. For the rest, a session built an empty app that did nothing except ask for permission to set an alarm. Denied, immediately, without even showing the question. The simulator simply refuses every alarm, so only a real phone in a real kitchen can settle that one.

![The cooking view with a test recipe: fry the onion 5 seconds, then rest 6 to 9 seconds, with three timers below it, one of which says "Time is up"](/images/dinner-test-stew.png)

*Test stew. Fry the onion for five seconds. Please do not cook this.*

## What I learned

- Let the tester say no. The most useful mail of the day was the one that stopped us.
- Measure the screenshot before you fix the code. And check your zoom.
- Building got fast, deciding did not. Two tickets next to each other or three? That one still needed me.

## What's next

I want every kind of dish to have its own drawing, so a soup looks like a soup and a pasta like a pasta. And I would like to keep a photo of what we really cooked, next to the score we gave it.

Shortly after six the tester hit its usage limit and stopped. Fair enough. It was dinner time anyway.
