## Getting Started

### World Guard Setup
It is _highly_ recommended to have [World Guard](https://dev.bukkit.org/projects/worldguard) installed on your server. If you do not have it installed, please continue to [First Steps](https://github.com/ABravePanda/MCMinesPublic/wiki/Getting-Started#first-steps). 

Begin by accessing the region wand, from [World Edit](https://dev.bukkit.org/projects/worldedit) by typing ``//wand`` To make it so players can't break through the walls of your mine, you will want to select the "container" of your mine. This is the exterior of your mine that will be holding all the blocks. _See Figure 1_

_Figure 1 - Container of Mine_

![Container of Mine](https://i.imgur.com/Mb3Cnpd.jpeg)

Once your region is selected, you will want to define it as such, ``/region define [mine_name]_exterior`` _(e.g. "A_exterior")_ This creates a region around our mine that is protected from players being able to break your mine & mine container. Next, select the interior of the container, where the blocks would go, using the same wand. Once your region is selected, you will want to define it as such, ``/region define [min ename]`` _(e.g. "A")_ This creates a region in our mind, that we can allow players to interact with. To allow players to break blocks inside our mine, we first need to add the correct flag using ``/region flag [mine name] block-break allow``. This flag allows the player to be able to break blocks in our mine. Finally, give the player the required permission to interact with the mine ``mcmine.interact.[mine name]`` _(e.g. "mcmine.interact.A")_. You now have your basic mine setup!

### First Steps

To begin creating your mine, make sure your main hand is empty. Start with the command ``/mine create [mine name]`` _(e.g. "/mine create A")_. Mine names **must not** contain any spaces. Once this command has been executed, you will receive an item in your hand called the "Mine Creation Tool". Begin by left clicking on the first corner of where your mine will be (inclusive). Then, right click on the other corner of where your mine will be (inclusive). While holding shift, left click on the block you want the players to warp to. Finally, while holding shift, right click and you will exit creation mode. If you get an error, you must have done something wrong.

### Adding Blocks

When your mine first starts out, it will be with 100% stone blocks. To change this, you will first want to remove all the stone using the command ``/mine remove [mine name] STONE``. Once your stone is removed, you can add any block in the game to your mine using this command ``/mine add [mine name] [material] [chance]`` _(e.g. "/mine add A DIAMOND_ORE 10.50")_. Chances can be any number from 0 to near infinity, and with a few decimal places of precision. All block chances do not need to total to 100%, but they are weighted, so the higher the chance, the higher the block count of that type will be.

### Editing Mine's Options

Each mine comes with some default options that you may want changed. To do this, the base command ``/mine option [mine name] [option] [value]`` must be used. For example, say we want the mine to reset every hour. This is an option that comes with each mine. To enable this option we first must use the following command ``/mine option [mine name] Reset-Timer true``. This enables the mine reset timer option. Now we can edit the frequency of the resets by using the command ``/mine option [mine name] Reset-Delay 00:00:01:00:00``. Lets break this one down. The first set of zeros is the weekly frequency, or how many weeks to wait for each reset. The next set of zeros is the daily frequency, or how many days to wait for each reset, the same rules apply to the next "01" as hours, then minutes, and then seconds. These numbers can be set to anything. With this being set, the mine will now reset every hour. Each option available to you is listed in the tab-completer. _See Figure 2_ Each value for each option is also previewed in the tab-completer.

_Figure 2 - Tab Completer_

![Figure 2 - Tab Completer](https://i.imgur.com/g7HM1bM.png)

If we wanted the mine to reset when 75% of the mine has been mined, when can enable this option by using the command ``/mine option [mine name] Reset-When-%-Empty 75``, or, if you only want a timed reset, you can just disable this feature by doing the command ``/mine option [mine name] Reset-When-%-Empty 0``.

Each mine also supports "children" or "submines". To attach a child mine to your mine, you will need to execute the command ``/mine option [mine name] child [child mine name]``. This will then set that mine as a child. A child mine simply resets when the parent mine resets.

### Adding Holograms

If you are using [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays), you will have access to using holograms. We first need to enable them using commands. ``/mine option [mine name] holograms-enabled true``. This enables the hologram option. Next we can add our first hologram. We can create a hologram using the command ``/mine hologram [mine name] [hologram name]``. Hologram names **must not** contain spaces. This will create an empty hologram at our location. Don't worry too much about the location now, as we can change that later! Now, lets add a line to our hologram using ``/mine hologram [mine name] addline [hologram name] [line]``. The value of [line] can be anything you would like. It even can contain some placeholders! See [Using Hologram Placeholders](https://github.com/ABravePanda/MCMinesPublic/wiki/Getting-Started#using-hologram-placeholders) to use those. If for whatever reason you want to edit the line you just made, use the command ``/mine hologram [mine name] setline [hologram name] [line#] [line]``. The line numbers start at 0 and go from the top down. To remove a line from your hologram, we actually just use the same command, but in a different way. ``/mine hologram [mine name] setline [hologram name] [line#] null``. Using the "null" keyword acts as a delete button. Finally to delete a hologram, just use the command ``/mine holograms [mine name] delete [hologram name]``. 

### Hologram Placeholders

This is a little bit of a tricky area, so try to stay with me. For each hologram, you can add as my placeholders as you want. Unlike other placeholders, each hologram placeholder is unique and has its mine name attached to it. 

Here are the list of placeholders

_General_

* {mine_name} - Mine's name

_Specific_

Replace ``MINENAME`` with the name of your mine (case-sensitive) You can also use ``{mine_name}`` as a nested placeholder ``(e.g. "{block_count_{mine_name}}")``

* {block_count_MINENAME} - Total blocks, when full, in mine
* {holo_name_MINENAME} - Name of mine
* {last_reset_MINENAME} - The date of the mines last reset
* {mine_percent_empty_MINENAME} - The percent of the mine that has been mined
* {next_reset_date_MINENAME} - The date of the next reset
* {next_reset_time_MINENAME} - The next reset date broken down into its components (x Weeks x Days x Hours x Minutes x Seconds)
* {blocks_mined_MINENAME} - The amount of blocks that have been mined
* {blocks_left_MINENAME} - The amount of blocks that have yet to be mined
* {progress_bar_MINENAME} - A progress bar made up of 25 points, each representing ~ 4% _See Figure 3_.

_Figure 3 - Progress Bar_

![Figure 3 - Progress Bar](https://i.imgur.com/PGb2zNF.png)

Each placeholder will update roughly every second. 
