1. tuples Python: =>là một dạng dữ liệu mà các phần tử trong đó được xắp xếp theo thứ tự và không thể thay đổi được giá trị sau khi được khai báo.  Giá trị lưu giữ trong tuple có thuộc tính bất biến, có nghĩa là bạn không thể thay đổi hoặc xóa phần tử sau khi tạo tuple.

==>
my_tuples = (1, 3, 2)

print(my_tuples[0])

print(my_tuples[2])

print(list(my_tuples))

==>
1

2

[1, 3, 2]

2. generate randomly RGB colors:
import turtle as t

tim = t.Turtle()

t.colormode(255)

r = random.randint(0, 255)
g = random.randint(0, 255)
b = random.randint(0, 255)

random_colors = (r, g, b)
tim.color(random_colors)







