1. ramdom int : =>
import random
random_integer = random.randint(1, 10)

2. random float : =>
import random

/* random 0 - 0.9999999 */
random_float = random.random()

/* random 0 - 4.9999999 */
random_float_custom = random.random()*5

3. import module with file my_module.py with content : pi = 3.14 =>
>import my_module
>print(my_module.pi)

4. random.choice() : choose randomly a elemnt  =>
lst = ["a", "b", "c" ]
str = random.choice(lst)


