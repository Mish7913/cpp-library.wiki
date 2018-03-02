:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::substr**
###### str::substr( std::string str, int pos, int len );
> _Returns a portion of the string from a multi byte string._

***
### :triangular_ruler: Parameters:
* **str** - _string with which you will work._
* **pos** - _position of the first character to be copied as a substring._
* **len** - _number of characters to include in the substring (if the string is shorter, as many characters as possible are used)._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hello";
	std::string str = str::substr(text, 0, 1); // Return:~ H
	std::cout << str << std::endl;
}
```
***