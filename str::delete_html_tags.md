:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::delete_html_tags**
###### str::delete_html_tags( std::string str, int mode = 0 );
> _Delete HTML Tags in the multi byte string._

***
### :triangular_ruler: Parameters:
* **str** - _string in which you want to know the length._
* **mode** - _0 = delete only html tags. 1 = delete html tags with inside text._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hëllo <b>World</b>!!!";

	std::string str = str::delete_html_tags(text);
	std::cout << str << std::endl; // Return:~ Hëllo World!!!

	std::string str = str::delete_html_tags(text, 1);
	std::cout << str << std::endl; // Return:~ Hëllo !!!
}
```
***