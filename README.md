# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 03/11/2026
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>

int main(void) { int n; printf("Enter a decimal number: "); if (scanf("%d", &n) != 1) { printf("Invalid input.\n"); return 1; }

if (n == 0) {
    printf("Binary equivalent: 0\n");
    return 0;
}

/* Work with the magnitude; remember the sign separately */
unsigned int num = (n < 0) ? -(unsigned int)n : (unsigned int)n;

int bits[32];
int count = 0;

/* Repeatedly divide by 2; remainders (read in reverse) are the bits */
while (num > 0) {
    bits[count++] = num % 2;
    num /= 2;
}

printf("Binary equivalent: ");
if (n < 0) printf("-");
for (int i = count - 1; i >= 0; i--)
    printf("%d", bits[i]);
printf("\n");

return 0;
}
# Output:
<img width="702" height="130" alt="image" src="https://github.com/user-attachments/assets/47fe1478-5b86-4de6-a50f-e9e0be67919b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 03/11/2026
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:
**#include <stdio.h>

#define MAX 20

int main(void) { int a[MAX][MAX], r, c;

printf("Enter number of rows and columns: ");
if (scanf("%d %d", &r, &c) != 2 || r < 1 || c < 1 || r > MAX || c > MAX) {
    printf("Invalid size (1 to %d).\n", MAX);
    return 1;
}

printf("Enter the matrix elements:\n");
for (int i = 0; i < r; i++)
    for (int j = 0; j < c; j++)
        scanf("%d", &a[i][j]);

int found = 0;

for (int i = 0; i < r; i++) {
    /* Step 1: find the minimum of row i and where it is */
    int min = a[i][0], col = 0;
    for (int j = 1; j < c; j++) {
        if (a[i][j] < min) {
            min = a[i][j];
            col = j;
        }
    }

    /* Step 2: check whether that value is the maximum of its column */
    int isMax = 1;
    for (int k = 0; k < r; k++) {
        if (a[k][col] > min) {
            isMax = 0;
            break;
        }
    }

    if (isMax) {
        printf("Saddle point found: %d at position (row %d, column %d)\n",
               min, i + 1, col + 1);
        found = 1;
    }
}

if (!found)
    printf("No saddle point exists in the matrix.\n");

return 0;
}**
# Output:

<img width="721" height="227" alt="image" src="https://github.com/user-attachments/assets/b791bd88-72fd-4133-9c7c-2ac2a43c2bfb" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 03/11/2026
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:
#include <stdio.h> #include <string.h>

int main(void) { char str[1000];

printf("Enter a string: ");
if (fgets(str, sizeof(str), stdin) == NULL) {
    return 1;
}
str[strcspn(str, "\n")] = '\0';   /* remove trailing newline */

int len = strlen(str);

/* Swap characters from both ends moving toward the middle */
for (int i = 0, j = len - 1; i < j; i++, j--) {
    char temp = str[i];
    str[i] = str[j];
    str[j] = temp;
}

printf("Reversed string: %s\n", str);
return 0;
}
# Output:

<img width="715" height="107" alt="image" src="https://github.com/user-attachments/assets/251c6334-f11e-4307-964b-5fe758fad5bc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 03/11/2026
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
#include <stdio.h> #include <string.h>

int main(void) { char str[1000]; int freq[256] = {0};

printf("Enter a string: ");
if (fgets(str, sizeof(str), stdin) == NULL) {
    return 1;
}
str[strcspn(str, "\n")] = '\0';

/* Use each character's ASCII value as an index into the count array */
for (int i = 0; str[i] != '\0'; i++)
    freq[(unsigned char)str[i]]++;

printf("Character frequencies:\n");
for (int i = 0; i < 256; i++) {
    if (freq[i] > 0) {
        if (i == ' ')
            printf("' ' (space) : %d\n", freq[i]);
        else
            printf("'%c' : %d\n", i, freq[i]);
    }
}

return 0;
}
# Output:

<img width="668" height="362" alt="image" src="https://github.com/user-attachments/assets/f67129aa-fa9a-4a58-8a59-2016bc182d53" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 03/11/2026
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:
#include <stdio.h> #include <string.h>

#define MAX_WORDS 200 #define MAX_LEN 50

int main(void) { char str[2000]; char unique[MAX_WORDS][MAX_LEN]; int count = 0;

printf("Enter a string: ");
if (fgets(str, sizeof(str), stdin) == NULL) {
    return 1;
}
str[strcspn(str, "\n")] = '\0';

/* strtok splits the string into words separated by spaces/tabs */
char *word = strtok(str, " \t");
while (word != NULL && count < MAX_WORDS) {
    int duplicate = 0;

    /* Compare with every unique word stored so far */
    for (int i = 0; i < count; i++) {
        if (strcmp(unique[i], word) == 0) {
            duplicate = 1;
            break;
        }
    }

    if (!duplicate) {
        strncpy(unique[count], word, MAX_LEN - 1);
        unique[count][MAX_LEN - 1] = '\0';
        count++;
    }
    word = strtok(NULL, " \t");
}

printf("String with unique words: ");
for (int i = 0; i < count; i++) {
    printf("%s", unique[i]);
    if (i < count - 1) printf(" ");
}
printf("\n");

return 0;
}
# Output:

<img width="712" height="118" alt="image" src="https://github.com/user-attachments/assets/db4f2981-786a-49d7-bc85-e28760625936" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

