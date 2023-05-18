- Variables are the reserved memory locations used to store values.
- Based on the data type of a variable, Python interpreter allocates memory and decides what can be stored in the reserved memory.

a = 10 #Integer
b = 10.0 #Float
c = "Ram" #String

print(a) #TO print variable value

del a #To delete variable
a=b=c=10 #Assign same value to multiple variable
a,b,c = 10,10.0,"Ram" #To assign different value to different variable in single line

Local variable - Variable defined inside a function
Global variable - Variable defined outside function

**Data Types:**
Used to define type of variable, defines what type of data will be stored in variable.

1. Numeric : Int, Float, Complex

2. String : can be defined in '' and "" and accessed using [] or [:] where index starting at 0.

a = 'Hello World!'
print (type(a))
print(a[0])
print (a[-1]) #It will print "!"
print (a[0:4]) # It will print "Hell",
print (a[6:]) #It will print "World!"
print (a * 2) #It will print two times
print (a + "Welcome!") #It will concatenate

3. Boolean : Built-in data types represents True or False using bool() function.

a = 2
b = 4
print(bool(a==b)) #It will print "False"
print (a==b) #It will print "False"

4. List data type : most flexible and powerful data type which is declare in [] separated by ','. Can be accessed using [] or [:].
- stores multiple data types simultaneously.
- list are mutable (value can be changed/inserted)
- have some built-in methods such as append(), insert(index, value), clear(), reverse(), sort(), count(item), index() etc.

a = [10. 10.0, "Ram"]

5. Tuple data type : Similar to List but it non-mutable or we can say that it read only. We can not insert/change data in Tuple. Data kept in () and item separated by ','.

a = (10, 10.0, "Ram")

6. Range data type : Built-in function in Python used to create sequence of number starting from '0' and increment by 1. We use this with for and while loop.

range(start, stop, step)
start -> by default 0, optional
stop -> mandatory to provide value
step -> by default 1, optional

for i in range(5):
  print(i)
o/p -> 0, 1, 2, 3, 4

for i in range(1, 5, 2):
  print(i)
o/p -> 1, 3

7. Dictionary data type : Kind of hash table type and store key:value pair enclosed in {}.

a = {"Name": "Ram", "age": 22, "Married": True}

print (a.keys())   # Prints all the keys
print (a.values()) # Prints all the values
print (a["Name"]) # Print "Ram"
a ["Mother"] = "Sima" # Append key:value
del.a["age"] # To delete

## Data Type conversion:

Implicit conversion (automatic type conversion) : In some situation Python automatically convert data type from one to another.

a = 10 # Int
b = 22.25 # Float
c = a + b
print (c) # o/p will be "32.25"
print (type(c)) # Float, python always convert smaller to larger data type to avoid loss of data

Explicit conversion (manual type conversion) : Here we convert data type using built-in function like int(), float(), str() etc. This also known as type casting (changing), as we are changing the data type.

