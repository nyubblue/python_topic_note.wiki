**1. *args Many Positional Argument** 

arg is a type of "<class 'tuple'>" 

a tuple is (), (1, 2),  (1, 2, 3), ("a", "b", 1, 3) ...etc


`def func(*args):`
    `for n in args:`
        `print(n)`
    `print(args)`

`func(2, 3, "ss", 3, 2)`


Ket qua:

`2`
`3`
`ss`
`3`
`2`
`(2, 3, 'ss', 3, 2)`


**2. **kwargs Many keyword arguments**


kwargs is a keyword argument : {key: value} as {'name': 'lind', 'age': 29}, {'add': 3, 'multiply': 5} correspond to func(name="lind", age=29) , func(add=3, mutilply =5)



`def add(*args):`
    `sum = 0`
    `for n in args:`
        `sum += n`
    `return sum`

`def calculate(n, **kwargs):`
    `print(kwargs)`
    `# for key, value in kwargs.items():`
    `for key, value in kwargs.items():`
        `if key == "add":`
            `n = add(n, value)`
        `elif key == "multiply":`
            `n = n * value`
    `return n`

`result = calculate(2, add=3, multiply=5)`

`print(result)`



Result:


`{'add': 3, 'multiply': 5}`
`25`


