# hello-world
"""ICT105 Weeks 1-3 code practice - solutions you can run.

Exercises 1-7 run automatically. Exercise 8 (input loop) only runs
if you uncomment the last line, so this file never waits for typing.
"""

# 1. Variables, types and arithmetic
price = 24
quantity = 3
total = price * quantity
print(total, type(price), total > 50)

# 2. Division operators
a, b = 17, 5
print(a / b, a // b, a % b, a ** 2)

# 3. Lists - append, insert, pop
teams = ["Eagles", "Sharks", "Bulls"]
teams.append("Lions")
teams.insert(0, "Tigers")
print(teams.pop(), teams, len(teams))

# 4. Lists - sort() vs sorted()
scores = [42, 17, 89, 17, 63]
print(sorted(scores), scores)
scores.sort()
print(scores, scores[-1])

# 5. Loops over a list
cities = ["Adelaide", "Perth", "Darwin"]
for index, city in enumerate(cities, start=1):
    print(f"{index}. {city}")

# 6. Tuples
point = (4, 9)
x, y = point
print(point[0], point[1], x + y)

# 7. if-elif-else
def grade(mark):
    if mark >= 85:
        return "HD"
    elif mark >= 75:
        return "D"
    elif mark >= 65:
        return "C"
    elif mark >= 50:
        return "P"
    else:
        return "F"

print(grade(82), grade(50), grade(49))
assert (grade(85), grade(75), grade(65), grade(50), grade(49)) == ("HD", "D", "C", "P", "F")

# 8. While loop with quit - uncomment to try it interactively
# while True:
#     number = int(input("Enter a number (0 to quit): "))
#     if number == 0:
#         break
#     print(number, "is even" if number % 2 == 0 else "is odd")
# print("Done")
