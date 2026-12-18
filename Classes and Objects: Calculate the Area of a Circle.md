# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```program
import math
class cse:
    def mech(self, radius):
        area = math.pi * (radius ** 2)
        return area
radius = float(input("Enter the radius of the circle: "))
obj = cse()
area = obj.mech(radius)
print(f"Area of the circle: {area:.2f}")
```


## Output

<img width="628" height="438" alt="Screenshot 2026-12-18 220713" src="https://github.com/user-attachments/assets/f58c015c-7072-4b52-a125-7ecb2ecde9ef" />



## Result
The Python program successfully calculates the area of a circle using the cse class and mech method for the radius provided by the user.
