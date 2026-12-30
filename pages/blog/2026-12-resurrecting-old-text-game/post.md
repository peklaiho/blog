---
title: "Resurrecting an old Text Game"
date: "2026-12-30"
tags: [games]
---

![Braminar screenshot](braminar.png)

*Braminar* is a classic text adventure game from the DOS era that I used to play as a child. The manual that accompanies the game calls the genre "boolean interactive fiction". Most of the gameplay consists of simple yes/no choices. The fantasy themed game contains the usual elements such as swords and magic with strange humor of the original author sprinkled in. The original game can still be [downloaded from internet](https://www.myabandonware.com/game/braminar-2g3) and played with [DOSBox](https://www.dosbox.com/).

I wanted to create a mostly-faithful remake of the classic that runs natively on Linux. However the original source code appears to have been lost in time. With LLM help I was able to recreate an open-source version of the game. The source code of the remake is POSIX C with no dependencies to external libraries. It should compile and run on all POSIX compliant operating systems such as Linux and BSD.

Here is the [GitHub repo](https://github.com/peklaiho/braminar) for the project. Go ahead and give it a try!

I will finish this rather short post with a quote from the original author:

> The program was made purely in the spirit of fun.  I ask for no fee, and if it makes you smile just once, it's done it's job.
