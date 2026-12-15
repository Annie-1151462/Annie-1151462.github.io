# UVA 401 - Palindromes
## 解題思路 
判斷字串是否迴文(Palindrome) 與鏡像字串
1. 先建立一個字元對應表 `mirror` 陣列，記錄每個字元鏡像後的樣子
2. 用雙指標從字串頭尾往中間比對，
## 程式碼 :
```
#include <iostream>
#include <string>
using namespace std;

void buildMirror(char mirror[]) {
  for(int i = 0; i < 128; i++) {
   mirror[i] = ' ';
  }
  mirror['A'] = 'A';mirror['E'] = '3';mirror['H'] = 'H';mirror['I'] = 'I';mirror['J'] = 'L';
  mirror['L'] = 'J';mirror['M'] = 'M';mirror['O'] = 'O';mirror['S'] = '2';mirror['T'] = 'T';
  mirror['U'] = 'U';mirror['V'] = 'V';mirror['W'] = 'W';mirror['X'] = 'X';mirror['Y'] = 'Y';
  mirror['Z'] = '5';mirror['1'] = '1';mirror['2'] = 'S';mirror['3'] = 'E';mirror['5'] = 'Z';
  mirror['8'] = '8';
  }
int main() {
  char mirror[128];
  buildMirror(mirror);
  
  string s;
  while(cin >> s) {
   bool isPalin = true;
   bool isMirror = true;
   
   int l = 0; int r = s.length() - 1;
   while(l < r) {
    if(s[l] != s[r]){
      isPalin = false;
    }
    if(mirror[s[l]] != s[r]) {
      isMirror = false;
    }
    l++; r--;
   }
  if (!isPalin && !isMirror) {
            cout << s << " -- is not a palindrome.\n\n";
        } else if (isPalin && !isMirror) {
            cout << s << " -- is a regular palindrome.\n\n";
        } else if (!isPalin && isMirror) {
            cout << s << " -- is a mirrored string.\n\n";
        } else {
            cout << s << " -- is a mirrored palindrome.\n\n";
        }
  }
return 0;
}
```
