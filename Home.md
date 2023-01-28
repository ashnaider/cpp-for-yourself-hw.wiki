```
Author: ashnaider
Branch: hw-3
Commit: 3365ad527c97f4b7ab3e33a57f4d9cd18e4dccad
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Input`**
```
echo You spring fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -4,4 +4,6 @@

 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
-You, the clever STL guru that is not afraid of C++ error messages
+
+Here is your description:
+You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that is not afraid of C++ error messages

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Input`**
```
echo 1 1 1 | ./guessing_game
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,7 +1,6 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number: 
-Please provide the largest number: 
+Please provide the smallest number:
+Please provide the largest number:
 I've generated a number. Try to guess it!
-Please provide the next guess:
-You've done it! You guessed the number 1 in 1 guesses!
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess:
You've done it! You guessed the number 1 in 1 guesses!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
