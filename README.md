# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

The `findIndex` **method** of **array** **instances**, takes as input a **callback function** that will execute for each **element** in the array, until the first element that passes the provided test in this function. `findIndex` will **return** the **index** number of the first element that passes the test, if no element is found it will return -1.

The `indexOf` method of array instances, takes as input an element, and will check each element of the array. It will return the first index at which the inputted element can be found inside the array, if the element is not found -1 is returned instead. 

I would choose `findIndex` if I had to find a number that passes a certain condition. For example, if given an array of numbers I had to find the index of the first number that is greater than 100, I would do the following:

```js
const numbers = [20, 33, 191 ,42, 77];

const indexOverOneHundred = numbers.findIndex((number) => number > 100); // index: 2 
```

The `indexOf` method would work better if I had to find the index of a specific number inside of this array, for example:

```js
const numbers = [20, 33, 191 ,42, 77];

const indexOfTwenty = numbers.findIndex(20); // index: 0
```
