# Number-Guessing-Game
import random
number = random.randint(1,100)

print("Welcome to the Number Guessing Game!\nI'm thinking of a number between 1-100.\nYou'll have a few chances to guess the correct number\n")

print('Please Select a difficulty level:\n1.Easy (10 chances)\n2.Medium (5 chances) \n3.Hard (3 chances)\n')
difficulty = input('Enter Your Choice: ').lower()

while difficulty not in ['easy', 'medium', 'hard']:
    difficulty = input(f'\n{difficulty} is not a proper difficulty level.\nChoose a proper difficulty level: ').lower()

print(f'\nGreat! you have selected the {difficulty} difficulty level.\nLets start the game!')

if difficulty == 'easy':
    for counter in range(10):
        guess = int(input('\nEnter your guess: '))
        while guess <= 0 or guess > 100:
            print(f'{guess} is not between 0 and 100!')
            guess = int(input('\nEnter a proper guess: '))
        if guess == number:
            print(f'\nCongratulations! You guessed the correct number! in {counter+1} attempts!')
            break
        elif guess > number:
            print(f'Incorrect! The number is less than {guess}!')
        elif guess < number:
            print(f'Incorrect! The number is greater than {guess}!')
        if counter == 9:
            print(f'Incorrect! The correct number is {number}!')

if difficulty == 'medium':
    for counter in range(5):
        guess = int(input('\nEnter your guess: '))
        while guess <= 0 or guess > 100:
            print(f'{guess} is not between 0 and 100!')
            guess = int(input('\nEnter a proper guess: '))
        if guess == number:
            print(f'\nCongratulations! You guessed the correct number! in {counter+1} attempts!')
            break
        elif guess > number:
            print(f'Incorrect! The number is less than {guess}!')
        elif guess < number:
            print(f'Incorrect! The number is greater than {guess}!')
        if counter == 4:
            print(f'\nGame Over! The correct number was {number}!')

if difficulty == 'hard':
    for counter in range(3):
        guess = int(input('\nEnter your guess: '))
        while guess <= 0 or guess > 100:
            print(f'{guess} is not between 0 and 100!')
            guess = int(input('\nEnter a proper guess: '))
        if guess == number:
            print(f'\nCongratulations! You guessed the correct number! in {counter+1} attempts!')
            break
        elif guess > number:
            print(f'Incorrect! The number is less than {guess}!')
        elif guess < number:
            print(f'Incorrect! The number is greater than {guess}!')
        if counter == 2:
            print(f'\nGame Over! The correct number was {number}!')

[https://roadmap.sh/projects/number-guessing-game](https://roadmap.sh/projects/number-guessing-game)
