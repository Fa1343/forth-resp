# random_joke_advanced.py
import random

jokes = [
    "Why don't skeletons fight each other? Because they don't have the guts! 💀😂",
    "I told my computer I needed a break, and now it won’t stop sending me Kit-Kats. 🍫",
    "Why did the math book look sad? Because it had too many problems. ➗😭",
    "I asked the librarian if the library had books on paranoia... she whispered, 'They're right behind you.' 👀",
    "Why can't your nose be 12 inches long? Because then it would be a foot! 👃😂",
    "What do you call fake spaghetti? An impasta! 🍝",
    "Why did the scarecrow win an award? Because he was outstanding in his field! 🌾🏆"
]

print("😂 Random Joke Generator 😂")

while True:
    try:
        count = int(input("How many jokes do you want? (1-5) "))
        if 1 <= count <= 5:
            selected = random.sample(jokes, count)
            print("\nHere are your jokes:\n")
            for joke in selected:
                print(f"- {joke}")
            print("\n--- End ---\n")
        else:
            print("Please enter a number between 1 and 5.")
    except ValueError:
        print("Please enter a valid number.")

    again = input("Do you want more jokes? (y/n) ").lower()
    if again != 'y':
        print("Thanks for playing! 😄")
        break# forth-resp
joke
