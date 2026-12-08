include <iostream>
using namespace std;
#define SIZE 10
// Stack made with an array
class Stack
{
int arr[SIZE];
int topIndex;
public:
Stack()
{
topIndex = -1; // -1 means stack is empty
}
bool isEmpty()
{
return topIndex == -1;
}
bool isFull()
{
return topIndex == SIZE - 1;
}
void push(int x)
{
if (isFull()){
cout << "Stack is full" << endl;
return;
}
topIndex++;
arr[topIndex] = x;
}
int pop()
{
if (isEmpty())
{
cout << "Stack is empty" << endl;
return -1;
}
int x = arr[topIndex];
topIndex--;
return x;
}
int top()
{
if (isEmpty())
{
cout << "Stack is empty" << endl;
return -1;
}
return arr[topIndex];
}
// prints from bottom to top
void display()
{cout << "[ ";
for (int i = 0; i <= topIndex; i++)
{
cout << arr[i] << " ";
}
cout << "]";
}
};
// Queue made with two stacks
class MyQueue
{
Stack s1, s2;
public:
// new elements always go into s1
void enqueue(int x)
{
if (s1.isFull())
{
cout << "Queue is full" << endl;
return;
}
s1.push(x);
}
// if s2 is empty, move everything from s1 to s2
// this reverses the order, so the oldest element comes on top of s2
int dequeue()
{
if (isEmpty())
{
cout << "Queue is empty" << endl;return -1;
}
if (s2.isEmpty())
{
while (!s1.isEmpty())
{
s2.push(s1.pop());
}
}
return s2.pop();
}
int front()
{
if (isEmpty())
{
cout << "Queue is empty" << endl;
return -1;
}
if (s2.isEmpty())
{
while (!s1.isEmpty())
{
s2.push(s1.pop());
}
}
return s2.top();
}
bool isEmpty()
{
return s1.isEmpty() && s2.isEmpty();}
// show the state of both stacks (bottom -> top)
void show()
{
cout << " s1 = ";
s1.display();
cout << " s2 = ";
s2.display();
cout << endl;
}
};
int main()
{
MyQueue q;
cout << "enqueue(15)" << endl;
q.enqueue(15);
q.show();
cout << "enqueue(25)" << endl;
q.enqueue(25);
q.show();
cout << "enqueue(35)" << endl;
q.enqueue(35);
q.show();
cout << "dequeue()" << endl;
cout << " removed: " << q.dequeue() << endl;
q.show();
cout << "enqueue(45)" << endl;
q.enqueue(45);
q.show();
cout << "front()" << endl;cout << " front is: " << q.front() << endl;
q.show();
cout << "dequeue()" << endl;
cout << " removed: " << q.dequeue() << endl;
q.show();
return 0;
}

q 2 

include <iostream>
using namespace std;
#define SIZE 10
// Stack made with an array
class Stack
{
int arr[SIZE];
int topIndex;
public:
Stack()
{
topIndex = -1; // -1 means stack is empty
}
bool isEmpty()
{
return topIndex == -1;
}
bool isFull()
{
return topIndex == SIZE - 1;
}
void push(int x)
{
if (isFull()){
cout << "Stack is full" << endl;
return;
}
topIndex++;
arr[topIndex] = x;
}
int pop()
{
if (isEmpty())
{
cout << "Stack is empty" << endl;
return -1;
}
int x = arr[topIndex];
topIndex--;
return x;
}
int top()
{
if (isEmpty())
{
cout << "Stack is empty" << endl;
return -1;
}
return arr[topIndex];
}
// prints from bottom to top
void display()
{cout << "[ ";
for (int i = 0; i <= topIndex; i++)
{
cout << arr[i] << " ";
}
cout << "]";
}
};
// Queue made with two stacks
class MyQueue
{
Stack s1, s2;
public:
// new elements always go into s1
void enqueue(int x)
{
if (s1.isFull())
{
cout << "Queue is full" << endl;
return;
}
s1.push(x);
}
// if s2 is empty, move everything from s1 to s2
// this reverses the order, so the oldest element comes on top of s2
int dequeue()
{
if (isEmpty())
{
cout << "Queue is empty" << endl;return -1;
}
if (s2.isEmpty())
{
while (!s1.isEmpty())
{
s2.push(s1.pop());
}
}
return s2.pop();
}
int front()
{
if (isEmpty())
{
cout << "Queue is empty" << endl;
return -1;
}
if (s2.isEmpty())
{
while (!s1.isEmpty())
{
s2.push(s1.pop());
}
}
return s2.top();
}
bool isEmpty()
{
return s1.isEmpty() && s2.isEmpty();}
// show the state of both stacks (bottom -> top)
void show()
{
cout << " s1 = ";
s1.display();
cout << " s2 = ";
s2.display();
cout << endl;
}
};
int main()
{
MyQueue q;
cout << "enqueue(15)" << endl;
q.enqueue(15);
q.show();
cout << "enqueue(25)" << endl;
q.enqueue(25);
q.show();
cout << "enqueue(35)" << endl;
q.enqueue(35);
q.show();
cout << "dequeue()" << endl;
cout << " removed: " << q.dequeue() << endl;
q.show();
cout << "enqueue(45)" << endl;
q.enqueue(45);
q.show();
cout << "front()" << endl;cout << " front is: " << q.front() << endl;
q.show();
cout << "dequeue()" << endl;
cout << " removed: " << q.dequeue() << endl;
q.show();
return 0;
}

