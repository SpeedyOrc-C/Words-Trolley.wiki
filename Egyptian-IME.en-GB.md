# How to use?

> Let’s assume we use “Manuel de Codage” here.

## Choose another transliteration scheme

Change it at “**Settings** > **Egyptian** > **Transliteration Scheme** > **When editing**”.

Of course, you can use Gardiner as long as you have a supported keyboard layout.

## Linear typing

Click on the text box that says “**Transliteration**”.

### Uni-literal

Type the corresponding transliteration, and its uni-literal symbol should appear. Press space to confirm.

e.g. If you want to type 𓄿, type `A` and then press space.

For 𓏲 and 𓏭, you should press `4` and `2` respectively.

### Bi-literal, tri-literal and logograms

Type their transliteration without pressing space in the middle, and they should appear as you type.

e.g. If you want to type 𓎟, type `nb` and then press the space.

Some symbols share the same sound, press their number at the left to choose the symbol you want.

e.g. If you type `mr`, you’ll get `1.𓌻 2.𓌸 3.𓌹 4.𓈘`. If 𓈘 is what you want, press `4`. Pressing space always selects the 1st one (𓌻).

### Common symbols & determinatives

These symbols can be typed by pressing their corresponding number, without pressing space afterwards.

| Number | Symbol |
| -----: | :----- |
|      1 | 𓏤      |
|      2 | 𓏭      |
|      3 | 𓏥      |
|      4 | 𓏲      |
|      5 | 𓂜      |
|      6 | 𓏛      |
|      7 | 𓏜      |
|      8 | 𓀭      |
|      9 | 𓁐      |
|      0 | 𓀀      |

### Gardiner’s Sign List

Press the button with letter **G** written on it to open Gardiner’s sign list, click on a sign in it to insert.

You can also type Gardiner code after a slash `/`.
e.g. 𓀀 can be typed with `/a1` or `/A1`.

## Stacking

### Create

Stack symbols vertically by pressing `=` or horizontally by pressing `-`. It starts by stacking the last two symbols to the left of the cursor. If you’re stacking 2 symbols, press once, stacking 3 symbols, press twice, and etc.

e.g. For the phrase “nb tAwy”, you can type `nb` `<space>` `tA` `<space>` `tA` `<space>` `==`

### Explode

Just press backspace to explode the stacked group to the left of the cursor. This won’t delete any symbols unless you press again.

## Ligature

Press `&` to make a ligature out of the 2 symbols to the left of the cursor. Not all ligatures are supported yet, if you created an illegal ligature, the text will show red. Please create an issue for ligatures you want.

## Cartouche

Type `)|` after you finished typing a name. Remember, you must horizontally join all symbols that you wish to be in the cartouche before you type `)|`.

# Other determinatives

We have another set of schemas for typing determinatives without a sound. You can trigger this schema by pressing a space first.

The aim of this method is to replace Gardiner’s list, associating each determinative to a word in **your language** as mnemonics. More schemas are coming soon, feel free to propose in an issue.

## Xiaohuan (小鹮)

Each determinative is assigned a similar Chinese character, and the Mandarin pronunciation’s initial of that character is used to index the determinatives.

- 𓂻 are two legs, leg in Chinese is 足, pronounced /zú/, so `Z` is assigned to it.
- 𓊛 is a boat, boat in Chinese is 舟, pronounced /zhōu/, but `V` is used, because in Xiaohe’s layout, initial “zh” uses key `V`.

# Crazy shortcuts

If you find you’re selecting the first candidate with space and then immediately press `-` or `=` to stack it, you can omit the space and directly press `-` or `=`.
