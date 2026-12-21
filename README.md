# Number-Guessing-Game

import random

print('Welcome to the Number Guessing Game. \n\nA random number will be selected between 1-100. Guess correct and you win. Guess wrong and you lose\n')

choice = random.randint(1,100)

difficulty = input('Difficulty: easy, medium, hard: ').lower()

if difficulty == 'easy':
    for counter in range(10):
        guess = int(input('Guess a number: '))
        if guess == choice:
            print('Correct!')
            break
        if guess > choice:
            print('Wrong! Too high!')
        if guess < choice:
            print('Wrong! Too low!')

elif difficulty == 'medium':
    for counter in range(5):
        guess = int(input('Guess a number: '))
        if guess == choice:
            print('Correct!')
            break
        if guess > choice:
            print('Wrong! Too high!')
        if guess < choice:
            print('Wrong! Too low!')

elif difficulty == 'hard':
    for counter in range(3):
        guess = int(input('Guess a number: '))
        if guess == choice:
            print('Correct!')
            break
        if guess > choice:
            print('Wrong! Too high!')
        if guess < choice:
            print('Wrong! Too low!')

else:
    print('')
