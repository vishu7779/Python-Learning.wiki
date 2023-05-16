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

4. 
