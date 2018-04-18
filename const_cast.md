当函数的参数为const char *这样子的调用时传入char *或者const char *都是没有问题的  
但是，当函数的参数为char *时，传入const char *是不行的。


<pre>
#include <boost/thread/thread.hpp>
#include <iostream>
using namespace std;

void display(char *str)
{
	cout << str << endl;
}

int main()
{

	const char *str = "fuck";

	char *p = const_cast<char *>(str);    // 注释掉这一行程序报错

	display(p);


	cin.ignore();
	return 0;
}
</pre>