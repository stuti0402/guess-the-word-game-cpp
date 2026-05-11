#include <iostream>
#include <string>
using namespace std;

int main()
{
    cout << "=========== GUESS THE WORD GAME ===========" << endl;

    char guess;
    int score = 0;

    // ---------------- COUNTRY ----------------
    cout << "\nCategory : Country" << endl;
    cout << "Word : _ N D I A" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'I' || guess == 'i')
    {
        cout << "Correct!" << endl;
        cout << "Word is : INDIA" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : INDIA" << endl;
    }

    // ---------------- FRUIT ----------------
    cout << "\nCategory : Fruit" << endl;
    cout << "Word : M _ N G O" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'A' || guess == 'a')
    {
        cout << "Correct!" << endl;
        cout << "Word is : MANGO" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : MANGO" << endl;
    }

    // ---------------- THING ----------------
    cout << "\nCategory : Thing" << endl;
    cout << "Word : C _ A I R" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'H' || guess == 'h')
    {
        cout << "Correct!" << endl;
        cout << "Word is : CHAIR" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : CHAIR" << endl;
    }

    // ---------------- VEGETABLE ----------------
    cout << "\nCategory : Vegetable" << endl;
    cout << "Word : P O T A T _" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'O' || guess == 'o')
    {
        cout << "Correct!" << endl;
        cout << "Word is : POTATO" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : POTATO" << endl;
    }

    // ---------------- SEASON ----------------
    cout << "\nCategory : Season" << endl;
    cout << "Word : W I N T _ R" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'E' || guess == 'e')
    {
        cout << "Correct!" << endl;
        cout << "Word is : WINTER" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : WINTER" << endl;
    }

    // ---------------- STATE OF INDIA ----------------
    cout << "\nCategory : State of India" << endl;
    cout << "Word : G O _" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'A' || guess == 'a')
    {
        cout << "Correct!" << endl;
        cout << "Word is : GOA" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : GOA" << endl;
    }

    // ---------------- GAME ----------------
    cout << "\nCategory : Game" << endl;
    cout << "Word : C R I C _ E T" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'K' || guess == 'k')
    {
        cout << "Correct!" << endl;
        cout << "Word is : CRICKET" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : CRICKET" << endl;
    }

    // ---------------- BIRD ----------------
    cout << "\nCategory : Bird" << endl;
    cout << "Word : P A _ R O T" << endl;

    cout << "Guess Missing Letter : ";
    cin >> guess;

    if (guess == 'R' || guess == 'r')
    {
        cout << "Correct!" << endl;
        cout << "Word is : PARROT" << endl;
        score++;
    }
    else
    {
        cout << "Wrong Guess!" << endl;
        cout << "Correct Word : PARROT" << endl;
    }

    // ---------------- FINAL SCORE ----------------
    cout << "\n=========== GAME FINISHED ===========" << endl;

    cout << "\nYour Final Score : " << score << " / 8" << endl;

    if(score >= 6)
    {
        cout << "\nCongratulations! You Won the Game!" << endl;
    }
    else
    {
        cout << "\nBetter Luck Next Time!" << endl;
    }

    return 0;
}
