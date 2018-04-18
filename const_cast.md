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
- 原因：  
  没有找到准确的原因。猜想可能是这样的。  
  当参数为char *时，编译器认为这个参数是可以改变的。当传入const char *这个参数就不可以改变了，编译器认为-----不中吧。
  反过来当参数为const char *的时候，编译器认为这个变量不可改变，即使传入char *的时候也是没问题的啊。  



