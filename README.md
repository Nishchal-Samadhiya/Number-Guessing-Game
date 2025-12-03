# Number-Guessing-Game
import random

def number_guessing_game():
    print("===== Number Guessing Game =====")
    print("I'm thinking of a number between 1 and 100.")
    
    secret_number = random.randint(1, 100)
    attempts = 0
    
    while True:
        try:
            guess = int(input("Enter your guess: "))
            attempts += 1
            
            if guess < secret_number:
                print("Too Low! Try again.")
            elif guess > secret_number:
                print("Too High! Try again.")
            else:
                print(f"🎉 Correct! You guessed the number in {attempts} attempts.")
                break
        
        except ValueError:
            print("Please enter a valid integer!")

number_guessing_game()

