#  Assignment 06

# While Loop

## 1. Print Numbers from 1 to 10
## Problem:Print numbers from 1 to 10 using a while loop.
## Expected Output:1 2 3 4 5 6 7 8 9 10
```
let n = 10
let i = 1
while (i <= n) {
    console.log(i);
    i++
}
```

## 2. Print Even Numbers up to N
## Problem:Take a number N and print all even numbers from 1 to N.
## Example:Input: 10
## Output: 2 4 6 8 10
```
let i = 1
let n = 10
while (i <= n) {
    if (i % 2 === 0) {
        console.log(i);
    }
    i++
}
```

## 3. Print Numbers in Reverse (5 to 0)
## Problem:Print numbers from 5 down to 0 using while.
## Expected Output:5 4 3 2 1 0
```
let i = 5;

while (i >= 0) {
    console.log(i);
    i--;
}
```

## 4. Sum of First N Natural Numbers
## Problem:Take a number N and find the sum from 1 to N.
## Example:
## Input: 5
## Output: 15
```
let n = 5
let i = 1
let sum = 0
while (i <= n) {
    sum += i
    i++
}
console.log(sum);
```

## 5. Multiplication Table
## Problem:Print the multiplication table of a number up to 10.
## Example:
## Input: 3
## Output:
## 3 x 1 = 3
## 3 x 2 = 6
## ...
## 3 x 10 = 30

```
let i = 1
let n = 10
while (i <= n) {

    console.log(`${i} * 3 = ${i * 3}`);
    i++

}
```

## 6. Keep Asking Until Correct Password
## Problem:Keep asking the user to enter a password until they enter "1234".
```
let ps = 1234

let pw = Number(prompt("Enter the Password"))

while (ps !== pw) { pw = Number(prompt("Incorrect Password Try again")) }

alert("Welcome")
```

## 7. Find Factorial of a Number
## Problem:Find factorial of a number using while.
## Example:
## Input: 5
## Output: 120
```
let n = 5
let i = 1
let fact = 1
while (i <= n) {
    fact *= i
    i++
}
console.log(fact);
```
## 8. Count Digits of a Number
## Problem:Given a number, count how many digits it has.
## Example:
## Input: 4567
## Output: 4
```
let n = 4567
let count = 0
while (n > 0) {

    n = Math.floor(n / 10)
    count++
}

console.log(count);
```

## 9. Count How Many Times a Digit Appears
## Problem:Given a number, count how many times digit 5 appears.
## Example:
## Input: 15545
## Output: 3
```
let n =  15545
let count = 0
while (n > 0) {
    let digit = n % 10
    if (digit === 5) {
        count++

    } n = Math.floor(n / 10)

}
console.log(count);
```

## 10. Reverse a Number
## Problem: Reverse a given number using while.
## Example:
## Input: 1234
## Output: 4321

```
let n = 1234
rn = 0
while (n > 0) {
    let digit = n % 10
    rn = rn * 10 + digit
    n = Math.floor(n / 10)
}
console.log(rn);
*/
/*
let i = 5;

while (i >= 0) {
    console.log(i);
    i--;
}
```
## 11. Check if the Given Number is Palindrome
## Problem:Check whether a given number is palindrome or not.

```
let n = 12321
let rn = 12321
if (n === rn) {
    console.log("Palindrome");
}
else { "not a palindrome" }
```

## 12. FizzBuzz Problem
## Problem Statement:Given a positive integer N, print numbers from 1 to N using the following rules:
## - If the number is divisible by 3, print "Fizz".
## - If the number is divisible by 5, print "Buzz".
## - If the number is divisible by both 3 and 5, print "FizzBuzz".
## - Otherwise, print the number itself.

## Example:
## Input:
## N = 15

## Output:
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz


```
let arr = []
let n = 15
let i = 1
while (i <= n) {
    if (i % 3 === 0 && i % 5 === 0) { arr.push("fizzBuzz") }
    else if (i % 3 === 0) { arr.push("fizz") }
    else if (i % 5 === 0) { arr.push("Buzz") }

    else { arr.push(i) }


    i++
}
console.log(arr);
```