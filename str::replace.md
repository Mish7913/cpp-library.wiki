:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::replace**
###### str::replace( std::string str, int pos, int len, std::string rep );
> _Replaces the portion of the multi byte string that begins at character pos and spans len characters._

***
### :triangular_ruler: Parameters:
* **str** - _string with which you will work._
* **pos** - _position of the first character to be replaced._
* **len** - _number of characters to include in the substring (if the string is shorter, as many characters as possible are used)._
* **rep** - _replacement string._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hello World!!!";
	std::string str = str::replace(text, 6, 5, "Friend");
	std::cout << str << std::endl; // Return:~ Hello Friend!!!
}
```
***