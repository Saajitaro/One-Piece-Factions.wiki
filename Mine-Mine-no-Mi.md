## Introduction  
This page will cover aspects of the **Mine Mine no Mi** mod and **One Piece Factions** server in some detail. For **Devil Fruit** abilities/information specifically, see ()[].  
General format:  

```
FEATURE  
> Basic description

Details

[ SERVER ]  
Specific details for OPF server and how we've configured this feature in config
```

## Doriki
> **Doriki is gained from killing mobs and players.**

The amount of Doriki reward per kill depends on the mob or player killed. Whether you actually get that Doriki reward depends on your overall Doriki level.

**Killing mobs**: If ```Doriki reward >= (Your Doriki)/100```, then you will gain the full Doriki reward. If instead ```Doriki reward < (Your Doriki)/100```, then you get 1 Doriki.  
```
EXAMPLES
If your Doriki is 500 and a mob gives 6 Doriki, you get 6 Doriki because 500/100 = 5 and 6 > 5.
If your Doriki is 500 and a mob gives 4 Doriki, you get 1 Doriki because 500/100 = 5 and 4 < 5.
```
  
**Killing players**: If ```(Killed player's Doriki) >= (Your Doriki) * 0.75```, then you get 25% of their Doriki as reward.  
```
EXAMPLES
If your Doriki is 4000, and theirs is 3500, you get 875 as reward. Because 75% of 4000 is 3000, 3500 > 3000, and 25% of 3500 is 875.
If your Doriki is 4000, and theirs is 2000, you get 0. Because 2000 < 3000 (75% of 4000).
```

**Doriki rewards for non-MMnM mobs**:  
```(Attack damage + Max HP)/4```

**Doriki rewards for MMnM mobs**:  
Grunt: 10  
Sniper: 15  
Brute: 15  
Captain: 20  
These rewards can be increased by 0 - 12 Doriki based on the mob's "threat" which is calculated based on their AI. See ()[] for more info.

***

[ **SERVER** ]  

Strictly for farming Doriki, we recommend you find a mob spawner and continuously kill the mobs to build your Doriki consistently. Alternatively, you can build your Doriki by killing mobs normally on the surface until 3000/4000 Doriki, and then find a mob spawner because, after that Doriki level, most mobs only give 1 Doriki.

Mob spawners tend to spawn ~500 mobs per hour, so you can expect to reach max Doriki in around 12/14 hours of consistent farming after 3000/4000 Doriki.

Aside from mobs, the highest Doriki rewards can be obtained by killing players who have at least 75% of your Doriki.

Config:
```
[General]
    "Mob Rewards" = true
    "Doriki Reward Multiplier" = 0.8
    "Minimum Doriki per Kill" = true
    "Doriki Limit" = 10000
    [General."Stats to Keep"]
        "Keep Doriki" = true
        "Percentage of Doriki kept after death" = 70
```