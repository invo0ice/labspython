lab1 переменные
name = "Иван"
age = 25
height = 1.75
is_student = True
language = "Python"

print(name, type(name))
print(age, type(age))
print(height, type(height))
print(is_student, type(is_student))
print(language, type(language))

задание 2

print(f"Меня зовут {name}, мне {age} лет, мой рост {height}м")

задание 3

result = age + height
print(result)
print(type(result))

lab2 операторы и выражения
a = 17
b = 5

print(f"{a} + {b} = {a + b}")
print(f"{a} - {b} = {a - b}")
print(f"{a} * {b} = {a * b}")
print(f"{a} / {b} = {a / b}")
print(f"{a} // {b} = {a // b}")
print(f"{a} % {b} = {a % b}")
print(f"{a} ** {b} = {a ** b}")

задание 2

age = 19
has_passport = True
is_banned = False

result = age > 18 and has_passport and not is_banned
print(result)

задание 3

x = 10 — начальное значение
x += 5 — x - 10 + 5 = 15
x *= 2 — x - 15 × 2 = 30
x //= 3 — x - 30 // 3 = 10 (целочисленное деление, дробная часть отбрасывается)
print(x) — выводит 10

lab3 строки
s = "  Hello, World!  "

s = s.strip()
s = s.lower()
s = s.replace("world", "python")
print(s)

задание 2

s = "python"

print(s.upper())
print(s[::-1])
print(s[::2])
print(len(s))

задание 3

first_name = "Иван"
last_name = "Иванов"

full_name = f"{first_name} {last_name}"
print(full_name)

initials = f"{first_name[0]}.{last_name[0]}."
print(initials)

count = len(first_name + last_name)
print(count)

lab4 условия
grade = int(input("Введите оценку от 1 до 10: "))

if grade >= 9:
    print("Отлично")
elif grade >= 7:
    print("Хорошо")
elif grade >= 5:
    print("Удовлетворительно")
else:
    print("Неудовлетворительно")

задание 2

a = int(input("Введите a: "))
b = int(input("Введите b: "))
c = int(input("Введите c: "))

if a >= b and a >= c:
    print(f"Наибольшее: {a}")
elif b >= a and b >= c:
    print(f"Наибольшее: {b}")
else:
    print(f"Наибольшее: {c}")

задание 3

login = input("Введите логин: ")
password = input("Введите пароль: ")

if login == "admin":
    if password == "1234":
        print("Добро пожаловать")
    else:
        print("Неверный пароль")
else:
    print("Пользователь не найден")

lab5 циклы
for i in range(1, 11):
    print(f"7 * {i} = {7 * i}")

задание 2

total = 0

for i in range(1, 101):
    if i % 2 == 0:
        total += i

print(total)

задание 3

s = "Привет"
reversed_s = ""

for char in s:
    reversed_s = char + reversed_s

print(reversed_s)

задание 4

total = 0

while True:
    number = int(input("Введите число: "))
    if number == 0:
        break
    total += number

print(f"Сумма: {total}")

lab6 функции
def is_even(n):
    return n % 2 == 0

print(is_even(4))
print(is_even(7))

задание 2

def max_of_three(a, b, c):
    if a >= b and a >= c:
        return a
    elif b >= a and b >= c:
        return b
    else:
        return c

print(max_of_three(10, 25, 17))

задание 3

def repeat(text, n=2):
    return text * n

print(repeat("привет"))
print(repeat("ha", 3))

задание 4

def calculator(a, b, operation):
    if operation == "+":
        return a + b
    elif operation == "-":
        return a - b
    elif operation == "*":
        return a * b
    elif operation == "/":
        if b == 0:
            return "Ошибка"
        return a / b
    else:
        return "Неизвестная операция"

print(calculator(10, 5, "+"))
print(calculator(10, 0, "/"))

lab7 списки
numbers = [5, 3, 8, 1, 9, 2, 7, 4, 6]

max_num = numbers[0]
min_num = numbers[0]
total = 0

for num in numbers:
    if num > max_num:
        max_num = num
    if num < min_num:
        min_num = num
    total += num

print(f"Максимум: {max_num}")
print(f"Минимум: {min_num}")
print(f"Сумма: {total}")
print(f"По убыванию: {sorted(numbers, reverse=True)}")

задание 2

def remove_duplicates(lst):
    result = []
    for item in lst:
        if item not in result:
            result.append(item)
    return result

print(remove_duplicates([1, 2, 2, 3, 1, 4]))

задание 3

def flatten(matrix):
    result = []
    for row in matrix:
        for item in row:
            result.append(item)
    return result

print(flatten([[1, 2], [3, 4], [5, 6]]))

задание 4

squares = [i ** 2 for i in range(1, 11)]
print(squares)

words = ["кот", "питон", "код", "программа", "list"]
long_words = [w for w in words if len(w) > 4]
print(long_words)

lab8 словари множества кортежи
students = [
    {"name": "Иван", "grade": 8},
    {"name": "Мария", "grade": 10},
    {"name": "Алексей", "grade": 6},
    {"name": "Анна", "grade": 9}
]

best_student = max(students, key=lambda s: s["grade"])
print(f"Лучший студент: {best_student['name']}")

average = sum(s["grade"] for s in students) / len(students)
print(f"Средняя оценка: {average}")

good_students = [s["name"] for s in students if s["grade"] > 7]
print(f"Студенты выше 7: {good_students}")

задание 2

def count_words(text):
    words = text.split()
    result = {}
    for word in words:
        if word in result:
            result[word] += 1
        else:
            result[word] = 1
    return result

print(count_words("кот кот собака кот собака"))

задание 3

a = [1, 2, 3, 4, 5, 6]
b = [4, 5, 6, 7, 8, 9]

set_a = set(a)
set_b = set(b)

print(f"Общие: {set_a & set_b}")
print(f"Только в a: {set_a - set_b}")
print(f"Все уникальные: {set_a | set_b}")

задание 4

def invert_dict(d):
    result = {}
    for key, value in d.items():
        result[value] = key
    return result

print(invert_dict({"a": 1, "b": 2, "c": 3}))

lab9 работа с файлами
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Первая строка\n")
    file.write("Вторая строка\n")
    file.write("Третья строка\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    for i, line in enumerate(file, 1):
        print(f"{i}: {line.strip()}")

задание 2

def count_lines(filename):
    try:
        with open(filename, "r", encoding="utf-8") as file:
            return sum(1 for _ in file)
    except FileNotFoundError:
        return "Файл не найден"

print(count_lines("notes.txt"))
print(count_lines("нет_такого.txt"))

задание 3

import json

students = [
    {"name": "Иван", "grade": 8},
    {"name": "Мария", "grade": 10}
]

with open("students.json", "w", encoding="utf-8") as file:
    json.dump(students, file, ensure_ascii=False, indent=4)

with open("students.json", "r", encoding="utf-8") as file:
    data = json.load(file)
    print(data)

задание 4

def word_count(filename):
    try:
        with open(filename, "r", encoding="utf-8") as file:
            text = file.read()
    except FileNotFoundError:
        return "Файл не найден"

    words = text.split()
    result = {}
    for word in words:
        word = word.lower().strip(".,!?;:\"'()-")
        if word in result:
            result[word] += 1
        else:
            result[word] = 1
    return result

print(word_count("notes.txt"))
