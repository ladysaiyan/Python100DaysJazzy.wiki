**So for day 5 we started with Loops...**
Loops essentially let me look through data for everything x do y. Makes sense 👩🏽‍🎤

```python
#Day 5: For Loop
fruits = ["Apple", "Peach", "Pear"]
for fruit in fruits:
 print(fruit)
#Do something
```

In the next test we learned about the following functions
```python
#Sum items
sum
#The max item in a list
max

#Example
student_score = [121,125,23,451,25,124,125,115]
max_score =max(student_score)
total_student_score =sum(student_score)

#Replicate the max function using what I learned up to this point
total_exam_score = sum(student_score)
max = 0
for score in student_score:
 if score >= max:
  max = score
print(max)

```
These functions were really interesting as they operated like an Excel function to me which felt good! Also the fact that I could use what I learned from Day 1 to Day 5 is nice as well.

She gave a very interesting illustration of [German mathematician Carl F Gauss](https://en.wikipedia.org/wiki/Carl_Friedrich_Gauss) and how he was a child prodigy with math. We were to replicate his elementary level math lol. [Learn more here](https://brilliant.org/wiki/gauss-the-prince-of-mathematics/)

We had to replicate his challenge,
```python
gauss = 0
for number in range(1,101):
    gauss+=number
print(gauss
```
Another Challenge to do "FizzBuzz"
```python
for number in range(1,101):
    if number % 3 == 0 and number % 5 == 0:
        print("FizzBuzz")
    elif number % 3 == 0:
        print("Fizz")
    elif number % 5 == 0:
        print("Buzz")
    else:
        print(number)
```

The next challenge was a password generator