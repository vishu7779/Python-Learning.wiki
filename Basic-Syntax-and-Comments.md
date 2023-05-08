Python Lines and Indentation:

Blocks of code (for function, Class or flow control) are denoted by line indentation, which is rigidly enforced.
Indentation -> means empty space at start of line
ex:
-------------
if True:
   print ("True")
else:
   print ("False")
-----------------
if True:
print ("True")
else:
print ("False")
** It will give syntax error.
----------------

Python Multi-Line Statements :- By using line continuation character (\) we can denote that the line should continue. For example −
total = item_one + \
        item_two + \
        item_three

- Statements contained within the [], {}, or () brackets do not need to use the line continuation character. For example-
days = ['Monday', 'Tuesday', 'Wednesday',
        'Thursday', 'Friday']

Quotations in Python :- single ('), double (") and triple (''' or """) quotes to denote string, as long as the same type of quote starts and ends the string. For example -

word = 'word'
sentence = "This is a sentence."
paragraph = """This is a paragraph. It is
            made up of multiple lines and sentences."""

\n -> used to create new line

Multiple statements on a single line :- by using ";"

Suites :- Group of statements which makes single block code, called suites in Python. For example -
if expression :
   suite
elif expression :
   suite
else :
   suite

Comments in Python :- Line or group of lines which is ignored by interpreter and used to make code easier for user to understand.

1. Single line comment:
# First comment
print ("Hello, World!") # Second comment

2. Multiline comment:
'''
This is a multiline
comment.
'''
3. Docstring comment :- A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition (provide help in documentation). It is available via __doc__ attribute. For example -
def add(a, b):
    """Function to add the value of a and b"""
    return a+b

print(add.__doc__) -> O/P (Function to add the value of a and b)
  a) One-line docstring
  b) Multi-line docstring









































































































































