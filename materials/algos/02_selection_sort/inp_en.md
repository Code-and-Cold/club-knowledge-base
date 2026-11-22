# Selection Sort

Stepanov Nikolay Viktorovich 151319

Code and Cold Club 2026

---

## Table of Contents

!toc

---

# Computer Memory and Data Storage Methods

---

## How Memory Works

Imagine you've come to a theater and want to leave your personal belongings in the cloakroom. There are special lockers for storing things.

Each locker holds one item. You want to store two items, so you ask for two lockers to be allocated to you.

![](assets/memory-theater.png)

---

## Memory Cell Address

In essence, this is exactly how your computer's memory works. It is something like a huge cabinet with many drawers, and each drawer has an address.

![](assets/memory-address.png)

---

## Arrays and Linked Lists

Every time you want to store a separate value in memory, you ask the computer for a place in memory, and it gives you an address for storing the value.

If you need to store multiple elements, you can do this in two main ways: use an array or a list.

There is no single correct way to store data for all occasions, so you should know the difference between the different methods.

---

## To-Do List

Sometimes you need to store a list of elements in memory. Suppose you're writing an application for managing current tasks. Task descriptions must be stored as a list in memory.

What should you use — an array or a linked list?

![](assets/todo-list.png)

---

# Arrays

---

## Contiguous Storage

When using an array, all tasks are stored in memory contiguously (that is, next to each other).

![](assets/array-contiguous.png)

---

## The Problem of Adding

Now suppose you want to add a fourth task. But the next locker is already taken — someone else's things are stored there!

![](assets/array-no-space.png)

---

## Moving to a New Area

Imagine you went to the movies with friends and found seats for your group, but then another friend arrives and there's no seat left for them. You have to look for a new place where everyone can fit.

In our case, you'll have to ask the computer for another block of memory that can hold all four tasks, and then move all your tasks there.

---

## Reserving Space

If another friend comes along, there won't be enough space again and you'll have to move once more! Nothing but hassle. Moreover, adding new elements to an array becomes a serious problem.

The simplest solution is "reserving seats": even if the list consists of only 3 tasks, you ask the computer for space for 10 positions... just in case.

- The extra space may not be needed, and then memory will be wasted.
- If more than 10 tasks are added to the list, you'll still have to move everything.

Overall, it's a decent technique, but it can't be called ideal.

---

# Linked Lists

---

## Arbitrary Placement

When using a linked list, elements can be placed anywhere in memory.

![](assets/linked-list-scattered.png)

---

## Pointers

Each element stores the address of the next element in the list. Thus, a set of arbitrary memory addresses is combined into a chain.

![](assets/linked-list-pointers.png)

---

## Like a Treasure Hunt

It's just like a treasure hunt. You go to the first address, and it says: "The next element is at address 123." You go to address 123, and it says: "The next element is at address 847," and so on.

Adding a new element to a linked list is a breeze: just place it at any memory address and store that address in the previous element.

---

## Inserting in the Middle of the List

Suppose you've decided that the to-do list should resemble a calendar more. Previously, data was only added to the end of the list, but now it should be added in the order of completion.

![](assets/ordered-vs-unordered.png)

---

## The List Solves the Problem

With a list, the problem is solved by changing the pointer in the previous element.

![](assets/linked-list-insert.png)

---

## An Array Requires Shifting

But when working with an array, you'll have to shift all the other elements.

![](assets/array-insert-shift.png)

And if there's no free space left, all the data will have to be copied to a new area of memory! In short, lists are better suited for inserting elements in the middle.

---

# Comparing Arrays and Linked Lists: Access, Caching, and Memory

---

## Random and Sequential Access

There are only two types of access: random and sequential. With sequential access, elements are read one by one, starting from the first.

Linked lists support only sequential access. To read the 10th element of a linked list, you'll have to read the first 9 elements and follow the links to the 10th element.

---

## Arrays and Random Access

When working with an array, you know the address of each of its elements in advance. Suppose an array contains five elements and you know that it starts at address 00. At what address is the fifth element stored?

![](assets/array-five-elements.png)

Simple math gives the answer: it's address 04. Arrays are excellent for reading elements at arbitrary positions because accessing any element in an array happens instantly.

---

## Caching

