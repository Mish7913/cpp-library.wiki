:octocat: [cpp-library](https://github.com/Mish7913/cpp-library/wiki) / [str.h](https://github.com/Mish7913/cpp-library/wiki/str.h) / **str::split_to_map**
###### str::split_to_map(std::string str, std::string sep);
> _Convert string to map using separator._

***
### :triangular_ruler: Parameters:
* **str** - _string to convert._
* **sep** - _string separator._

***
### :cherry_blossom: Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::string text = "Hello,Hi,Greetings,Hey";
	std::map <int, std::string> map = str::split_to_map(text, ",");
	std::cout << map[1] << std::endl; // Return:~ Hi | first of 0.
}
```
***