There are 2 ways to create a block: one is the easier but more limited way, and the other is the more technical but more customizable. These two ways are:
- using the Blockbench plugin
- and modifying the JSON directly.

## m3we Blockbench Plugin
The Blockbench plugin has been designed to be simple and understandable, without compromising anything. If you've used Blockbench before, this should be a piece of cake. 
To start with Blockbench, start by creating a new `Java Block/Item`. Then, click `File > Plugins...` to open up the plugin dialogue. You can either download the [m3we plugin](https://github.com/kyfex-uwu/m3we-plugin) or use it by the URL (https://cdn.jsdelivr.net/gh/kyfex-uwu/m3we-plugin@main/m3we-plugin.js). 

Once the plugin is loaded, there will be a new tab called Properties. In this tab, your can change a bunch of options about your block: if it's transparent, how long it takes to mine, how much light it gives off, etc.

To give your block visuals, simply create it in Blockbench like any normal model. To give your block collision, create a group and title it `collision`. Any block in that group will not be rendered and instead be part of the block's collision. (for now please do not rotate the collision blocks)

Once you're satisfied with your block, click `File > Export > Export m3we Block`. Once the .zip file has finished downloading, open it up. Read the README, it'll tell you where to put things.

And that's all you need to know to create your own m3we block! If you want to customize it more, read the next section:

## Modifying the JSON
The Blockbench plugin outputs a JSON file, among other things, and this JSON file specifies the properties of the block. To see all possible properties you can put on your block, [click here to view the template block.](https://github.com/kyfex-uwu/m3we/blob/master/testResources/template-block.json)

All of these properties can be customized to be whatever you want, but there are a couple limits:
- "material", "sounds", "mapColor" and "drops" must be a valid enum value (otherwise, it'll revert to the default specified in the template block file)
- If any property is set to a script function ("script:functioName") there must be a "script" property as well (this is not really forced, idk what happens if you dont have a script lol)
- Every blockstate in the "blockStates" property must have a "type" ("int", "boolean", or "enum") and additional properties:
  - "int": must have a "max", a "min", and a "default"
  - "boolean": must have a "default"
  - "enum": must have a "values", and the first value will be the default
<details>
  <summary>Enum Values</summary>
  <details>
    <summary>Materials</summary>
(Custom materials coming soon, but this isn't a priority; materials serve as block property "templates")

AIR

STRUCTURE_VOID

PORTAL

CARPET

PLANT

UNDERWATER_PLANT

REPLACEABLE_PLANT

NETHER_SHOOTS

REPLACEABLE_UNDERWATER_PLANT

WATER

BUBBLE_COLUMN

LAVA

SNOW_LAYER

FIRE

DECORATION

COBWEB

SCULK

REDSTONE_LAMP

ORGANIC_PRODUCT

SOIL

SOLID_ORGANIC

DENSE_ICE

AGGREGATE

SPONGE

SHULKER_BOX

WOOD

NETHER_WOOD

BAMBOO_SAPLING

BAMBOO

WOOL

TNT

LEAVES

GLASS

ICE

CACTUS

STONE

METAL

SNOW_BLOCK

REPAIR_STATION

BARRIER

PISTON

MOSS_BLOCK

GOURD

EGG

CAKE

AMETHYST

POWDER_SNOW

FROGSPAWN

FROGLIGHT
  </details>
  <details>
    <summary>Sounds</summary>
(Custom sounds coming soon)

WOOD

GRAVEL

GRASS

LILY_PAD

STONE

METAL

GLASS

WOOL

SAND

SNOW

POWDER_SNOW

LADDER

ANVIL

SLIME

HONEY

WET_GRASS

CORAL

BAMBOO

BAMBOO_SAPLING

SCAFFOLDING

SWEET_BERRY_BUSH

CROP

STEM

VINE

NETHER_WART

LANTERN

NETHER_STEM

NYLIUM

FUNGUS

ROOTS

SHROOMLIGHT

WEEPING_VINES

WEEPING_VINES_LOW_PITCH

SOUL_SAND

SOUL_SOIL

BASALT

WART_BLOCK

NETHERRACK

NETHER_BRICKS

NETHER_SPROUTS

NETHER_ORE

BONE

NETHERITE

ANCIENT_DEBRIS

LODESTONE

CHAIN

NETHER_GOLD_ORE

GILDED_BLACKSTONE

CANDLE

AMETHYST_BLOCK

AMETHYST_CLUSTER

SMALL_AMETHYST_BUD

MEDIUM_AMETHYST_BUD

LARGE_AMETHYST_BUD

TUFF

CALCITE

DRIPSTONE_BLOCK

POINTED_DRIPSTONE

COPPER

CAVE_VINES

SPORE_BLOSSOM

AZALEA

FLOWERING_AZALEA

MOSS_CARPET

MOSS_BLOCK

BIG_DRIPLEAF

SMALL_DRIPLEAF

ROOTED_DIRT

HANGING_ROOTS

AZALEA_LEAVES

SCULK_SENSOR

SCULK_CATALYST

SCULK

SCULK_VEIN

SCULK_SHRIEKER

GLOW_LICHEN

DEEPSLATE

DEEPSLATE_BRICKS

DEEPSLATE_TILES

POLISHED_DEEPSLATE

FROGLIGHT

FROGSPAWN

MANGROVE_ROOTS

MUDDY_MANGROVE_ROOTS

MUD

MUD_BRICKS

PACKED_MUD
  </details>
  <details>
    <summary>Map Colors</summary>
(Custom colors coming soon)

CLEAR

PALE_GREEN

PALE_YELLOW

WHITE_GRAY

BRIGHT_RED

PALE_PURPLE

IRON_GRAY

DARK_GREEN

WHITE

LIGHT_BLUE_GRAY

DIRT_BROWN

STONE_GRAY

WATER_BLUE

OAK_TAN

OFF_WHITE

ORANGE

MAGENTA

LIGHT_BLUE

YELLOW

LIME

PINK

GRAY

LIGHT_GRAY

CYAN

PURPLE

BLUE

BROWN

GREEN

RED

BLACK

GOLD

DIAMOND_BLUE

LAPIS_BLUE

EMERALD_GREEN

SPRUCE_BROWN

DARK_RED

TERRACOTTA_WHITE

TERRACOTTA_ORANGE

TERRACOTTA_MAGENTA

TERRACOTTA_LIGHT_BLUE

TERRACOTTA_YELLOW

TERRACOTTA_LIME

TERRACOTTA_PINK

TERRACOTTA_GRAY

TERRACOTTA_LIGHT_GRAY

TERRACOTTA_CYAN

TERRACOTTA_PURPLE

TERRACOTTA_BLUE

TERRACOTTA_BROWN

TERRACOTTA_GREEN

TERRACOTTA_RED

TERRACOTTA_BLACK

DULL_RED

DULL_PINK

DARK_CRIMSON

TEAL

DARK_AQUA

DARK_DULL_PINK

BRIGHT_TEAL

DEEPSLATE_GRAY

RAW_IRON_PINK

LICHEN_GREEN
  </details>
  <details>
    <summary>Drops</summary>
(Custom drops coming soon)

EMPTY

SPAWN_BONUS_CHEST

END_CITY_TREASURE_CHEST

SIMPLE_DUNGEON_CHEST

VILLAGE_WEAPONSMITH_CHEST

VILLAGE_TOOLSMITH_CHEST

VILLAGE_ARMORER_CHEST

VILLAGE_CARTOGRAPHER_CHEST

VILLAGE_MASON_CHEST

VILLAGE_SHEPARD_CHEST

VILLAGE_BUTCHER_CHEST

VILLAGE_FLETCHER_CHEST

VILLAGE_FISHER_CHEST

VILLAGE_TANNERY_CHEST

VILLAGE_TEMPLE_CHEST

VILLAGE_DESERT_HOUSE_CHEST

VILLAGE_PLAINS_CHEST

VILLAGE_TAIGA_HOUSE_CHEST

VILLAGE_SNOWY_HOUSE_CHEST

VILLAGE_SAVANNA_HOUSE_CHEST

ABANDONED_MINESHAFT_CHEST

NETHER_BRIDGE_CHEST

STRONGHOLD_LIBRARY_CHEST

STRONGHOLD_CROSSING_CHEST

STRONGHOLD_CORRIDOR_CHEST

DESERT_PYRAMID_CHEST

JUNGLE_TEMPLE_CHEST

JUNGLE_TEMPLE_DISPENSER_CHEST

IGLOO_CHEST_CHEST

WOODLAND_MANSION_CHEST

UNDERWATER_RUIN_SMALL_CHEST

UNDERWATER_RUIN_BIG_CHEST

BURIED_TREASURE_CHEST

SHIPWRECK_MAP_CHEST

SHIPWRECK_SUPPLY_CHEST

SHIPWRECK_TREASURE_CHEST

PILLAGER_OUTPOST_CHEST

BASTION_TREASURE_CHEST

BASTION_OTHER_CHEST

BASTION_BRIDGE_CHEST

BASTION_HOGLIN_STABLE_CHEST

ANCIENT_CITY_CHEST

ANCIENT_CITY_ICE_BOX_CHEST

RUINED_PORTAL_CHEST

WHITE_SHEEP_ENTITY

ORANGE_SHEEP_ENTITY

MAGENTA_SHEEP_ENTITY

LIGHT_BLUE_SHEEP_ENTITY

YELLOW_SHEEP_ENTITY

LIME_SHEEP_ENTITY

PINK_SHEEP_ENTITY

GRAY_SHEEP_ENTITY

LIGHT_GRAY_SHEEP_ENTITY

CYAN_SHEEP_ENTITY

PURPLE_SHEEP_ENTITY

BLUE_SHEEP_ENTITY

BROWN_SHEEP_ENTITY

GREEN_SHEEP_ENTITY

RED_SHEEP_ENTITY

BLACK_SHEEP_ENTITY

FISHING_GAMEPLAY

FISHING_JUNK_GAMEPLAY

FISHING_TREASURE_GAMEPLAY

FISHING_FISH_GAMEPLAY

CAT_MORNING_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_ARMORER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_BUTCHER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_CARTOGRAPHER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_CLERIC_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_FARMER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_FISHERMAN_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_FLETCHER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_LEATHERWORKER_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_LIBRARIAN_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_MASON_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_SHEPHERD_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_TOOLSMITH_GIFT_GAMEPLAY

HERO_OF_THE_VILLAGE_WEAPONSMITH_GIFT_GAMEPLAY

PIGLIN_BARTERING_GAMEPLAY
  </details>
</details>

Once you've edited the JSON to your liking, make sure to add some resource files as well; they work just like a resource pack, but they go in the `config/m3we/resources` folder instead. Make sure to add an item file as well, the template for that can be found [here.](https://github.com/kyfex-uwu/m3we/blob/master/testResources/template-item.json) And you're all set!