Even aside from random access, arrays work faster because they can use caching.

Computers read in whole sections, as this significantly speeds up the transition to the next element.

![](assets/cache-read.png)

With arrays, you can read a whole section of elements. In a linked list, the location of the next element is unknown. You'll have to read the element, find out where the next one is, and then read that one too.

---

## Memory Consumption

Remember I said that with arrays, you usually allocate more memory than needed, and if it ultimately isn't used, its resource is wasted?

![](assets/unused-memory.png)

|||

Actually, the amount of such unused memory turns out to be not very large. On the other hand, when you use a linked list, you allocate additional memory for each element, since it stores the address of the next element.

![](assets/memory-comparison.png "50%")

---

## Summary Table of Complexities

|  | Arrays | Lists |
|---|---|---|
| **Reading** | O(1) | O(n) |
| **Insertion** | O(n) | O(1) |
| **Deletion** | O(n) | O(1) |

O(n) = linear time

O(1) = constant time

---

## What Is Used More Often?

Arrays are used more often because they have many advantages over linked lists. First, they are easier to read. Second, arrays support random access.

Thus, arrays are used more often than linked lists, except in special cases.

---

# Selection Sort

---

## Problem Statement

Now let's combine everything you've learned into the second algorithm: selection sort. To master this algorithm, you must understand how arrays and lists work and "Big O."

Suppose you have music stored on your computer and a play count is kept for each artist.

![](assets/music-counter.png)

---

## The Idea of Selection Sort

You want to sort the list in descending order of play count so that your favorite artists are at the top.

One possible solution is to go through the list and find the artist with the highest number of plays. This artist is added to a new list.

![](assets/selection-step1.png)

---

## Continuing

Then the same thing happens with the next artist by number of plays.

![](assets/selection-step2.png)

|||

Continuing in this way, we get a sorted list.

![](assets/selection-result.png)

---

## O(n²) Estimate

To find the artist with the highest play count value, you need to check each element in the list. This takes O(n) time.

So, there is an operation performed in O(n) time, and it must be performed n times.

![](assets/selection-on2.png)

All of this requires O(n × n), or O(n²) time.

---

## Reducing the Number of Elements to Check

With each execution of the operations, the number of elements that need to be checked decreases. Eventually it will come down to checking just one element.

Why is the running time still estimated as O(n²)? First n elements are checked, then n – 1, n – 2 … 2, 1. On average, a list of ½ × n elements is checked. However, constants (such as ½) are ignored in "Big O," so we simply use O(n × n), or O(n²).

---

## The Prospect of Quicksort

The selection sort algorithm is easy to explain but slow to run.

Quicksort is an efficient sorting algorithm that runs in O(n log n) time. But we'll tackle that topic next time!

---

# Code Example and Cheat Sheet

---

## Finding the Smallest Element

```python
def findSmallest(arr):
    smallest = arr[0]  # To store the smallest value
    smallest_index = 0 # To store the index of the smallest value

    for i in range(1, len(arr)):
        if arr[i] < smallest:
            smallest = arr[i]
            smallest_index = i

    return smallest_index
```

---

## Selection Sort

```python
def selectionSort(arr):
    newArr = []

    for i in range(len(arr)):
        # Finds the smallest element in the array and adds it to the new array:
        smallest = findSmallest(arr) 
        newArr.append(arr.pop(smallest))

    return newArr

print(selectionSort([5, 3, 6, 2, 10])) # Sorts the array
```

---

# Workshop

---

## Task

1. Open the folder `problems/L0` on your desktop.
2. Open `task.*.md` and read the algorithmic problem.
3. Write your solution in the file `main.py`.
4. Check your solution:
    1. Open the `konsole` terminal.
    2. Type `python `.
    3. Drag `test.py` into the terminal window; run it.

For help with Python syntax, see the official documentation or the next slide.

---

## Learn X in Y minutes

!poll[Quick Python Reference](https://learnxinyminutes.com/python/)

---

## Feedback

!poll[Express your opinion, ideas, and suggestions in the feedback form](https://forms.yandex.ru/cloud/6af0d583ba5f02cec16bfb95)

---

## Sources

- Bhargava, Aditya. Grokking Algorithms: 2nd Edition. Piter, 2024.