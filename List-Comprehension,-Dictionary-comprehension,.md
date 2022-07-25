1. List Comprehension :

nums = {1, 2, 3 ,4 ,5 ,6, 7, 8, 9, 10, 11}
odd = [num for num in nums if num % 2 != 0 ]
print(odd)

2. Dictionary comprehension:

**new_dict = {new_key:new_value for item int list}**

ex1:

`names = ["Alex" , "John", "Coro", "Dave", "Eleanor", "Freddie"]`

`import random`

`students_scores = {student:random.randint(1, 100) for student in names}`

`print(students_scores)`


`passsed_students = {student:score for (student, score) in students_scores.items() if score >= 20}`

`print(passsed_students)`

ex2:

`sentence = "I'm Buyn. I'm a developer of the Dutty Team"`

`items = sentence.split()`

`word_list = {item:len(item) for item in items}`
`print(word_list)`

