## Slowing down a little 
Today we are learning how to create our own functions. I'm not going to lie, this week has been a lot and to get back into doing coding is tiring lol especially after skipping a few days of practice. The ending of day 5 was a bear but I need to keep going to shere I am.

## /rantover  back to the grind

So functions are something I've already been using but now U can create my own!!

1. Defines the function
2. The "def" initiates that I am defining a function, next is the name, then "()", followed by ":"
3. Inside you tell it what to do then you must call it
4. Afterwards you call the functions

```python
def jazzy_function_name(): 
   print("My name is Jazzy")

jazzy_function_name()
```
### 8/11/24
Next we played a little game to get [Reeeborg the robot](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Alone&url=worlds%2Ftutorial_en%2Falone.json) to move using Python
```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()

#Draw Square    
turn_left()    
move()
turn_right()
move()
turn_right()
move()
turn_right()
move()
```
It looked like this

<img width="347" alt="image" src="https://github.com/user-attachments/assets/898d672e-0bed-4f5c-9316-0a9075a3e668">

Next I had to try and get Reeborg through some hurdles

https://github.com/user-attachments/assets/e45bd139-f19e-43b1-9caf-30ab906aa9ff

To clean up my code a but I could use a range instead of a while loop
```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()

def jump():
    move()
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()    
    
for step in range(6):
    jump()
```
### Tabs vs Spaces for indentation
So being new to this space I have no idea this was a big deal. Personally, I like Tab because it's easier and more efficient, but 4 spaces for indentation. I want to do it the official way that Python 3 recognizes which is spaces. Hence within Visual studio I set my Tab to be 4 spaces. So yaay I get the best of both worlds!

## For Loops vs While Loops
Use "For" loop when you may want to run through a list and do something
Use a "While" loop when you want to run something until a condition is met

## Next I needed it to go through random hurdles
```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()
    
def jump():
    turn_left()
    while not right_is_clear():
        move()
    turn_right()
    move()
    turn_right()
    while front_is_clear():
       move()
    turn_left()

while not at_goal():
    if front_is_clear():
        move()
    elif wall_in_front():
        jump()
```

https://github.com/user-attachments/assets/2a611f27-d298-402d-8e9f-4cd4096ec7d9

