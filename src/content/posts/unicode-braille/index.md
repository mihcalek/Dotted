---
title: "Unicode braille from image"
description: "Creating simple C program to turn PNGs into unicode braille characters."
category: "PROJECT"
datePublished: 2026-07-12
---

```
 _._     _,-'""`-._
(,-.`._,'(       |\`-/|
    `-.-' \ )-`( , o o)
          `-    \`_`"'-
```
## Context
In first year of computer science studies I had classes called "Basics of programming 1" where we would learn programming by writing various, small programs in C. One lesson that especially stuck with me was when we were tasked to modify an image using code. It wasn't anything fancy. We needed to write a program to operate on a static array of pixels and a prepared website handled the formalities of working on an image. We were tasked to flip the image or mirror the left side to the right one. This was my favourite lesson of the class.

Some time later, I found an ASCII art of a cat and I wanted to edit it. I stumped upon a set of characters called [8-dot Braille Patterns](https://en.wikipedia.org/wiki/Braille_Patterns). It's a set of 256 unicode characters for displaying braille in text. Seeing the dots reminded me of pixels and the image programming classes. Naturally, this gave me an idea to turn an image into a set of braille characters and display them in a form of a text.

## PNG-to-Braille written in C
Inspired by classes and with a new idea I've decided to write a program in C for converting a PNG image to text braille characters. The program works like this:
1. Load the image
2. Chop the image into chunks
3. Convert chunks into respective braille characters
4. Print it all out
### Prepare and load the image
Obviously first we need an image. The best for our case will be a small, black and white pixel art image. Also, handling an image in C from scratch isn't a trivial task, so I'm using a STB image library for reading and writing PNG files. 

I've prepared an image in aseprite:
![Bitmap Flower](bitmap_flower.png)
### Chop the image into chunks
One dot in Braille characters is one pixel from our image. Going by this logic one braille char is 8 pixels from image. One chunk has 2px width and 4px height., like this:
![Bitmap Flower with Grid](bitmap_flower_grid.png)
### Convert chunks into respective braille characters
We go through each chunk and decide which braille character will be fitting for its place. To do that, we need to decide when to show the dots. Each pixel is constructed from 3 colours RGB (Red Green Blue) in range 0-255. I decided to simply get an average from the colours and if the value is bigger than 127 (half of the max colour range), I show the dot, if below, then I don't show it.

Now we want to take the dots and assemble them into a braille character. Since we are working on 8 dots that are either shown or hidden, we are gonna work on bits. A braille character can be written as 0b01000101, which translates to `⢢`. Braille characters are constructed like this:
![Braille coding](braille_code.png)
(Originally the unicode braille was 6-dotted, thats why the bottom dots are numbered as last)

Braille characters are unicode characters and their starting point is 0x2800 (hexadecimal). To get the corresponding braille character we just add 0x2800 and 0b01000101.

### Print it all out
As the last step, just print out all the braille and newline characters.
Voilla!
```⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⣀⣀⠀⠀⣀⡀⠀⠀⠀⠀⠀
⠀⠀⠀⠠⣚⣲⠒⠉⠙⢲⡚⢢⠀⠀⠀⠀
⠀⠀⠀⠘⠤⡞⠑⡖⠒⣇⣈⠇⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠈⠉⠈⣫⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠈⣺⢔⠇⠀⠀⠀⠀⠀
⠀⠀⠀⠰⡀⠠⡀⢸⠋⠁⡄⠀⡄⠀⠀⠀
⠀⠀⠈⠀⠁⠀⠁⠈⠀⠁⠁⠁⠁⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
  braille flower!!
```

### Afterthought
Im keeping my original implementation in C as is, for archival reasons.


## Image to ASCII conversion
I've made a similar project to the braille one but instead of writing dots, I'm writing characters based on pixels' average value.
```
char density = " .:-=+*#%@";
char density_reversed[] = " ░▒▓▉"
```