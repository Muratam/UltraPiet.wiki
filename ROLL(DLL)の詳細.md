- 例 Roll "user32" "MessageBoxA" "iCCui" [[0,"Hello","title",0]]


|識別| Cでの型 | Cでの別名 |
|:- | - | - |
|i   | int   | INT,LONG,BOOL,HANDLE | 


## re

| Pietでの型 | Cでの型 | Cでの別名 | C#での型 |
|:- | - | - | - |
| Number | int,long | INT,LONG,BOOL | int |


## re

|c   | char  | CHAR   |
|s   | short | SHORT  |
|u   | unsigned int   | UINT,DWORD,ULONG  |
|b   | unsigned char  | BYTE |
|w   | unsigned short | WORD |
|f   | float | FLOAT  |
|v   | void  | (返り値) |
|C   | const char* | LPSTR,LPWSTR (木を文字列として処理する場合。)| 
|N   | void* | HANDLE 新たにintptr_tとしてポインタを得る場合.(PietTreeの中身は更新される)|


- 返り値に v を指定した場合は返り値はありません。
- その他の場合はその返り値を返します。
- N の時は更新された値を得ます。
- 現在、帰り値の型はポインタは無効です。