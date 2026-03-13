
# Stack ADT using List

stack = []

n = int(raw_input("Enter number of elements to push: "))

for i in range(n):
    x = int(raw_input("Enter element: "))
    stack.append(x)

print "Stack after push:", stack

if len(stack) == 0:
    print "Stack is empty"
else:
    removed = stack.pop()
    print "Popped element:", removed

print "Stack after pop:", stack



OUTPUT 

Enter number of elements to push: 3
Enter element: 10
Enter element: 20
Enter element: 30

Stack after push: [10, 20, 30]
Popped element: 30
Stack after pop: [10, 20]
