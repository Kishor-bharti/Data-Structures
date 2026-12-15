```cpp
// Required import/header
#include <iostream>
#include <string>
using namespace std;

/*
A string in C++ (from <string>) is actually a class — not a simple array of characters like in C.
It allows dynamic size, easy manipulation, and powerful methods.
*/

int main() {
    // Declaration and assignment
    string s1 = "Hello"; // This is known as copy initialization
    string s2("World"); // This is known as direct initialization
    string s3{"C++"}; // This is known as direct-list initializaion
    string s4 = {"Language"}; // This is known as copy-list initialization

    /* Remember these four rules:
           1. Copy initialization: T a = x; — implicit conversions allowed, explicit constructors prohibited.
           2. Direct initialization: T a(x); — explicit constructors allowed.
           3. Direct-list initialization: T a{x}; — explicit constructors       allowed, narrowing prohibited.
           4. Copy-list initialization: T a = {x}; — explicit constructors prohibited, narrowing prohibited.

    */
    
    string s5 = s1 + " " + s2; // concatenation
    cout << s5; // Hello World


    // 🔹 Common String Methods

/*
    1. s.size() or s.length() // returns length // "hello".size() → 5
    2. s.empty() // checks if string is empty // "".empty() → true
    3. s.push_back(c) // add char to end  // "abc" → "abcx"
    4. s.pop_back() // remove last char // "hello" → "hell"
    5. s.substr(pos, len) // substring  // "abcdef".substr(2,3) → "cde"
    6. s.find(sub) // find substring index // "abcde".find("cd") → 2
    7. s.rfind(sub) // last occurrence  // "ababa".rfind("ba") → 3
    8. s.erase(pos, len) // erase part  // "abcdef".erase(2,2) → "abef"
    9. s.insert(pos, str) // insert substring  //"abcd".insert(2,"XYZ") → "abXYZcd"
    10. s.replace(pos, len, str) // replace part  // "abcd".replace(1,2,"XYZ") → "aXYZd"
    11. stoi(str) / stol() / stof() // convert to number // "123" → 123
    12. to_string(num) // number to string // 123 → "123
    13. reverse(s.begin(), s.end()) // reverse string  // "abc" → "cba"
*/

    // Check examples in this dir!

    // 🔹 String Iteration Styles
    string s = "hello";

    for (int i = 0; i < s.size(); i++)
        cout << s[i];   // index-based

    for (char c : s)
        cout << c;      // range-based

    // 🔹 String Comparison
    string a = "apple", b = "banana";
    cout << (a == b);   // false
    cout << (a < b);    // true (lexicographically)

    // 🧠 Pro Tip (LeetCode use)
/*
    - reverse, sort, find, and substr are used a lot.
    - Problems like:
        - “Longest Palindrome Substring”
        - “Reverse Words in a String”
        - “Valid Anagram”
        - “String Compression”
*/

}
```


## **Complete C++ String Cheat Sheet**

| Sno. | Operation        | Syntax                        | Purpose               |
|------| ---------------- | ----------------------------- | --------------------- |
|  1.  | Empty check      | `s.empty()`                   | Check if empty        |
|  2.  | Clear            | `s.clear()`                   | Remove everything     |
|  3.  | Size or Length   | `s.size()` or `s.length()`    | Get length            |
|  4.  | Add character    | `s.push_back('a')`            | Add at end            |
|  5.  | Remove character | `s.pop_back()`                | Remove last           |
|  6.  | Append or Concatenate | `s.append("str")` or `s += "str"` | Append string|
|  7.  | Insert           | `s.insert(pos, "str")`        | Insert string         |
|  8.  | Erase            | `s.erase(pos, len)`           | Remove characters     |
|  9.  | Replace          | `s.replace(pos, len, "str")`  | Replace characters    |
|  10. | Substring        | `s.substr(pos, len)`          | Extract substring     |
|  11. | String → int     | `stoi(s)`                     | Convert to integer    |
|  12. | Number → string  | `to_string(n)`                | Convert to string     |
|  13. | Uppercase        | `toupper(c)`                  | Convert character     |
|  14. | Lowercase        | `tolower(c)`                  | Convert character     |
|  15. | Sort             | `sort(s.begin(), s.end())`    | Sort characters       |
|  16. | Reverse          | `reverse(s.begin(), s.end())` | Reverse string        |
|  17. | First character  | `s.front()`                   | Get first character   |
|  18. | Last character   | `s.back()`                    | Get last character    |
|  18. | Find             | `s.find("str")`               | First occurrence      |
|  20. | Reverse find     | `s.rfind("str")`              | Last occurrence       |
|  21. | Access or Safe access | `s[i]` or `s.at(i)`      | Access character or Bounds-checked access |

> To Sort in descending, we have to use a custom comparator greater`<int>`() that requires to import `<functional>` header!

```cpp 
    std::sort(v.begin(), v.end(), std::greater`<int>`());
```
> This Lambda function also do the same thing without requiring `<functional>` header! 
```cpp 
    std::sort(v.begin(), v.end(),
        [](int a, int b) {
            return a > b;
        });
```

## **Header files to remember**

| Header        | Used for                             |
| ------------- | ------------------------------------ |
| `<string>`    | `string`, `stoi()`, `to_string()`    |
| `<algorithm>` | `sort()`, `reverse()`, `transform()` |
| `<cctype>`    | `toupper()`, `tolower()`, `isalpha()`, `isdigit()`, `isalnum()`     |
| `<iostream>`  | `cin`, `cout`, `cerr`                |

## Remember 
```cpp
// find() and rfind() return string::npos when no match is found. Always check before using the returned position.
#include<iostream>
#include<string>

int main(){
    std::string s = "Hello";
    s.find("xyz") == std::string::npos ? std::cout<<"\"xyz\" do not exists" : std::cout<<"\"xyz\" exists!"<<std::endl;


}
```

## Ask these Questions:

```txt
- is it s.empty() ? 
- if it's not, can we s.clear() them? 
- if it's not, what's it's s.size() || s.length() ?
- can we s.push_back('c') a char ? // Notice how it takes only 'c'  with single quotes, and not 'ch' or "ch" (these will throw error!)
- can we pop_back() a char ? // notice there's no input here!
- Can we s.append(" something") an str s? (which is same as s += " something") 
- can we s.insert(pos, "str") an str ? 
- can we s.erase(pos, len) an str of length len at pos?
- can we s.replace(pos, len, "str") a substr ?
- can we extract a s.substr(pos, len) ? // returns a new string, without modifing the original!
- can we change str to number, i.e., stoi("123") or stol("123L"), stoll("123LL"), stof("1.25f") or stod("12.5")?
- can we change number to str, i.e., to_string(123) ?
- can we make them uppercase, lowercase, capitalized ? // a bit complicated, but doable using toUpper(), and toLower() standalone functions of <cctype> header using transform() function of <algorigthm>
- can we sort(s.begin(), s.end()) for ascending or sort(s.begin(), s.end(), greater<char>()) for descending or reverse(s.begin(), s.end()) it?
- can we get the first and the last element of a string s, i.e., s.front(), or s.back() ? // s.begin() or s.end() are Iterators, not indices! (& getting first or last index is simple as int firstIndex = 0; & int lastIndex = s.size()-1;)
- can we s.find('c'  || "str") or s.rfind('c' || "str") a char 'c' or a string "str" in a string s ? 
Important: If the character or substring doesn't exist, these return string::npos, not -1.
if (s.find('z') == string::npos)
    cout << "Not found"; 
- can we access the i-th element, i.e., s[i]?
```