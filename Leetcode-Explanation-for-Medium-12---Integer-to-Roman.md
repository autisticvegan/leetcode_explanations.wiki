
Picture for helping explanation:

![](https://i.imgur.com/UoOft97.png)

Algorithm:
Use arrays to store the Roman digit representations, separated by thousands, hundreds, tens, and ones.  For a number, step down through each array, using modulo to find the Roman numerals you want.  For the thousands, you would divide by one thousand, for the hundreds, you would divide by one hundred, etc.  Don't forget to include a blank space at the front of each array because in Roman representation there is no 0.

C++ code:

```
class Solution {
public:
    std::string intToRoman(int num) {
        
        std::vector<std::string> thousands{"", "M", "MM", "MMM", "MMMM"};
        std::vector<std::string> hundreds{"", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM" };
        std::vector<std::string> tens{"", "X", "XX", "XXX", "XL", "L", "LX", "LXX", "LXXX", "XC"};
        std::vector<std::string> ones{"", "I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX"};
        
        std::string returnValue;
        
        ret += thousands[num/1000];
        ret += hundreds[(num/100) % 10];
        ret += tens[(num/10)  % 10];
        ret += ones[num%10];
        
        return returnValue;
        
    }
};
```

Edge cases: This problem is pretty straightforward and there are not really any interesting edge cases.  You could check for invalid input by making sure the number is positive and within the bounds.

Space complexity: O(1) - There is a constant amount of storage required for the lookup tables.

Time complexity: O(1) - Given the constant bounds and lookup tables, it is O(1).

Follow-up Questions:
How would we check for invalid input?
How would you do this in reverse?
