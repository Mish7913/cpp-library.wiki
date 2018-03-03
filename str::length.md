:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::length**
###### str::length( std::string str );
> _Returns the length of the multi byte string._

***
### :triangular_ruler: Parameters:
* **str** - _string in which you want to know the length._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hëllo World!!!";
	int len = str::length(text);
	std::cout << len << std::endl; // Return:~ 14
}
```
***