# homework7.1
#Question 1:
x=int(input("enter the base number:"))
y=int(input("enter the power number:"))
z=x**y
for i in range(y):
    if i<y-1: print(x,end="x")
else:
    print(x,end="=")
    print(z,"")

#Question 2:
total=0
n=1
while 1/n**2>=0.000001:
    total=total+1/n**2
    n+=1
    print(total,"")

#Question 3:
while True:
    try:
        a = float(input("Enter a: "))
        b = float(input("Enter b: "))
        c = float(input("Enter c: "))
        if a == 0:
            print("a cannot be 0")
            continue
        d = b**2 - 4*a*c
        if d < 0:
            print("Roots are not real")
            continue
        x1 = (-b + d**0.5) / (2*a)
        x2 = (-b - d**0.5) / (2*a)
        print("Root 1 =", x1)
        print("Root 2 =", x2)
        break
    except:
        print("Invalid input")

#Question 4:
def f(x):
    return x**2 / 2
width = 0.5
x = 0
area = 0
for i in range(6):
    area = area + f(x) * width
    x = x + width
true_area = 4.5
print("Rectangle area =", area)
print("True area =", true_area)

