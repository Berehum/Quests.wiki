***

### 🔨 ***This page is under construction***

Refer to the following pages instead:
* [Creating A Quest Or Category](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category)
* [Task Configuration Layout](https://github.com/LMBishop/Quests/wiki/Task-Configuration-Layout)
* [Global Configurations](https://github.com/LMBishop/Quests/wiki/Global-Configurations)
* [Storage Providers](https://github.com/LMBishop/Quests/wiki/Storage-Providers)
* [Configuration Problems](https://github.com/LMBishop/Quests/wiki/Configuration-Problems)

These are also listed on the sidebar.

***

Welcome to the Quests Wiki!

# FAQs

**Q. What task types are there?**

See [here](https://github.com/LMBishop/Quests/wiki/Task-Types). Follow the links there to see how to format them.

**Q. Can I use this plugin on a BungeeCord network/use MySQL?**

Yes, refer to [this page](https://github.com/LMBishop/Quests/wiki/Storage-Providers).

**Q. Players are able to place blocks then break them to advance tasks! How do I stop this?**

Take a look at the [blockbreakcertain task configuration](https://github.com/LMBishop/Quests/wiki/Task-Configuration-Layout#blockbreakcertain). You can enable CoreProtect functionality to detect if a player has placed a block, or enable the `reverse-if-broken` flag which will subtract from task progress if a block is placed.

**Q. How do I limit a quest to a certain world?**

Most task types support world restrictions. Take a look at the [task configuration](https://github.com/LMBishop/Quests/wiki/Task-Configuration-Layout) to see if your task does.

**Q. How do I organise quests in the GUI?**

Quests can have a `sort-order`, which organises them within the GUI. You can see it [here](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#sort-order-optionssort-order).

If you want to add custom elements to a quest GUI, you can refer to [this page](https://github.com/LMBishop/Quests/wiki/Custom-GUI-Items).

**Q. How to I only let specific players do specific quests?**

Specific quests can have permissions enabled for them. Take a look at [this page](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#permission-required-optionspermission-required). Alternatively, entire categories can have permissions enabled.

**Q. Does this plugin support PlaceholderAPI?**

Yes: https://github.com/LMBishop/Quests/wiki/PlaceholderAPI

**Q. How do I get quest progress on a scoreboard?**

I have written a guide for this, which you can see [here](https://github.com/LMBishop/Quests/wiki/Quest-Progress-in-Scoreboard).

**Q. My players cannot start quests because it says they have reached the limit, however they have not! How do I fix this?**

This problem occurs when you delete a quest on an active server and there are players who were midway through completing it. You can clean players quest progress files by running `/q a moddata clean`, however you should back them up first in case anything goes wrong.

**Q. I found a bug or have a feature request! Where do I report it?**

Great! Go [here](https://github.com/LMBishop/Quests/issues) to report bugs or create feature requests. Please avoid using Spigot's discussion pages or Discord for requests as I will most likely forget about it!

**Q. I have a sizeable portion of money and I feel the need to donate it to you, where do I go?**

That's nice of you, but I do not accept donations. Consider donating some of [your time](https://github.com/LMBishop/Quests/pulls) instead?