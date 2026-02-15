import random

def start_game():
    while True:
        print("\n--- THE ADVENTURE BEGINS ---")
        print("You are standing at a crossroads. One path leads to the city hospital,")
        print("and the other leads deep into the wilderness for a camping trip.")
        
        choice = input("\nPick (1) Hospital, (2) Camping, or (q) to Quit: ")

        # Quit option
        if choice.lower() == "q":
            print("\nThanks for playing! Goodbye 👋")
            break

        elif choice == "1":
            print("\n--- You are at the Hospital! ---")
            num1 = input("Type a number: ")
            time_unit = input("Measure of time (e.g., decades): ")
            transport = input("Mode of Transportation: ")
            adj1 = input("Adjective: ")
            adj2 = input("Another Adjective: ")
            noun1 = input("Noun: ")
            color1 = input("Color: ")
            body1 = input("Part of the Body: ")
            verb1 = input("Verb: ")
            num2 = input("Another Number: ")
            noun2 = input("Another Noun: ")
            noun3 = input("A third Noun: ")
            body2 = input("Another Part of the Body: ")
            verb2 = input("Another Verb: ")
            noun4 = input("One more Noun: ")
            adj3 = input("A final Adjective: ")
            silly = input("Silly Word: ")

            moods = ["wild", "unforgettable", "bizarre", "extraordinary"]
            chosen_mood = random.choice(moods)

            story = f"""It was about {num1} {time_unit} ago when I arrived at the hospital in a {transport}.
The hospital is a/an {adj1} place, there are a lot of {adj2} {noun1} here.
There are nurses here who have {color1} {body1}.
If someone wants to come into my room I told them that they have to {verb1} first.
I’ve decorated my room with {num2} {noun2}.
Today I talked to a doctor and they were wearing a {noun3} on their {body2}.
I heard that all doctors {verb2} {noun4} every day for breakfast.
The most {adj3} thing about being in the hospital is the {silly} {noun1}!
Overall, it was a very {chosen_mood} visit.
"""
            print("\n--- YOUR HOSPITAL TALE ---")
            print(story)

        elif choice == "2":
            print("\nGreat choice! Let's get the camping gear ready.")
            guest_name = input("Who is coming with you? (Person's Name): ")
            camping_item = input("What is the most important thing in your bag? (Noun): ")
            mood = input("How are you feeling about this trip? (Adjective/Feeling): ")
            action_verb = input("What is the first thing you'll do in the tent? (Verb): ")
            scary_feeling = input("What is a feeling you have about the dark? (Adjective/Feeling): ")
            wild_animal = input("Name a scary animal: ")
            activity_verb = input("Name a camping activity (like cooking): ")
            lake_color = input("What color is the lake water?: ")
            water_action = input("A verb ending in -ing (like swimming): ")
            speed_adverb = input("An adverb ending in -ly (like quickly): ")
            wait_time = input("Input a number for how long the hike is: ")
            time_unit = input("Is that minutes, hours, or days?: ")
            pet_color = input("What color is your dream pet?: ")
            pet_animal = input("What kind of animal is the pet?: ")
            story_count = input("Input a number for how many stories you'll tell: ")
            funny_word = input("Input a silly word: ")
            snack_item = input("What are you roasting over the fire? (Noun): ")

            vibe = random.choice(["exciting", "spooky", "legendary"])

            story = f"""This weekend is going to be {vibe}! I am going camping with {guest_name}.
I packed my lantern and my {camping_item}. I am so {mood} to {action_verb} in a tent.
I am {scary_feeling} we might see a(n) {wild_animal}.
While we're camping, we are going to {activity_verb}.
The {lake_color} lake is great for {water_action}.
Then we will {speed_adverb} hike for {wait_time} {time_unit}.
If I see a {pet_color} {pet_animal}, I am going to bring it home!
At night we will tell {story_count} {funny_word} stories and roast {snack_item}!!
"""
            print("\n--- YOUR FINISHED CAMPING TALE ---")
            print(story)

        else:
            print("\nInvalid choice. Please choose 1, 2, or q.")

start_game()
