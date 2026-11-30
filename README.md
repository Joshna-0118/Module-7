# Module-7

## Name: Joshna.M
## Reference No: 212225230118

# EXP NO: 1
# C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE

# Aim
To write a C program using an array of structures to check vaccine eligibility for persons above 6 years of age.

# Algorithm
1. Include the header file stdio.h.
2. Define a structure eligible with age and name as members.
3. Declare an array of structures to store person details.
4. Read the number of persons.
5. Input the name and age of each person.
6. Check whether the person's age is greater than 6.
7. If age is greater than 6, print "Vaccine Eligibility: Yes"; otherwise, print "Vaccine Eligibility: No".
8. Display the person's name and age.
9. Return 0.

# Program
```
#include <stdio.h>

struct eligible
{
    int age;
    char n[50];
};

int main()
{
    struct eligible e[10];
    int i, num;

    printf("Enter number of persons: ");
    scanf("%d", &num);

    for(i = 0; i < num; i++)
    {
        printf("\nEnter name: ");
        scanf("%s", e[i].n);

        printf("Enter age: ");
        scanf("%d", &e[i].age);

        printf("Name: %s\n", e[i].n);
        printf("Age: %d\n", e[i].age);

        if(e[i].age > 6)
            printf("Vaccine Eligibility: Yes\n");
        else
            printf("Vaccine Eligibility: No\n");
    }

    return 0;
}
```
# Output

<img width="823" height="461" alt="image" src="https://github.com/user-attachments/assets/aaca0eec-92fa-4e21-b970-cf793835cd97" />

# Result:
Thus, the C program using an array of structures to check vaccine eligibility was executed successfully.

# EXP NO: 2
# C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION

# Aim
To write a C program for passing a structure as a function argument and returning a structure from a function.

# Algorithm
1. Include the header file stdio.h.
2. Define a structure numbers with two integer members a and b.
3. Declare a function add() that accepts a structure as an argument.
4. Add the values of a and b inside the function.
5. Store the result in another structure variable.
6. Return the structure from the function.
7. Read two numbers from the user.
8. Call the add() function and display the returned result.
9. Return 0.

# Program
```
#include <stdio.h>
struct numbers
{
    int a, b, sum;
};
struct numbers add(struct numbers n)
{
    n.sum = n.a + n.b;
    return n;
}
int main()
{
    struct numbers n;

    printf("Enter two numbers: ");
    scanf("%d %d", &n.a, &n.b);
    n = add(n);
    printf("Sum = %d\n", n.sum);

    return 0;
}
```
# Output

<img width="614" height="203" alt="image" src="https://github.com/user-attachments/assets/0feefbe2-220a-419c-ad9a-a6ba76033589" />

# Result
Thus, the C program for passing a structure as a function argument and returning a structure from a function was executed successfully.

# EXP NO: 3
# C PROGRAM TO READ A FILE NAME FROM USER AND WRITE THAT FILE USING FOPEN()

# Aim
To write a C program to read a file name from the user and create a file using fopen().

# Algorithm
1. Include the header file stdio.h.
2. Declare a file pointer and a character array to store the file name.
3. Read the file name from the user.
4. Open the file using fopen() in write mode.
5. Check whether the file is opened successfully.
6. If successful, display a success message.
7. Close the file using fclose().
8. Display a message indicating that the file is closed.
9. Return 0.

# Program
```
#include <stdio.h>
int main()
{
    FILE *p;
    char name[50];
    printf("Enter file name: ");
    scanf("%49s", name);
    p = fopen(name, "w");
    if(p == NULL)
    {
        printf("File creation failed");
        return 1;
    }
    printf("File opened successfully\n");
    fclose(p);
    printf("File closed successfully\n");
    return 0;
}
```
# Output

<img width="576" height="212" alt="image" src="https://github.com/user-attachments/assets/cab9f084-cb6a-4e54-93e4-3bf5607e54b2" />

# Result
Thus, the C program to read a file name from the user and create a file using fopen() was executed successfully.

# EXP NO: 4
# C PROGRAM TO READ A FILE NAME FROM USER, WRITE THAT FILE AND INSERT TEXT INTO THAT FILE

# Aim
To write a C program to read a file name from the user, create the file, and insert text into it.

# Algorithm
1. Include the header file stdio.h.
2. Declare a file pointer and character arrays for the file name and text.
3. Read the file name and number of strings from the user.
4. Open the file using fopen() in write mode.
5. Check whether the file is opened successfully.
6. Use a loop to read strings from the user.
7. Write each string into the file using fputs().
8. Close the file using fclose().
9. Display a success message.
10. Return 0.
    
# Program
```
#include <stdio.h>
int main()
{
    FILE *p;
    char name[50], text[100];
    int num, i;
    printf("Enter file name: ");
    scanf("%49s", name);
    printf("Enter number of strings: ");
    scanf("%d", &num);
    p = fopen(name, "w");
    if(p == NULL)
    {
        printf("File opening failed");
        return 1;
    }
    printf("File opened successfully\n");
    getchar();
    for(i = 0; i < num; i++)
    {
        printf("Enter string %d: ", i + 1);
        fgets(text, sizeof(text), stdin);
        fputs(text, p);
    }
    fclose(p);
    printf("Data added successfully\n");
    return 0;
}
```
# Output

<img width="829" height="284" alt="image" src="https://github.com/user-attachments/assets/ca87b297-3128-4d06-a7f4-49a6fd3de15d" />

# Result
Thus, the C program to create a file and insert text into it was executed successfully.

# EXP NO: 5
# C PROGRAM TO DISPLAY STUDENT DETAILS USING STRUCTURE

# Aim
To write a C program to dynamically allocate memory for storing subject names and marks, display the details, and free the allocated memory.

# Algorithm
1. Include the header files stdio.h and stdlib.h.
2. Define a structure student with subject name and marks.
3. Read the number of subjects from the user.
4. Allocate memory dynamically using malloc().
5. Check whether memory allocation is successful.
6. Read the subject name and marks using a loop.
7. Display the subject names and marks.
8. Release the allocated memory using free().
9. Return 0.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct student
{
    char name[50];
    int marks;
};
int main()
{
    struct student *s;
    int n, i;
    printf("Enter number of subjects: ");
    scanf("%d", &n);
    s = (struct student *)malloc(n * sizeof(struct student));
    if(s == NULL)
    {
        printf("Memory allocation failed");
        return 1;
    }
    for(i = 0; i < n; i++)
    {
        printf("\nEnter subject name: ");
        scanf("%49s", s[i].name);

        printf("Enter marks: ");
        scanf("%d", &s[i].marks);
    }
    printf("\nStudent Details\n");
    for(i = 0; i < n; i++)
    {
        printf("\nSubject: %s", s[i].name);
        printf("\nMarks: %d\n", s[i].marks);
    }
    free(s);
    return 0;
}
```
# Output

<img width="765" height="495" alt="image" src="https://github.com/user-attachments/assets/712a0616-c679-4449-b082-5bdaf2fd027a" />

# Result
Thus, the C program to dynamically allocate memory using structures, display subject details, and free the allocated memory was executed successfully.
