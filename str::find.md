:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::find**
###### str::find(std::string str, std::string find_str, int pos = -1);
> _Returns a position of the first character from the search text of the multi byte string.._

***
### :triangular_ruler: Parameters:
* **str** - _string in which you will search._
* **find_str** - _string to search for._
* **pos** - _position of the first character in the string to be considered in the search._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hëllo World!!!";
	int pos = str::find(text, "W", -1);
	std::cout << pos << std::endl; // Return:~ 6
}
```
***