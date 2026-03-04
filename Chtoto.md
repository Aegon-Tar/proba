# proba
&amp;&amp;&amp;
using namespace std;

int main()
{
	setlocale(LC_ALL, "Russian");
	int a = 0;
	int b = 0;
	cout << "Введите первое число: " << endl;
	cin >> a; 
	cout << "Введите второе число: " << endl;
	cin >> b;
	int c = a * b;
	cout << "Произведение ваших числе равно: " << c << endl;
	int d = c * a;
	cout << "Теперь умножаем это число на первое и будет: " << d << endl;
	int n = c * b;
	cout << "Ну и на второе: " << n << endl;
	cout << "Ну и зачем мы это делали? Сам не знаю." << endl;
}
