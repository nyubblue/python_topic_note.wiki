1. List has index 1 to (length-1) and -1 to -(length-1) =>
lst = ["a", "b", "c" ]
lst[0] => a
lst[-1] => c
lst[-2] => b

2. nested list =>
lst1 = ["a", "b"]
lst2 = ["c", "d"]
lst3 = [lst1, lst2]
=> lst3 = [["a", "b"], ["c", "d"]]

3. add a element =>
lst.append("abc")


4. Hàm random.shuffle() trong Python sắp xếp các item trong list một cách ngẫu nhiên.
lst = ["a", "b", "c"]
random.shuffle(lst) => lst = ["c", "a", "b"]

5. Hàm choice() trong Python trả về một item ngẫu nhiên trong một list, tuple, hoặc một string.
import random
elem = random.choice(seq)
seq: Đây có thể là một list, tuple, hoặc string ...