:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::wstr_to_str**
###### str::wstr_to_str( std::wstring wstr );
> _Convert multi byte wstring to string._

***
### :triangular_ruler: Parameters:
* **wstr** - _wstring to convert._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::wstring text = L"Χαίρετε";
	std::string str = str::wstr_to_str(text);
	std::cout << str << std::endl;
}
```
***