#include <iostream>
#include <string>
#include <vector>


using namespace std;


vector<unsigned long long> chash;



unsigned long long fibonacci(int n){
    if (n == 0)
        return 0;
    if (n == 1)
        return 1;
    if (chash[n] != -1){
        return chash[n];
    }
    chash[n] = fibonacci(n-1) + fibonacci(n-2);
    return chash[n];
}


int main(){
    
    int n;
    cout << "vvedite chislo n: ";
    cin >> n;

    chash.assign(n + 1, -1);
    
    cout << "f(" << n << ") = " << fibonacci(n) << endl;
    return 0;
}
