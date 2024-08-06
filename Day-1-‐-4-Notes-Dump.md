These were my initial notes within Notepad++

** Day 1 **
```python
#Day 1
#Variables - they store information
name = "Jasmine"
#len() counts the characters within the () it can also referene a variable
len(name)
#print() will print to the terminal/console/user what is within the ()
print(f"How many characters are in '{name}'? " +str(len(name)))
#result = How many characters are in 'Jasmine'? 7
```
**Day 4 ( Didn't really take too many notes on the other days)**
```python

#🌟Day4 Random and Lists

#create random numbers
import random

#Create a function in another file and then import it into the file you are in so that you don't have to do the same thing over again
import my_module

#this will give you a random float number between o and 1 (i think)
random_float = random.random()*5
r = random.randrange(0,2)
# print(r)

# Using randint
print(random.randint(1, 10))  # Could print any integer from 1 to 10, inclusive

# Using randrange
print(random.randrange(1, 10))  # Could print any integer from 1 to 9, inclusive
print(random.randrange(1, 10, 2))  # Could print any odd integer from 1 to 9, inclusive

#creat a list
us_states = ["Pennsylvania","Florida","New Jersey","New York"]
us_states[0] = "PA"
us_states.append(input("Please add a state."))
```
** This was fun as I got to make a game based on the users input **

```python
#Rock Paper Scisor Game
import random
# Rock Paper Scissors ASCII Art
rock = """
    _______
---'   ____)
      (_____)
      (_____)
      (____)
---.__(___)
"""

paper ="""
     _______
---'    ____)____
           ______)
          _______)
         _______)
---.__________)
"""

scissors = """
    _______
---'   ____)____
          ______)
       __________)
      (____)
---.__(___)
"""
# Player and computer choice
choice_options = [rock,paper,scissors]
player_choice = int(input("What do you choose? Type 0 for Rock, 1 for Paper or 2 for Scissors "))

if player_choice>=3 or player_choice < 0:
    print("You input an invalid number try again💀💀")
else:
    print(choice_options[player_choice])

    computer_choice = random.randint(0,2)
    print("Computer chose:")
    print(choice_options[computer_choice])

    #Rock rules
    if player_choice == 0 and computer_choice == 2:
        print("You Win🌟👩🏽‍🎤!")
    elif player_choice == 0 and computer_choice == 0:
        print("It's a Draw👩🏽‍🎤")
    elif player_choice == 0 and computer_choice == 1:
        print("You lose 💀👩🏽‍🎤")

    #Paper Rules
    elif player_choice == 1 and computer_choice == 1:
        print("It's a Draw 🧻")
    elif player_choice == 1 and computer_choice == 2:
        print("You lose 💀🧻")
    elif player_choice == 1 and computer_choice == 0:
        print("You Win🌟🧻")

    #Scissor Rules
    elif player_choice == 2 and computer_choice == 2:
        print("It's a Draw ✂️")
    elif player_choice == 2 and computer_choice == 0:
        print("You lose 💀✂️")
    elif player_choice == 2 and computer_choice == 1:
        print("You Win 🌟✂️")

```




