So you want to make a new floating text in your plugin using WFT's API.

Firstly we are going to go through the arguments of the register method so you understand exactly how the plugin uses the data you defign.

```php
WFT::getInstance()->getTextManager()->registerText(
   string $identifier,
   string $text,
   Position $position,
   bool $spawnToAll = true,
   bool $saveText = true // The last argument of the function is 'save to disk' so we defign this as true
);
```

`$identifier`: This is used by the plugin to uniquely identify the text you are going to create, make sure that this is different to all the other texts created on your server, otherwise it will incorrectly overwrite other texts, leaving them un-identifyable to the plugin, resulting in weird behaviour.

`$text`: This is the actual content displayed by the floating text, you CAN use `#` to create a new subtext, and use tags in this inital text.

`$position`: This argument is a pocketmine\world\Position object, and is defined `new Position(float $x, float $y, float $z, pocketmine\world\World $world)`.

`$spawnToAll`: This is a boolean value that tells the plugin whether you want the plugin to show the text to all players when it is created, iliminating the use of a seperate display method when you create the text, if you want the text to be hidden and only showed to the players that you want, when spesified, set this to false, leaving it, or setting it to true, will by default show it to all the players.

`$saveText`: This tells WFT if you want to save the text to disk to be re-loaded next time the plugin loads, set this to false, and you will have to re-defign the text every server enable.

# Creating a text

There are 2 options open to you when creating a text, saved and unsaved texts.

## Saved texts
Saved texts are the texts that are saved to WFT, these text will be re-spawned and handled by WFT all the time, so you only need to call the creation function once, much like the plugin does when you create a new text using the command.

A potentual use case for this would be in a SkyBlock plugin, where when a new island is created for player X, it also spawns a new floating text on the island with the players stats for example. You would only want to do this once as if you created and saved it every time, then the text would already exist.

You create a floating text in the code below that we save to disk.

```php
WFT::getInstance()->getTextManager()->registerText(
   $identifier,
   $text,
   $position,
   true,
   true // The last argument of the function is 'save to disk' so we defign this as true
);
```

## Unsaved texts
Unsaved texts are similar to saved texts, but they have temporary behaviour. They are not saved to disk, so the plugin cannot re-load them on server restart, therefor are temporary.

However a potentual use case would be for something like a leaderboard, where your external plugin would register the text onEnable and would update the text through-out the servers enabled time, then when the server gets disabled, they are cleared in gargage collection.

You would create a floating text like this in the code below
```php
WFT::getInstance()->getTextManager()->registerText(
   $identifier,
   $text,
   $position,
   true,
   false // The last argument of the function is 'save to disk' so we defign this as false
);
```