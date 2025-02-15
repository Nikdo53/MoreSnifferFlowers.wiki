This page contains everything you might want to know when creating a modpack with our mod.

# Corruption
Affects what blocks get transformed to what when hit by a corrupted slime ball.

This feature is mostly data-driven (MSF plants are hardcoded), there are differences between versions as we use datamaps on 1.21+ 

## 1.21+
is inside the `data/moresnifferflowers/data_maps/block/corruptable.json`

All blocks/tags are within this single json, along with an exclusion list (blocks that won't affected)

This is how the default one looks like :


```json
{
  "remove": [
    "moresnifferflowers:corrupted_log",
    "moresnifferflowers:decayed_log",
    "moresnifferflowers:corrupted_wood",
    "moresnifferflowers:stripped_corrupted_log",
    "moresnifferflowers:stripped_corrupted_wood",
    "moresnifferflowers:corrupted_leaves",
    "moresnifferflowers:corrupted_leaves_bush"
  ],
  "values": {
    "#minecraft:leaves": {
      "value": [
        {
          "block": "minecraft:air",
          "weight": 100
        }
      ]
    },
    "#minecraft:logs": {
      "value": [
        {
          "block": "moresnifferflowers:decayed_log",
          "weight": 100
        }
      ]
    },
    "minecraft:deepslate": {
      "value": [
        {
          "block": "minecraft:blackstone",
          "weight": 100
        }
      ]
    },
    "minecraft:dirt": {
      "value": [
        {
          "block": "minecraft:coarse_dirt",
          "weight": 100
        }
      ]
    },
    "minecraft:grass_block": {
      "value": [
        {
          "block": "moresnifferflowers:corrupted_grass_block",
          "weight": 100
        }
      ]
    },
    "minecraft:stone": {
      "value": [
        {
          "block": "minecraft:netherrack",
          "weight": 100
        }
      ]
    }
  }
}

```

## 1.20.1
The individual files stored are inside `data/moresnifferflowers/recipes`

Exculusion list is hardcoded, but you can still use tags in the source

This is how the corruption_grass_block.json looks like

```json
{
  "type": "moresnifferflowers:corruption",
  "source": "minecraft:grass_block",
  "corrupted": [
    {
      "block": "moresnifferflowers:corrupted_grass_block",
      "weight": 15
    },
    {
      "block": "minecraft:coarse_dirt",
      "weight": 85
    }
  ]
}

```


