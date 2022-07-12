1. clear screen : 
  linux : 
    import os
    os.system('clear')
  windows:
    import os
    os.system('cls')

2. operator: not in , in, is, is not
 is : Returns True if both variables are the same object
 is not : Returns True if both variables are not the same object
 in      : Returns True if a sequence with the specified value is present in the object/arry
 not in  : Returns True if a sequence with the specified value is not present in the object/array
3. array : join to concat array of string

4. round() làm tròn số =>
round(4.256, 2) => 4.26

6. từ khóa global ở trong function sẽ sử dụng biến global ở ngoài file .py =>
profit = 0
def myFunc() {
   global profit
   profit = 1

myFunc()
=> profit >> 1
