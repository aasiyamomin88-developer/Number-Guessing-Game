# Number-Guessing-Game
A minimalist, interactive command-line game built in C where the player tries to guess a randomly generated number within a specific range. This project demonstrates core programming fundamentals including conditional logic, loops, user input validation, and pseudo-random number generation.

\\Aasiya Momin\\
\\Computer Science Student\\

#include<stdio.h>
#include<stdlib.h>
#include<time.h>
int main()
{
    int secret, guess, attempts=0;
    secret=rand()%100+1;
    printf("=====================================\n");
    printf("Welcome to the Number Guessing Game!\n");
    printf("======================================\n");
    printf("I have selected a number between 1 and 100.\n");
    printf("Can you guess it?\n");
    do{
        printf("Enter your guess:");
        scanf("%d", &guess);
        if(guess!=1)
        {
            printf("Invalid input! Please enter a number between 1 and 100.\n");
            continue;
        }
        attempts++;
        if(guess<secret)
        {
            printf("Too Low! Try again.\n");
        }
        else if(guess>secret)
        {
            printf("Too High! Try again.\n");
        }
        else
        {
            printf("Congratulations! You guessed the number in %d attempts.\n", attempts);
        }
    }while(guess!=secret);
    return 0;
}
