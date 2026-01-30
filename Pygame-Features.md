# **Features of easycode-infinite for Pygame**
## **Attributes**
### **get_font**
**How To Use?**                                                                                                                                                   
*Normal Import*
```python
import pygame
import easycode

name = "Arial"
size = 20

easycode.get_font(name, size)
```
*Shortcut Import*
```python
import pygame as pg
import easycode as ec

name = "Arial"
size = 20

ec.get_font(name, size)
```
*Experimental Import*

```python
import pygame as pg
from easycode import *

name = "Arial"
size = 20

get_font(name, size)
```
**What It Does?**
*get_font* creates a font for you to use so you have a full font it is meant to make getting fonts easier you can also do font = get_font(name, size) which allows you to have more kinds of font instead of just a main font and is reccomended for simplicity.                                                             
**Use Example**
```python
import pygame as pg
import easycode as ec

pg.init()

screen = pg.display.set_mode((800, 600))
pg.display.set_caption("get_font example")

example_font = ec.get_font("Arial", 34)

while True:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            pg.quit()
            exit()

    screen.fill((30, 30, 30))

    example_surface = example_font.render("Example Text!", True, (255, 255, 255))
    screen.blit(example_surface, (250, 280))

    pg.display.flip()
```
If you typed it in correctly you should get a screen with a text it is much simpler doing this often except there is a future sprite that you might like a little more.
# Note over time I will be adding every sprite to this as much as I can