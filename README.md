#include <iostream>
#include <string>
#include <cstdlib>   
#include <ctime> 


using namespace std;

void fun(int arr[], int size)
{
    for (int i = 0; i < size; i++)
    {
        int random = (rand() % 1000) + 1;
        arr[i] = random;
    }
}

bool isPrime(int n)
{
    if (n <= 1) 
    {
        return false;
    }
    for (int i = 2; i < n; i++) 
    {
        if (n % i == 0) 
        {
            return false;
        }
    }
    return true;
}

int main()
{
    int size;
    cin >> size;      
    srand(time(0));
    int error[size];
    fun(error, size);
    for (int i = 0; i < size; i++)
    {
        cout << error[i] << " " << endl;
        if (isPrime(error[i]) == 1){
            cout << "chislo: " << error[i] << " - prostoe" << endl;}

       
            
        
    }
}
# vicheslenie-chisla-fibonachi
