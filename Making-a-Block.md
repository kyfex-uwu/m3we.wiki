There are 2 ways to create a block: one is the easier but more limited way, and the other is the more technical but more customizable. These two ways are:
- using the Blockbench plugin
- and modifying the JSON directly.

## m3we Blockbench Plugin
The Blockbench plugin has been designed to be simple and understandable, without compromising anything. If you've used Blockbench before, this should be a piece of cake. 
To start with Blockbench, start by creating a new `Java Block/Item`. Then, click `File > Plugins...` to open up the plugin dialogue. You can either download the \[m3we plugin](url) or use it by the URL ( url ). 

Once the plugin is loaded, there will be a new tab called Properties. In this tab, your can change a bunch of options about your block: if it's transparent, how long it takes to mine, how much light it gives off, etc.

To give your block visuals, simply create it in Blockbench like any normal model. To give your block collision, create a group and title it `collision`. Any block in that group will not be rendered and instead be part of the block's collision. (for now please do not rotate the collision blocks)

Once you're satisfied with your block, click `File > Export > Export m3we Block`. Once the .zip file has finished downloading, open it up. Read the README, it'll tell you where to put things.

And that's all you need to know to create your own m3we block! If you want to customize it more, read the next section:

## Modifying the JSON
i am so sleepy gn