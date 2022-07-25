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

3. Dictionary Comprehension (key: value)

**new_dic_obj = {new_key: new_value for (key, value) in old_object.items() }**

**with new_key can be key or a new name, and value can be value or a new name that generated from value


`weather_c = {`
    `"Monday": 12,`
    `"Tuesday": 14,`
    `"Wednesday": 15,`
    `"Thursday": 14,`
    `"Friday": 21,`
    `"Saturday": 22,`
    `"Sunday": 24,`
`}`

`weather_f = {day:(temp_c*9/5 + 32) for (day, temp_c) in weather_c.items()}`

`print(weather_f)`

Ket qua: 

{'Monday': 53.6, 'Tuesday': 57.2, 'Wednesday': 59.0, 'Thursday': 57.2, 'Friday': 69.8, 'Saturday': 71.6, 'Sunday': 75.2}