q 3 

include <iostream>
using namespace std;

struct Node
{
    int data;
    Node *next;
};

// insert a value at the end of the list
Node *insertAtEnd(Node *head, int value)
{
    Node *newNode = new Node;
    newNode->data = value;
    newNode->next = NULL;

    if (head == NULL)
    {
        return newNode; // list was empty
    }

    Node *temp = head;
    while (temp->next != NULL)
    {
        temp = temp->next;
    }
    temp->next = newNode;
    return head;
}

// print the list (do not use this on a list with a cycle)
void display(Node *head)
{
    Node *temp = head;
    while (temp != NULL)
    {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL" << endl;
}

// Finds the middle node using slow and fast pointers (no counting).
// For an EVEN number of nodes this returns the SECOND middle node.
Node *findMiddle(Node *head)
{
    Node *slow = head;
    Node *fast = head;

    while (fast != NULL && fast->next != NULL)
    {
        slow = slow->next;       // slow moves 1 step
        fast = fast->next->next; // fast moves 2 steps
    }
    return slow; // NULL if list is empty
}

// same as findMiddle but prints slow and fast after each loop
void traceMiddle(Node *head)
{
    if (head == NULL)
    {
        cout << "List is empty" << endl;
        return;
    }

    Node *slow = head;
    Node *fast = head;
    int count = 0;

    cout << "Start       : slow = " << slow->data
         << ", fast = " << fast->data << endl;

    while (fast != NULL && fast->next != NULL)
    {
        slow = slow->next;
        fast = fast->next->next;
        count++;

        cout << "Iteration " << count << " : slow = " << slow->data << ", fast = ";
        if (fast == NULL)
        {
            cout << "NULL" << endl;
        }
        else
        {
            cout << fast->data << endl;
        }
    }

    cout << "Loop stops because fast->next is NULL" << endl;
    cout << "Middle node = " << slow->data << endl;
}

// Floyd's cycle detection
bool hasCycle(Node *head)
{
    Node *slow = head;
    Node *fast = head;

    while (fast != NULL && fast->next != NULL)
    {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast)
        {
            return true; // they met, so there is a cycle
        }
    }
    return false; // fast reached NULL, no cycle
}

int main()
{
    // Part A: middle node
    Node *head = NULL;
    for (int i = 10; i <= 70; i = i + 10)
    {
        head = insertAtEnd(head, i);
    }

    cout << "List: ";
    display(head);
    cout << endl;

    cout << "Trace of slow and fast pointers:" << endl;
    traceMiddle(head);
    cout << endl;

    // list with even number of nodes
    Node *evenList = NULL;
    for (int i = 10; i <= 60; i = i + 10)
    {
        evenList = insertAtEnd(evenList, i);
    }

    cout << "Even list: ";
    display(evenList);
    cout << "For even nodes, my function returns the SECOND middle node." << endl;
    cout << "Middle of even list = " << findMiddle(evenList)->data << endl;
    cout << endl;

    // Part B: cycle detection
    cout << "Normal list: ";
    display(head);
    if (hasCycle(head))
    {
        cout << "Cycle found" << endl;
    }
    else
    {
        cout << "No cycle" << endl;
    }
    cout << endl;

    // make a list 1 -> 2 -> 3 -> 4 -> 5 and link the last node back to node 3
    Node *cyclic = NULL;
    for (int i = 1; i <= 5; i++)
    {
        cyclic = insertAtEnd(cyclic, i);
    }

    Node *last = cyclic;
    while (last->next != NULL)
    {
        last = last->next;
    }
    last->next = cyclic->next->next; // node 5 points to node 3

    cout << "Cyclic list: 1 -> 2 -> 3 -> 4 -> 5 -> (back to 3)" << endl;
    if (hasCycle(cyclic))
    {
        cout << "Cycle found" << endl;
    }
    else
    {
        cout << "No cycle" << endl;
    }

    return 0;
}
