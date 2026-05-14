# Crafting

Recipe images are stored in the main repository under `images/recipes`.

## Crystal Frame

The Crystal Frame is the core crafting component used to make the Dissolver.

![Crystal Frame recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_crystal_frame_item.png)

| Slot | Ingredient |
| --- | --- |
| A | Amethyst Shard |
| D | Diamond |
| R | Redstone Dust |

```text
R A R
A D A
R A R
```

## Dissolver

The Dissolver recipe changes with the `difficulty` config option.

### Hard

![Hard Dissolver recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_dissolver_block_recipe_hard.png)

| Slot | Ingredient |
| --- | --- |
| C | Crystal Frame |
| N | Nether Star |

```text
C C C
C N C
C C C
```

### Normal

![Normal Dissolver recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_dissolver_block_recipe_normal.png)

| Slot | Ingredient |
| --- | --- |
| C | Crystal Frame |
| P | Phantom Membrane |

```text
C C C
C P C
C C C
```

### Easy

![Easy Dissolver recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_dissolver_block_recipe_easy.png)

| Slot | Ingredient |
| --- | --- |
| G | Glass Pane |
| R | Redstone Dust |

```text
G G G
G R G
G G G
```

## Condenser

The Condenser converts input items into EMC Orbs. A core can increase its EMC transfer rate.

![Condenser recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_condenser_block.png)

| Slot | Ingredient |
| --- | --- |
| A | Amethyst Shard |
| S | Smooth Stone |
| D | Dissolver |

```text
A S A
S D S
A S A
```

## Materializer

The Materializer converts stored EMC toward a selected output item. A core can increase its EMC transfer rate.

![Materializer recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_materializer_block.png)

| Slot | Ingredient |
| --- | --- |
| Q | Block of Quartz |
| D | Dissolver |

```text
Q Q Q
Q D Q
Q Q Q
```

## EMC Cores

EMC Cores upgrade the throughput of the Condenser and Materializer. Each tier is crafted from the previous tier.

| Core | Transfer Rate |
| --- | ---: |
| No core | 1 EMC/s |
| Copper EMC Core | 2 EMC/s |
| Iron EMC Core | 8 EMC/s |
| Gold EMC Core | 16 EMC/s |
| Emerald EMC Core | 128 EMC/s |
| Diamond EMC Core | 2,048 EMC/s |
| Netherite EMC Core | 262,144 EMC/s |

### Copper EMC Core

![Copper EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_copper_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| C | Copper Ingot |
| A | Amethyst Shard |
| R | Redstone Dust |
| S | Smooth Stone |

```text
C A C
R S R
C A C
```

### Iron EMC Core

![Iron EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_iron_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| I | Iron Ingot |
| A | Amethyst Shard |
| R | Redstone Dust |
| C | Copper EMC Core |

```text
I A I
R C R
I A I
```

### Gold EMC Core

![Gold EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_gold_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| G | Gold Ingot |
| A | Amethyst Shard |
| R | Redstone Dust |
| I | Iron EMC Core |

```text
G A G
R I R
G A G
```

### Emerald EMC Core

![Emerald EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_emerald_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| E | Emerald |
| A | Amethyst Shard |
| R | Redstone Dust |
| G | Gold EMC Core |

```text
E A E
R G R
E A E
```

### Diamond EMC Core

![Diamond EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_diamond_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| D | Diamond |
| A | Amethyst Shard |
| R | Redstone Dust |
| E | Emerald EMC Core |

```text
D A D
R E R
D A D
```

### Netherite EMC Core

![Netherite EMC Core recipe](https://raw.githubusercontent.com/Exohayvan/Dissolver-Enhanced/main/images/recipes/dissolver_enhanced_netherite_emc_core.png)

| Slot | Ingredient |
| --- | --- |
| N | Netherite Ingot |
| A | Amethyst Shard |
| R | Redstone Dust |
| D | Diamond EMC Core |

```text
N A N
R D R
N A N
```
