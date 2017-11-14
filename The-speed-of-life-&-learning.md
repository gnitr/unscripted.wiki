## Initial reflections about time in Unscripted (14 Nov 2017)

**How is time managed and shared among bots?**

We could either use a round-based system to keep everything fair among all the remotely controlled bots. A bot can do at most one thing within a round. But we don't want a laggard to slow the population down. Another approach is to use rounds with fixed-duration and if a bot is too slow it loses its chance to act during a round but can act in the next round.

If we do that, then **which duration should we chose for a round?**

Another option is to have no round at all. Any bot can act any time. With the risk of request flooding from very fast bots. Then perhaps we could impose a limit.

At the moment (Nov 2017) we don't have fixed-duration round, the system let bots acts any time, as often as they like.

*How long should a bot's life be* (assuming they don't die prematurely due to an accident or careless behavior)?

We could fix a general duration, e.g. l real days. **But what is a day? What is a time unit or a time step in Unscripted?**

We decided to go for another approach where a bot dies after N actions. Which makes things more fair for all bots. Faster bots have a shorter life but all in all they can achieve as many things. You can compare that with say the difference between the fast reaction of a fly and slow pace but long life of a turtle. This approach was chosen to avoid making hard decisions about time units but it creates issues for example an 'eternal' bot that acts only every 100 years or cheat by hybernating and 'waking up' only during eras where the world is more welcoming and rich. So we'll need to revisit that choice.

**How long is an action?**

We can't completely avoid the definition of a time step. Bots can perform discrete actions in the world. Some actions will be longer than others. Currently we have a 'walk' and 'drink' action. Walk moves the bot forward in a straight line by 0.8 meter which is approximately the average size of a man's step. A time step is thus ~0.6s  (assuming average speed of 5km/h) compared to real life. Although the focus of Unscripted is not on low level physical details or hyper-realism, one of its key principles is to place the bots in similar conditions as humans so we can read and compare the evolution of their behavior more intuitively.

Some actions in the future could take longer. For instance if a bot chops a tree. So should we **slit actions into smaller pieces** that match our 0.6s time step? A simple approach would be to give a completion duration to each action, if much more than ~0.6s then it will be like a progress bar: the first action starts the progress and they can cancel at any time. If they cancel and restart, it will be from 0. Or we could save the progress in the state of the object (e.g. tree.chopped = 0.4 for 40% chopped) which would be more realistic and allow more interesting scenarios (chop a bit every day, or multiple bots chopping the same tree to finish faster).

