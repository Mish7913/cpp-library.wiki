**Library for working with multi byte string.**

## Member Functions:

### str::str_to_wstr
str::str_to_wstr( std::string str ); _Convert multi byte string to wstring._

***
Example:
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
***
### str::wstr_to_str
str::wstr_to_str( std::wstring wstr ); _Convert multi byte wstring to string._

***
Example:
```cpp
#include <iostream>
#include "str.h"

int main (){
	std::wstring text = "Χαίρετε";
	std::string wstr = str::wstr_to_str(text);
	std::cout << str << std::endl;
}
```
***