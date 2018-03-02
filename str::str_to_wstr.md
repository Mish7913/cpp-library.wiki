:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::str_to_wstr**
###### str::str_to_wstr( std::string str );
> _Convert multi byte string to wstring._

***
### :triangular_ruler: Parameters:
* **str** - _string to convert._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Χαίρετε";
	std::wstring wstr = str::str_to_wstr(text);
	std::wcout << wstr << std::endl;
}
```
***