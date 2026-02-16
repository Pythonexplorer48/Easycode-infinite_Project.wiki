# **Features of easycode-infinite for Pygame**
## **Sprites**
### **PygameVisibleVariable**
**How To Use**                                                                                                                                                                         
The PygameVisibleVariable is used best with numbers maybe strings containing changing numbers to use it you need to do use a refresh_image attribute first example
```python
import easycode as ec
import pygame as pg
import sys

pg.init()

W, H = 800, 600
screen = pg.display.set_mode((W, H))
pg.display.set_caption("Easycode-infinite PygameVisibleVariable Example")
clock = pg.time.Clock()

number = 0
variable = ec.PygameVisibleVariable("CourierNew", 50, (255, 255, 255), 0, 500, number, False)
draw_group = pg.sprite.GroupSingle(variable)

running = True
while running:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            running = False
    screen.fill((0, 0, 0))

    number += 1

    variable.refresh_image(number)
    draw_group.draw(screen)
    
    pg.display.flip()
    clock.tick(60)
pg.quit()
sys.exit
```
If you did it correctly you should get a variable that counts up really fast.                                                                                            
**Explaining It**                                                                                                                                                      
The PygameVisibleVariable has 7 required positional arguments and 1 optional argument that is required for a certain reason.                                               
* font                                                                                                                                                             
The font can be any built-in font type or you can download custom ones and it will still work for example Consolas, CourierNew, monospace, Arial so like this.
```python
# Import & setup code here
font = "Impact"
variable = ec.PygameVisibleVariable(font, 50, (255, 255, 255), 0, 500, 20, False)
# While Loop here
```
This if done correctly should give you the Impact font
* fontsize                                                                                                                                                                 
The fontsize can be any number a float or int then will be your fontsize such as 50, 25, 12.6, 8.3, or 22 it doesn't matter pick whatever you require so like this.
```python
# Import & setup code here
fontsize = 20
variable = ec.PygameVisibleVariable("Arial", fontsize, (255, 255, 255), 0, 500, 20, False)
# While Loop here
```
This if done correctly what you should get is Arial with a fontsize of 20.                                                                                                 
* fontcolor                                                                                                                                                            
The fontcolor can be any RGB or 3 number tuple with each value having a max of 255 and a min of 0 this will change the color of the font so like this.
```python
# Import & setup code here
fontcolor = (255, 169, 0)
variable = ec.PygameVisibleVariable("Arial", 20, fontcolor, 0, 500, 20, False)
# While Loop here
```
This if done correctly what you should get is a orange color PygameVisibleVariable.                                                                               
* x, y                                                                                                                                                              
x and y are the position of the PygameVisibleVariable so whatever these are is what will be your position of PygameVisibleVariable so like this.
```python
# Import & setup code here
x, y = 400, 400
variable = ec.PygameVisibleVariable("Arial", 20, (255, 255, 255), x, y, 20, False)
# While Loop here
```
This if done correctly should give you the PygameVisibleVariable 400 pixels right 400 pixels down from the topleft of your screen.                                    
* string                                                                                                                                                       
While yes it says string its not actually a string its more of any variable booleans, bitflags, strings, floats, integerss, characters, lists, dicts, sets, tuples, and any others I did not mention so it will display it so like this.
```python
# Import & setup code here
number = 0
string = f"You have {number} tacos"
variable = ec.PygameVisibleVariable("Arial", 20, (255, 255, 255), 400, 400, string, False)
# While Loop here
```
This if done correctly should display the PygameVisibleVariable as You have 0 tacos.                                                                                
* background_t_f, backgroundcolor                                                                                                                                 
When you do this which probably is False when false it will just be a number and nothing else but if you say True on this boolean now you need a new positional argument backgroundcolor this can be any RGB tuple or 3 number tuple with each value having a max of 255 and a min of 0 backgroundcolor will become the background of your number so like this.
```python
# Import & setup code here
background_t_f = True
backgroundcolor = ((225, 230, 255))
variable = ec.PygameVisibleVariable("Arial", 20, (128, 128, 128), 400, 400, 20, background_t_f, backgroundcolor)
# While Loop here
```
This if done correctly should give you a PygameVisibleVariable with a azure background and gray text.                                                            
**Attributes**                                                                                                                                                   
PygameVisibleVariable has 1 Attribute called refresh_image what this does is it changes the number however it requires a screen.fill(color) to do so or else it become a blob.                                                                                                                                               
This attribute requires 1 positional argument called new_val this is just whatever the new value of what you want PygameVisibleVariable to be so like this.                                                                                                                                                                  
```python
# setup, imports, upper part of while running loop
# DRAWING PART OF WHILE RUNNING LOOP
    screen.fill((0, 0, 0))
    number += 1
    new_val = number
    variable.refresh_image(new_val)
    pg.display.flip()
# rest of while running loop
```
**Local Variables**
* self.font_name
* self.font_size
* self.font_color
* self.background_t_f
* self.background_color
* self.x
* self.y
* self.current_string
you can control these variables and adjust them anyway you want however this may lead to errors