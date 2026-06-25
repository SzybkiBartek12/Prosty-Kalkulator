# Prosty-Kalkulator
Prosty Kalkulator - nie działają polecenia z liczbami dziesietnymi
#include <iostream>
#include <cmath>

using namespace std;

int main(){
	while (true) {
		double a, b;
		char c;
		cout << "Wpisz pierwsza liczbe \n";
		cin >> a;
		cout << "Wpisz druga liczbe \n";
		cin >> b;
		cout << "Co chcesz zrobic z liczbami? \n";
		cin >> c;

		if (c == '/'){
			cout << "Twoja liczba to \n"<< a/b << endl;
		}
		if (c == '*'){
			cout << "Twoja liczba to \n" << a*b << endl;
		}
		if (c == '-'){
			cout << "Twoja liczba to \n" << a-b << endl;
		}
		if (c== '+'){
			cout << "Twoja liczba to \n" << a+b << endl;
		}
	}

return 0;
}
