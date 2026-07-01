# Codealpha_Pythontask

import random

def hangman():
    words_list = ["success","online", "codealpha", "software", "internship", "python" ,"hangman"]
    secret_word = random.choice(words_list)
    guessed_word = ["_"] * len(secret_word)
    attempts_left = 6
    guessed_letters = []

    print("🎯 Welcome to Prateek CodeAlpha Hangman Game 🎯")
    print(f"Guess Full word: {' '.join(guessed_word)}")
    print(f"Total attempts allowed only :-  {attempts_left}\n")

    while attempts_left > 0 and "_" in guessed_word:
        guess = input("Guess a letter:- ").lower().strip()

        if len(guess) != 1 or not guess.isalpha():
            print(" Enter a single letter.\n")
            continue
        
        if guess in guessed_letters:
            print(f"You already guess '{guess}'. Try more .\n")
            continue

        guessed_letters.append(guess)

        if guess in secret_word:
            print(f"Great bro  '{guess}' you are good player.")
            for index, letter in enumerate(secret_word):
                if letter == guess:
                    guessed_word[index] = guess
        else:
            attempts_left -= 1
            print(f"Wrong bro '{guess}' is not in the word.")
            print(f"Attempts again : {attempts_left}")

        print(f"Word: {' '.join(guessed_word)}")
        print(f"Guessed letters: {', '.join(guessed_letters)}")
        print("-" * 30 + "\n")

    if "_" not in guessed_word:
        print(f"🎉 Congratulations bro you win : '{secret_word}'")
    else:
        print(f"😢 Game Over bro You lost. The word : '{secret_word}'")

if __name__ == "__main__":
    hangman()