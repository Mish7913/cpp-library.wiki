```cpp
#include <iostream>
#include "str.h"

int main (){
  std::string text = "Hello";
  
  // convert string to wstring.
  std::wstring wstr = str::str_to_wstr(text);
  std::wcout << wstr << std::endl;
  
}