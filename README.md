import time
from random import randint

space = ''

for i in range(1, 100):
    count = randint(1, 40)
    while(count > 0):
        space += ' '
        count -= 1

    if i % 12 == 0:
        print(space + "🌹 Happy Birthday Dalia 🌹")
    elif i % 10 == 0:
        print(space + "☕ Happy Birthday Dalia ☕")
    elif i % 8 == 0:
        print(space + "✨ Happy Birthday Dalia ✨")
    elif i % 7 == 0:
        print(space + "🌸")
    elif i % 6 == 0:
        print(space + "⭐")
    elif i % 5 == 0:
        print(space + "☕")
    elif i % 4 == 0:
        print(space + "🌹")
    else:
        print(space + "💖")

    space = ''
    time.sleep(0.2)
 
