:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::find_replace**
###### str::find_replace(std::string str, std::string find_str, int pos = -1);
> _Replase find text in all multi byte string._

***
### :triangular_ruler: Parameters:
* **str** - _string in which you will search._
* **find_str** - _string to search for._
* **rep** - _replacement string._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hëllo World!!!";
	std::string str = str::find_replace(text, "World", "Friend");
	std::cout << str << std::endl; // Return:~ Hëllo Friend!!!
}
```
***