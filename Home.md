This is the trim function in c++
`#include <iostream>
using namespace std;

string trim(string input);

int main()
{
    string userInput;
    cout << "Please input something:\n";
    getline(cin, userInput);
    cout << "Trim:\n" << trim(userInput);
    return 0;
}

string trim(string input)
{
    int len = input.length();
    string trimed = "";
    for (int i=0; i<len; i++)
    {
        if (input[i] == 32)
        {
            if(input[i+1] != 32){
            trimed += input[i];
            continue;
            }
        }
        else {trimed += input[i];}
    }
    int len2 = trimed.length();
    string fullTrimed = "";
    if (trimed[0] == 32 || trimed[len2-1] == 32)
    {
        if(trimed[0] == 32 && trimed[len2-1] != 32)
            for (int j=1; j<len2; j++)
                fullTrimed += trimed[j];
        else if(trimed[0] == 32 && trimed[len2-1] == 32)
            for (int j=1; j<len2-1; j++)
                fullTrimed += trimed[j];
        else
            for (int j=0; j<len2-1; j++)
                fullTrimed += trimed[j];

        return fullTrimed;
    }else{
    return trimed;
    }
}
`