##1. Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.
##code:
```
#include <stdio.h>
int main()
{
    int a[10][10], r, c, i, j;

    scanf("%d %d",&r,&c);

    for(i=0;i<r;i++)
        for(j=0;j<c;j++)
            scanf("%d",&a[i][j]);

    for(i=0;i<r;i++)
    {
        for(j=0;j<c;j++)
        {
            if(a[i][j] < 0)
                break;
            printf("%d ",a[i][j]);
        }
    }
}
```

##output:
<img width="816" height="239" alt="image" src="https://github.com/user-attachments/assets/17abc7e0-17a7-4430-bdc6-76211e224aba" />


##2. Write a C program to print the numbers from 1 to 100 but avoid printing multiples of 3 and number containing digit 5(5,15,25,35,..). Use continue in the program.
##code:
```
#include <stdio.h>
int main()
{
    int i, temp;

    for(i=1;i<=100;i++)
    {
        if(i%3==0)
            continue;

        temp=i;
        while(temp>0)
        {
            if(temp%10==5)
                break;
            temp/=10;
        }

        if(temp>0)
            continue;

        printf("%d ",i);
    }
    return 0;
}
```


##output:
<img width="818" height="233" alt="image" src="https://github.com/user-attachments/assets/cd85d3de-d955-47ef-b3c4-3d9b982c7ede" />


##3. Write a C program that performs division of two user inputs and uses goto  to handle errors like division by zero or invalid input by redirecting control for re-entry.
##code:
```
#include <stdio.h>
int main()
{
    int a,b;

start:
    scanf("%d %d",&a,&b);

    if(b==0)
    {
        printf("Division by zero error\n");
        goto start;
    }

    printf("Result = %d",a/b);
    return 0;
}

```
##output:
<img width="817" height="197" alt="image" src="https://github.com/user-attachments/assets/b14844ea-fc77-4012-b28c-b1895d6e2c48" />


##4. Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits the program using return if the user enters -1.
##code:
```
#include <stdio.h>
int main()
{
    int guess, num = 7;

    while(1)
    {
        scanf("%d",&guess);

        if(guess == -1)
            return 0;

        if(guess == num)
        {
            printf("Correct Guess");
            break;
        }
        else
            printf("Wrong Guess\n");
    }
    return 0;
}

```
##output:
<img width="815" height="245" alt="image" src="https://github.com/user-attachments/assets/6a57a5b6-6f43-42e4-a214-527adc630e1e" />


##5. Write a C program that iterates through an array and, within a loop, uses continue  to skip negative elements, break when a zero is encountered, and return to exit the program if an element greater than 100 is found, then print the resulting behavior for the array {10, -5, 20, 0, 150, 30}.
##code:
```
#include <stdio.h>
int main()
{
    int a[] = {10, -5, 20, 0, 150, 30};
    int i;

    for(i=0;i<6;i++)
    {
        if(a[i] < 0)
            continue;

        if(a[i] == 0)
            break;

        if(a[i] > 100)
            return 0;

        printf("%d ",a[i]);
    }
    return 0;
}
```
##output:
<img width="822" height="165" alt="image" src="https://github.com/user-attachments/assets/3888a4f9-2c32-448b-93c4-5f3a308d6641" />


