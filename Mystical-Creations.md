Welcome to the MysticalCreations wiki!

### **How can I create new seeds?**

_1.14.4_:
To create a new seed with Mystical Creations, you'll need to add your seed to the configuration file.
- Syntax: "name;tier;type;crop_texture;essence_texture;color"
  - 'name' should be lower case with underscores for spaces.
  - 'tier' should be 1, 2, 3, 4, 5 or 6.
  - 'type' should be RESOURCE or MOB.
  - 'crop_texture' should be [DUST](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/block/flower_dust.png), [INGOT](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/block/flower_ingot.png), [FACE](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/block/flower_face.png) or [ROCK](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/block/flower_rock.png).
  - 'essence_texture' should be [DIAMOND](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_diamond.png), [DUST](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_dust.png), [FLAME](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_flame.png), [GEM](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_gem.png), [INGOT](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_ingot.png), [QUARTZ](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_quartz.png), [ROCK](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_rock.png) or [TALL_GEM](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.14/src/main/resources/assets/mysticalagriculture/textures/item/essence_tall_gem.png).
  - 'color' the color of the seed as a hex value. http://htmlcolorcodes.com/

Example for Cake Seeds:
`"cake;3;RESOURCE;INGOT;ROCK;45230E"`

Result: https://imgur.com/a/nFFqKR7

Default config file:
`[mysticalcreations]
_comment = ["Check the wiki to learn how to create your seeds! https://github.com/Focamacho/MysticalCreations/wiki"]
seeds = ["cake;3;RESOURCE;INGOT;ROCK;45230E", "example;5;MOB;FACE;FLAME;FF0324"]`

Need help? Join our discord https://discord.gg/4UrmczG