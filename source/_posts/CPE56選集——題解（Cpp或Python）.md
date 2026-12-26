---
title: CPE56 選集——題解（C++ 或 Python）
categories:
  - 筆記與教學
  - 程式
  - 競程
tags:
  - 筆記
  - 題解
  - 程式
  - 競程
  - CPE56選集
  - CPE
  - C++
  - Python
math: true
mermaid: false
hide: true
date: 2026-11-11 14:00:44
excerpt: CPE56 選集的 C++ 或 Python 題解
---

> 題目來源：[CPE56 選集](https://cpe.mcu.edu.tw/cpelist.php)
>
> （以下亦會附上每一題的題目和 ZeroJudge 連結，方便自行測評）
>
> 題解以「方便」為主，因此主要使用 C++，但若 Python 能明顯更方便解題，則改用 Python

## 輸入格式

### TEX Quotes

> [UVa00272](https://onlinejudge.org/external/2/272.pdf)、[ZeroJudge c007](https://zerojudge.tw/ShowProblem?problemid=c007)

這題應該是沒什麼難度，直接設一個 `flag` 用來記錄現在換到哪一種 quote 了即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    bool flag = false;
    string s;
    while (getline(cin, s)) {
        for (char& c : s) {
            if (c == '"' && !flag) {
                cout << "``";
                flag = true;
            }
            else if (c == '"' && flag) {
                cout << "''";
                flag = false;
            }
            else {
                cout << c;
            }
        }
        cout << '\n';
    }
}
```

### Dates

> [UVa11356](https://onlinejudge.org/external/113/11356.pdf)、ZeroJudge：未查得對應題號

只能說，Python 無恥但有用，尤其遇到日期題時。

```python
from datetime import datetime, timedelta

for i in range(1, int(input()) + 1):
    d = datetime.strptime(input(), "%Y-%B-%d")
    k = int(input())

    d += timedelta(days=k)

    print(f"Case {i}: {d.strftime('%Y-%B-%d')}")
```

### Molar mass

> [UVa01586](https://onlinejudge.org/external/15/1586.pdf)、[ZeroJudge m042](https://zerojudge.tw/ShowProblem?problemid=m042)

這題主要難點應該在如何區分數字和英文字母，檢查數字的部分可以用內建函式 `isdigit()` 配合 `peek()`。

```cpp
#include <bits/stdc++.h>
using namespace std;

const map<char, double> M = {{'C', 12.01}, {'H', 1.008}, {'O', 16.0}, {'N', 14.01}};

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;

    while (T--) {
        double ans = 0.0;
        int tmp;
        char c;

        string s;
        cin >> s;
        stringstream ss(s);

        while (ss >> c) {
            tmp = 1;

            if (isdigit(ss.peek())) ss >> tmp;
            ans += M.at(c) * tmp;
        }

        cout << fixed << setprecision(3) << ans << '\n';
    }
}
```

### Polynomial Showdown

> [UVa00392](https://onlinejudge.org/external/3/392.pdf)、[ZeroJudge c060](https://zerojudge.tw/ShowProblem?problemid=c060)

這題一樣屬於是不難但麻煩的題，我喜歡把比較麻煩的功能提出來寫成函式，例如這題就很適合把「印出符合格式的式子」這一功能單拿出來寫成函式。

```cpp
#include <bits/stdc++.h>
using namespace std;

void pt(int i, int n, bool& first) {
    if (!n) return;

    if (!first) {
        if (n < 0) cout << '-';
        first = true;
    }
    else {
        cout << (n < 0 ? " - " : " + ");
    }

    if (i == 0 || abs(n) != 1) cout << abs(n);

    if (i > 0) {
        cout << 'x';
        if (i > 1) cout << '^' << i;
    }
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n) {
        bool first = false;
        int i = 8;
        pt(i, n, first);
        while (i--) {
            cin >> n;
            pt(i, n, first);
        }
        if (!first) cout << 0;
        cout << '\n';
    }
}
```

## 字串字元

### One-Two-Three

> [UVa12289](https://onlinejudge.org/external/122/12289.pdf)、[ZeroJudge a466](https://zerojudge.tw/ShowProblem?problemid=a466)

這題考的是如何在錯一個字母（但長度必對）的情況下，區分出「one」、「two」、「three」這三個詞。「three」最好區分了，畢竟只有它長度是 5；至於「one」，只有三個字母，相當短，我們直接暴力試這三個字母有沒有對其中兩個即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false), cin.tie(0);

    int n;
    cin >> n;
    while (n--) {
        string s;
        cin >> s;
        if (s.size() == 5) cout << 3 << '\n';
        else if (((s[0] == 'o') + (s[1] == 'n') + (s[2] == 'e')) > 1) cout << 1 << '\n';
        else cout << 2 << '\n';
    }
}
```

### Decoding

> [UVa11541](https://onlinejudge.org/external/115/11541.pdf)、[ZeroJudge e208](https://zerojudge.tw/ShowProblem?problemid=e208)

和上面化學表達式那題有著異曲同工之妙，都是要區分字元和整數，不過這次我們可以選擇一個更暴力的作法，因為數字一定在前，字元在後，我們可以用 `cin` 讀整數時只會讀到非整數字元的特性，依序讀入數字和字元，再用 `string()` 來印出符合長度的字元。

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    for (int i = 1; i <= T; ++i) {
        cout << "Case " << i << ": ";

        string s;
        cin >> s;
        stringstream ss(s);
        int n;
        char c;

        while (ss >> c >> n) cout << string(n, c);
        cout << '\n';
    }
}
```

### Scrolling Sign

> [UVa11576](https://onlinejudge.org/external/115/11576.pdf)、[ZeroJudge n683](https://zerojudge.tw/ShowProblem?problemid=n683)

這題確實看起來複雜了不少，但其實因為資料量夠小，我們可以選擇暴力枚舉，先令答案為 $k$，後面再暴搜可以合併的部分，並扣掉長度，就是最後的答案。

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    cin >> n;
    while (n--) {
        int k, w;
        string a = "", b;
        cin >> k >> w >> a;
        int ans = k;
        --w;

        while (w--) {
            cin >> b;
            for (int i = k; i >= 0; --i)
                if (a.substr(k - i, i) == b.substr(0, i)) {
                    ans += k - i;
                    a = b;
                    break;
                }
        }
        cout << ans << '\n';
    }
}
```

### Find The Telephone

> [UVa10921](https://onlinejudge.org/external/109/10921.pdf)、[ZeroJudge d670](https://zerojudge.tw/ShowProblem?problemid=d670)

把表 Hardcore 建好之後，逐字處理即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

const map<char, int> M = {{'A', 2}, {'B', 2}, {'C', 2}, {'D', 3}, {'E', 3}, {'F', 3}, {'G', 4}, {'H', 4}, {'I', 4},
                          {'J', 5}, {'K', 5}, {'L', 5}, {'M', 6}, {'N', 6}, {'O', 6}, {'P', 7}, {'Q', 7}, {'R', 7},
                          {'S', 7}, {'T', 8}, {'U', 8}, {'V', 8}, {'W', 9}, {'X', 9}, {'Y', 9}, {'Z', 9}};

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    string s;
    while (cin >> s) {
        for (char& i : s) {
            if ('A' <= i && i <= 'Z') cout << M.at(i);
            else cout << i;
        }
        cout << '\n';
    }
}
```

## 日期時間

### Mirror Clock

> [UVa11650](https://onlinejudge.org/external/116/11650.pdf)、[ZeroJudge j056](https://zerojudge.tw/ShowProblem?problemid=j056)

這題看起來就比較抽象一點了，思考時大概只能用「瞪眼法」（即列一點例子出來，再觀察能不能通靈到規律），以這題為例，就可以列出幾種真實和鏡像時間的對照了。

這題正確的處理方式，是先把時間轉轉換成分鐘後再進行處理，又因為時鐘每 12 小時（即 720 分鐘）循環一次，故可列出公式 $R=(720-T) \mod 720$，計算後，再把時間（小時、分鐘）還原回去即可，只要記得特別注意 0 點 = 12 點，要記得轉換。

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    char _;
    pair<int, int> t;
    cin >> T;

    while (T--) {
        cin >> t.first >> _ >> t.second;

        int ttl = (t.first % 12) * 60 + t.second;
        int mir = (720 - ttl) % 720;

        t = {mir / 60, mir % 60};
        if (t.first == 0) t.first = 12;

        cout << setfill('0') << setw(2) << t.first << ':' << setw(2) << t.second << '\n';
    }
}
```

### Cancer or Scorpio

> [UVa11947](https://onlinejudge.org/external/119/11947.pdf)、[ZeroJudge e680](https://zerojudge.tw/ShowProblem?problemid=e680)

~~依舊老話一句，時間處理用 Python 就是不講道理。~~總之就是利用 `datetime.datetime` 以及 `datetime.timedelta` 來算出時間差後，再判斷星座即可。

```python
from datetime import datetime, timedelta

SIGN = [
    'capricorn', 'aquarius', 'pisces', 'aries', 'taurus',
    'gemini', 'cancer', 'leo', 'virgo', 'libra',
    'scorpio', 'sagittarius', 'capricorn',
]
BEGIN = [0, 21, 20, 21, 21, 22, 22, 23, 22, 24, 24, 23, 23]

for i in range(1, int(input()) + 1):
    d = datetime.strptime(input(), '%m%d%Y')
    d += timedelta(days=280)

    m = d.month
    sign = SIGN[m] if d.day >= BEGIN[m] else SIGN[m - 1]

    print(f'{i} {d.strftime("%m/%d/%Y")} {sign}')

```

### How old are you?

> [UVa11219](https://onlinejudge.org/external/112/11219.pdf)、[ZeroJudge d041](https://zerojudge.tw/ShowProblem?problemid=d041)

這題唯一要注意的就是：還沒過完完整一年時，要記得扣掉一年。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    cin >> n;
    for (int i = 1; i <= n; ++i) {
        cout << "Case #" << i << ": ";

        int m, y, d, M, Y, D;
        char _;
        cin >> d >> _ >> m >> _ >> y >> D >> _ >> M >> _ >> Y;

        if (y < Y || (y == Y && m < M) || (y == Y && m == M && d < D)) {
            cout << "Invalid birth date\n";
            continue;
        }

        int age = y - Y;
        if (m < M || (m == M && d < D)) --age;

        if (age > 130) cout << "Check birth date\n";
        else cout << age << '\n';
    }
}
```

### Counting Chaos

> [UVa11309](https://onlinejudge.org/external/113/11309.pdf)、[ZeroJudge d048](https://zerojudge.tw/ShowProblem?problemid=d048)

在我的寫法中，已經明確拆開了「加時間」和「判斷迴文」兩種函式，主要的概念就是把「時間」換成「四位數字」後再判斷迴文比較方便，自行理解一下應該不難。

```cpp
#include <bits/stdc++.h>
using namespace std;

bool pal(int n) {
    int a = 0, b = n;
    while (n) {
        a = a * 10 + n % 10;
        n /= 10;
    }
    return a == b;
}

int add_time(int n) {
    int h = n / 100, m = n % 100;
    m++;
    if (m == 60) {
        m = 0;
        h++;
    }
    return (h % 24) * 100 + m;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n, h, m, t;
    char _;
    cin >> n;
    while (n--) {
        cin >> h >> _ >> m;
        t = 100 * h + m;
        t = add_time(t);
        while (!pal(t)) t = add_time(t);
        cout << setfill('0') << setw(2) << t / 100 << ':' << setw(2) << t % 100 << '\n';
    }
}
```

## 算子運算

### Zapping

> [UVa12468](https://onlinejudge.org/external/124/12468.pdf)、[ZeroJudge a518](https://zerojudge.tw/ShowProblem?problemid=a518)

簡單來說，題目要求「從 $a$ 到 $b$ 的最短情況（$\mod 100$）」，做法上可以直接比較「直接移動」（$|a-b|$）與「沿反方向繞過循環邊界」（$100-|a-b|$）兩種情況的最小值。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int a, b;
    while (cin >> a >> b && (a != -1 || b != -1)) {
        int d = abs(a - b);
        cout << min(d, 100 - d) << '\n';
    }
}
```

### Primary Arithmetic

> [UVa10035](https://onlinejudge.org/external/100/10035.pdf)、[ZeroJudge c014](https://zerojudge.tw/ShowProblem?problemid=c014)

就暴力做逐位加法，再把有進位的次數記錄下來即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

void print(int n) {
    switch (n) {
        case 0:
            cout << "No carry operation.\n";
            break;
        case 1:
            cout << n << " carry operation.\n";
            break;
        default:
            cout << n << " carry operations.\n";
            break;
    }
}

int sol(int a, int b) {
    int ans = 0, c = 0;
    while (a || b || c) {
        if (a % 10 + b % 10 + c > 9) {
            ++ans;
            c = 1;
        }
        else c = 0;
        a /= 10;
        b /= 10;
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int a, b;
    while (cin >> a >> b && !(a == b == 0))
        print(sol(a, b));
}
```

### Is it multiple of 3?

> [UVa13178](https://onlinejudge.org/external/131/13178.pdf)、[ZeroJudge e612](https://zerojudge.tw/ShowProblem?problemid=e612)

先把 $1 \sim n$ 之間的數加起來，再判斷能不能被 3 整除即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T, n;
    cin >> T;
    while (T--) {
        cin >> n;
        int ans = 0;
        for (int i = 1; i <= n; ++i) ans += i;
        cout << ((ans % 3) ? "NO\n" : "YES\n");
    }
}
```

### Expanding Fractions

> [UVa00275](https://onlinejudge.org/external/2/275.pdf)、[ZeroJudge c084](https://zerojudge.tw/ShowProblem?problemid=c084)

如果看到這題後，就不知道如何下手的話，那你可以先用直式除法來玩幾個數字，並觀察規律。應該能觀察到幾點：

1. 每次要做一個數字時，都是拿上一輪的餘數 * 10，再繼續除。
2. 如果餘數 = 0，代表整除了。
3. 如果餘數前面就出現，表示進入循環了。

第三點大概是最難實作的，我們可以用一個 `vector` 記錄位置資訊，也就是 index 表示餘數本身，而值則是第一次出現餘數的位置，剩下的就好處理啦。

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n, m;
    while (cin >> n >> m && (n != 0 || m != 0)) {
        vector<int> pos(m, -1);

        int r = n, i = 0, cnt = 1;
        cout << '.';

        while (r != 0 && pos[r] == -1) {
            pos[r] = i++;

            r *= 10;
            cout << r / m;

            if (++cnt == 50) {
                cout << '\n';
                cnt = 0;
            }

            r %= m;
        }

        if (cnt != 0) cout << '\n';

        if (r == 0) cout << "This expansion terminates.\n";
        else cout << "The last " << i - pos[r] << " digits repeat forever.\n";
    }
}
```

## 質因倍數

### Count the factors

> [UVa10699](https://onlinejudge.org/external/106/10699.pdf)、[ZeroJudge d120](https://zerojudge.tw/ShowProblem?problemid=d120)

「質因數」顧名思義就是是質數的因數，我們可以把它們分開來想。質數的部分，我這裡選擇使用經典的「埃氏篩」，是一種相當高效的質數篩法（複雜度：$O(n \log\log n)$），~~會這樣寫其實是因為我還沒學會線性篩~~。而找因數，我則是比較暴力地直接搜尋 $2 \sim \sqrt n$，有一點需要注意，每當我們找到一個數 $i$ 符合質因數條件時，便可以把 $n$ 不斷除以 $i$，直到無法整除為止。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 1000005

bitset<MAXN> prime;

void init() {
    prime.set();
    prime[0] = prime[1] = false;

    for (int i = 2; i * i < MAXN; ++i)
        if (prime[i])
            for (int j = i * i; j < MAXN; j += i)
                prime[j] = false;
}

int f(int n) {
    int ans = 0;
    for (int i = 2; i * i <= n; ++i) {
        if (prime[i] && n % i == 0) {
            ++ans;
            while (n % i == 0)
                n /= i;
        }
    }
    if (n > 1) ++ans;
    return ans;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    init();
    int n;
    while (cin >> n && n != 0) cout << n << " : " << f(n) << '\n';
}
```

### Pi

> [UVa00412](https://onlinejudge.org/external/4/412.pdf)、[ZeroJudge c087](https://zerojudge.tw/ShowProblem?problemid=c087)

題目看似很複雜，其實一看數值限制都不算太大，因此你可以大膽相信它的做法一定有點小暴力，我們可以直接暴力枚舉每一個元素的配對，並記錄次數（我用 `cnt_all` 計算總配對數、`cnt_p` 表示互質的數），至於怎麼判斷兩個數互質？很簡單，直接內建函式用起來，`__gcd()` 看最大公因數是否等於 1 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N, cnt_all, cnt_p;
    vector<int> v;
    while (cin >> N && n != 0) {
        cnt_all = cnt_p = 0;
        v.resize(N);
        for (int& i : v) cin >> i;

        for (int i = 0; i < N; ++i) {
            for (int j = i + 1; j < N; ++j) {
                ++cnt_all;
                if (__gcd(v[i], v[j]) == 1) ++cnt_p;
            }
        }

        if (cnt_p == 0) cout << "No estimate for this data set.\n";
        else cout << fixed << setprecision(6) << sqrt(6.0 * cnt_all / cnt_p) << '\n';
    }
}
```

### Product of digits

> [UVa00993](https://onlinejudge.org/external/9/993.pdf)、[ZeroJudge d418](https://zerojudge.tw/ShowProblem?problemid=d418)

雖然題目要求輸出一個自然數，不過處理上，其實我們並不需要硬用自然數處理，我們可以一個一個個位數字去試，把數字從 $9 \sim 2$ 一個個試，符合的放到 `vector` 裡，再由小到大輸出即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int t;
    cin >> t;
    while (t--) {
        int n;
        cin >> n;
        if (n == 0) {
            cout << 10 << '\n';
            continue;
        }
        else if (n == 1) {
            cout << 1 << '\n';
            continue;
        }
        vector<int> v;
        for (int i = 9; i >= 2; --i) {
            while (n % i == 0) {
                v.push_back(i);
                n /= i;
            }
        }

        if (n > 1) {
            cout << -1 << '\n';
            continue;
        }

        sort(v.begin(), v.end());
        for (int i : v) cout << i;
        cout << '\n';
    }
}
```

### Prime Land

> [UVa00516](https://onlinejudge.org/external/5/516.pdf)、[ZeroJudge c088](https://zerojudge.tw/ShowProblem?problemid=c088)

因為要判斷質數，前面預處理我還是選擇採用埃氏篩，再跑過一次迴圈，把所有質數建表，預處理一共花 $O(n \log\log n)$。之後每次讀入一行東西，就先依題意把它還原成原始數字，再處理質因數分解的部分，最後依題意輸出即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
using pii = pair<int, int>;

const int MAXN = 32767 + 5;
bitset<MAXN> prime;
vector<int> primes;

void init() {
    prime.set();
    prime[0] = prime[1] = false;
    
    for (int i = 2; i * i < MAXN; ++i)
        if (prime[i])
            for (int j = i * i; j < MAXN; j += i)
                prime[j] = false;

    for (int i = 2; i < MAXN; ++i)
        if (prime[i])
            primes.emplace_back(i);
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    init();

    string line;
    while (getline(cin, line) && line != "0") {
        stringstream ss(line);
        vector<int> v;
        int tmp;
        while (ss >> tmp) v.emplace_back(tmp);
        
        int n = 1;
        for (size_t i = 0; i < v.size(); i += 2)
            n *= pow(v[i], v[i + 1]);
        --n;
        
        vector<pii> ans;
        for (int p : primes) {
            if (p * p > n) break;
            
            tmp = 0;
            while (n % p == 0) {
                n /= p;
                ++tmp;
            }
            
            if (tmp) ans.push_back({p, tmp});
        }
        
        if (n > 1) ans.push_back({n, 1});
        
        reverse(ans.begin(), ans.end());
        for (auto [p, e] : ans)
            cout << p << ' ' << e << ' ';
        cout << '\n';
    }
}
```

## 進制基底

### Kibbles 'n' Bits

> [UVa00446](https://onlinejudge.org/external/4/446.pdf)、[ZeroJudge d379](https://zerojudge.tw/ShowProblem?problemid=d379)

理論上，這題應該寫很麻煩的進制轉換，但很可惜的，~~出題者沒想到 Python 功能可以這麼強大~~。這裡直接說幾個我用到的 Python 語法就好了，~~畢竟這題也沒什麼別的東西好講了~~，一般來說 `int()` 只會放一個引數，就是要轉換的數字，但實際上它可以放第二個引數，表示它是幾進制數字，因此輸入十六進制數就這麼解決了；而輸出 13 位二進制數的部分，則可以用 f-string 的 `013b` 來做到。

```python
for _ in range(int(input())):
    a, op, b = input().split()
    a = int(a, 16)
    b = int(b, 16)
    c = a + b if op == '+' else a - b
    print(f'{a:013b} {op} {b:013b} = {c}')
```

### The Base-1 Number System

> [UVa11398](https://onlinejudge.org/external/113/11398.pdf)、[ZeroJudge a467](https://zerojudge.tw/ShowProblem?problemid=a467)

```python
while True:
    s = input().replace(' #', '').split()
    if s == ['~']:
        break

    ans, flag = '', '0'
    for i in s:
        if len(i) == 1:
            flag = '1'
        elif len(i) == 2:
            flag = '0'
        else:
            ans += flag * (len(i) - 2)

    print(int(ans, 2))
```

### Base -2

> [UVa11121](https://onlinejudge.org/external/111/11121.pdf)、[ZeroJudge m946](https://zerojudge.tw/ShowProblem?problemid=m946)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N, n;
    cin >> N;
    for (int i = 1; i <= N; ++i) {
        vector<int> v;
        cout << "Case #" << i << ": ";
        cin >> n;

        if (n == 0) {
            cout << 0 << '\n';
            continue;
        }

        while (n) {
            int r = n % -2;
            n /= -2;

            if (r < 0) {
                r += 2;
                n++;
            }

            v.push_back(r);
        }

        reverse(v.begin(), v.end());
        for (int i : v) cout << i;
        cout << '\n';
    }
}
```

### Fibonaccimal Base

> [UVa00948](https://onlinejudge.org/external/9/948.pdf)、[ZeroJudge a134](https://zerojudge.tw/ShowProblem?problemid=a134)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 100000005

vector<int> fib = {0, 1};

void init() {
    for (int i = 2;; ++i) {
        int n = fib[i - 1] + fib[i - 2];
        if (n > MAXN) break;
        fib.push_back(n);
    }
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    init();
    int N, n;
    cin >> N;
    while (N--) {
        cin >> n;
        cout << n << " = ";

        bool started = false;
        for (int i = fib.size() - 1; i >= 2; --i) {
            if (n >= fib[i]) {
                cout << 1;
                n -= fib[i];
                started = true;
            }
            else if (started) {
                cout << 0;
            }
        }

        cout << " (fib)\n";
    }
}
```

## 二維寫真

### Minesweeper

> [UVa10189](https://onlinejudge.org/external/101/10189.pdf)、[ZeroJudge e605](https://zerojudge.tw/ShowProblem?problemid=e605)

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m, K = 1;
vector<vector<char>> g;

int f(int x, int y) {
    int ans = 0;
    vector<pair<int, int>> dir = {{1, 0}, {0, 1}, {-1, 1}, {1, 1}, {-1, 0}, {0, -1}, {-1, -1}, {1, -1}};
    for (auto [xx, yy] : dir) {
        if ((x + xx) >= n || (x + xx) < 0 || (y + yy) >= m || (y + yy) < 0) continue;
        if (g[x + xx][y + yy] == '*') ++ans;
    }
    return ans;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    while (cin >> n >> m && n != 0 && m != 0) {
        g.assign(n, vector<char>(m));
        cout << "Field #" << K++ << ":\n";
        for (auto& i : g)
            for (auto& j : i)
                cin >> j;

        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < m; ++j) {
                if (g[i][j] == '*') cout << '*';
                else cout << f(i, j);
            }
            cout << '\n';
        }
        cout << '\n';
    }
}
```

### Where's Waldorf?

> [UVa10010](https://onlinejudge.org/external/100/10010.pdf)、[ZeroJudge n736](https://zerojudge.tw/ShowProblem?problemid=n736)

```cpp
#include <bits/stdc++.h>
using namespace std;

const int dx[8] = {-1, -1, -1, 0, 0, 1, 1, 1},
          dy[8] = {-1, 0, 1, -1, 1, -1, 0, 1};

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int m, n, t;
        cin >> m >> n;
        vector<vector<char>> v(m, vector<char>(n));
        for (auto& i : v)
            for (char& j : i) {
                cin >> j;
                j = tolower(j);
            }

        cin >> t;
        while (t--) {
            string w;
            cin >> w;

            for (char& i : w) i = tolower(i);

            bool found = false;
            for (int x = 0; x < m && !found; ++x) {
                for (int y = 0; y < n && !found; ++y) {
                    if (v[x][y] == w[0]) {
                        for (int d = 0; d < 8; ++d) {
                            int nx = x, ny = y, idx;
                            for (idx = 1; idx < w.size(); ++idx) {
                                nx += dx[d];
                                ny += dy[d];

                                if (nx < 0 || nx >= m || ny < 0 || ny >= n) break;
                                if (v[nx][ny] != w[idx]) break;
                            }

                            if (idx == w.size()) {
                                cout << x + 1 << ' ' << y + 1 << '\n';
                                found = true;
                                break;
                            }
                        }
                    }
                }
            }
        }
        if (T) cout << '\n';
    }
}
```

### LC-Display

> [UVa00706](https://onlinejudge.org/external/7/706.pdf)、[ZeroJudge c135](https://zerojudge.tw/ShowProblem?problemid=c135)

```cpp
#include <bits/stdc++.h>
using namespace std;

const int SEG[10][7] = {{1, 1, 1, 0, 1, 1, 1},
    {0, 0, 1, 0, 0, 1, 0},
    {1, 0, 1, 1, 1, 0, 1},
    {1, 0, 1, 1, 0, 1, 1},
    {0, 1, 1, 1, 0, 1, 0},
    {1, 1, 0, 1, 0, 1, 1},
    {1, 1, 0, 1, 1, 1, 1},
    {1, 0, 1, 0, 0, 1, 0},
    {1, 1, 1, 1, 1, 1, 1},
    {1, 1, 1, 1, 0, 1, 1}};

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int s;
    string n;
    while (cin >> s >> n && s != 0) {
        for (int r = 0; r < 2 * s + 3; r++) {
            for (int i = 0; i < n.size(); i++) {
                int d = n[i] - '0';

                if (i > 0) cout << ' ';

                if (r % (s + 1) == 0) {
                    // Horizontal
                    int k = r / (s + 1) * 3;

                    cout << ' '
                         << string(s, SEG[d][k] ? '-' : ' ')
                         << ' ';
                }
                else {
                    // Vertical
                    int k = r < s + 1 ? 1 : 4;

                    cout << (SEG[d][k] ? '|' : ' ')
                         << string(s, ' ')
                         << (SEG[d][k + 1] ? '|' : ' ');
                }
            }
            cout << '\n';
        }
        cout << '\n';
    }
}
```

### Not That Kind of Graph

> [UVa10800](https://onlinejudge.org/external/108/10800.pdf)、[ZeroJudge e633](https://zerojudge.tw/ShowProblem?problemid=e633)

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    for (int i = 1; i <= N; ++i) {
        cout << "Case #" << i << ":\n";

        string s;
        cin >> s;
        int n = s.size();
        vector<int> v(n);

        int h = 0;

        for (int j = 0; j < n; ++j) {
            if (s[j] == 'R') --h;
            v[j] = (s[j] == 'C' ? h - 1 : h);
            if (s[j] == 'F') ++h;
        }

        int mx = *max_element(v.begin(), v.end()),
            mn = *min_element(v.begin(), v.end());

        for (int r = mn; r <= mx; ++r) {
            string ans = "| ";

            for (int j = 0; j < n; ++j) {
                if (v[j] != r) ans += ' ';
                else if (s[j] == 'R') ans += '/';
                else if (s[j] == 'F') ans += '\\';
                else ans += '_';
            }

            cout << ans << '\n';
        }

        cout << '+' << string(n + 2, '-') << "\n\n";
    }
}
```

## 規則模擬

### Reverse and Add

> [UVa10018](https://onlinejudge.org/external/100/10018.pdf)、[ZeroJudge c015](https://zerojudge.tw/ShowProblem?problemid=c015)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

int rev(int n) {
    int ans = 0;
    while (n) {
        ans = ans * 10 + n % 10;
        n /= 10;
    }
    return ans;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    while (N--) {
        int n, r, cnt = 1;
        cin >> n;
        n += rev(n);
        while ((r = rev(n)) != n) {
            ++cnt;
            n += r;
        }
        cout << cnt << ' ' << r << '\n';
    }
}
```

### Die Game

> [UVa10409](https://onlinejudge.org/external/104/10409.pdf)、[ZeroJudge e516](https://zerojudge.tw/ShowProblem?problemid=e516)

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    while (cin >> T && T != 0) {
        tuple<int, int, int> d = {1, 2, 3};
        auto& [t, n, w] = d;

        while (T--) {
            string op;
            cin >> op;

            if (op == "north") d = {7 - n, t, w};
            else if (op == "west") d = {7 - w, n, t};
            else if (op == "east") d = {w, n, 7 - t};
            else d = {n, 7 - t, w};
        }

        cout << t << '\n';
    }
}

/*
        2           north
    3   1   4   6   mid (west, top, east, bottom)
        5           south
        6           bottom
*/
```

### Credit Check

> [UVa11743](https://onlinejudge.org/external/117/11743.pdf)、[ZeroJudge a159](https://zerojudge.tw/ShowProblem?problemid=a159)

```cpp
#include <bits/stdc++.h>
using namespace std;

int f(int n) {
    n *= 2;
    return n / 10 + n % 10;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    cin.ignore();

    while (N--) {
        string s;
        getline(cin, s);
        int sum = 0;
        bool flag = true;

        for (char c : s) {
            if (c == ' ') continue;
            if (flag) {
                flag = false;
                sum += f(c - '0');
            }
            else {
                flag = true;
                sum += c - '0';
            }
        }

        cout << ((sum % 10 == 0) ? "Valid" : "Invalid") << '\n';
    }
}
```

### Contest Scoreboard

> [UVa10258](https://onlinejudge.org/external/102/10258.pdf)、[ZeroJudge n781](https://zerojudge.tw/ShowProblem?problemid=n781)

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Con {
    int id;
    int solved = 0;
    int penalty = 0;
    bool joined = false;

    int wa[10] = {};
    bool ac[10] = {};
};

bool cmp(const Con& a, const Con& b) {
    if (a.solved != b.solved) return a.solved > b.solved;
    if (a.penalty != b.penalty) return a.penalty < b.penalty;
    return a.id < b.id;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    cin.ignore();
    cin.ignore();

    while (N--) {
        vector<Con> player(101);
        string s;

        while (getline(cin, s) && !s.empty()) {
            stringstream ss(s);
            int c, p, t;
            char res;

            ss >> c >> p >> t >> res;

            player[c].id = c;
            player[c].joined = true;

            if (player[c].ac[p]) continue; // already AC

            if (res == 'I') {
                ++player[c].wa[p];
            }
            else if (res == 'C') {
                player[c].ac[p] = true;
                ++player[c].solved;
                player[c].penalty += t + player[c].wa[p] * 20;
            }
        }

        vector<Con> rk;
        for (int i = 1; i <= 100; ++i)
            if (player[i].joined)
                rk.emplace_back(player[i]);

        sort(rk.begin(), rk.end(), cmp);

        for (const auto& i : rk) cout << i.id << ' ' << i.solved << ' ' << i.penalty << '\n';
        cout << '\n';
    }
}
```

## 正暴窮舉

### Points in Figures: Rectangles, Circles, and Triangles

> [UVa00478](https://onlinejudge.org/external/4/478.pdf)、[ZeroJudge d094](https://zerojudge.tw/ShowProblem?problemid=d094)

```cpp
#include <bits/stdc++.h>
using namespace std;

const double EPS = 1e-9;

vector<char> shape;
vector<vector<double>> len;

double cross(double ax, double ay,
             double bx, double by,
             double px, double py) {
    return (bx - ax) * (py - ay) - (by - ay) * (px - ax);
}

bool inside(int j, const pair<double, double>& pt) {
    const auto& v = len[j];
    const auto& [x, y] = pt;

    if (shape[j] == 'r') {
        return v[0] < x && x < v[2] && v[3] < y && y < v[1];
    }
    else if (shape[j] == 'c') {
        double dx = x - v[0],
               dy = y - v[1],
               r = v[2];

        return dx * dx + dy * dy < r * r;
    }
    else if (shape[j] == 't') {
        double d1 = cross(v[0], v[1], v[2], v[3], x, y),
               d2 = cross(v[2], v[3], v[4], v[5], x, y),
               d3 = cross(v[4], v[5], v[0], v[1], x, y);

        return (d1 > EPS && d2 > EPS && d3 > EPS) || (d1 < -EPS && d2 < -EPS && d3 < -EPS);
    }

    return false;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    string s;
    while (getline(cin, s) && s != "*") {
        char tmps;
        vector<double> tmpl;
        stringstream ss(s);

        ss >> tmps;
        shape.emplace_back(tmps);

        double tmpll;
        while (ss >> tmpll) tmpl.emplace_back(tmpll);
        len.emplace_back(tmpl);
    }

    for (int i = 1;; ++i) {
        pair<double, double> pt;
        cin >> pt.first >> pt.second;

        if (pt == make_pair(9999.9, 9999.9)) break;

        bool in = false;
        for (int j = 0; j < shape.size(); ++j)
            if (inside(j, pt)) {
                in = true;
                cout << "Point " << i << " is contained in figure " << j + 1 << '\n';
            }

        if (!in) cout << "Point " << i << " is not contained in any figure\n";
    }
}
```

### Blocks

> [UVa10365](https://onlinejudge.org/external/103/10365.pdf)、[ZeroJudge r579](https://zerojudge.tw/ShowProblem?problemid=r579)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define INF INT_MAX

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    while (N--) {
        int n, ans = INF;
        cin >> n;

        for (int i = 1; i * i * i <= n; ++i) {
            if (n % i) continue;
            int re = n / i;

            for (int j = i; j * j <= re; ++j) {
                if (re % j) continue;
                int k = re / j;

                ans = min(ans, 2 * (i * j + j * k + k * i));
            }
        }

        cout << ans << '\n';
    }
}
```

### Digit Counting

> [UVa01225](https://onlinejudge.org/external/12/1225.pdf)、[ZeroJudge e528](https://zerojudge.tw/ShowProblem?problemid=e528)

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int n;
        cin >> n;
        vector<int> freq(10, 0);

        for (int i = 1; i <= n; ++i) {
            int tmp = i;
            while (tmp) {
                ++freq[tmp % 10];
                tmp /= 10;
            }
        }

        for (int& i : freq) cout << i << ' ';
        cout << '\n';
    }
}
```

### Alternate Task

> [UVa11728](https://onlinejudge.org/external/117/11728.pdf)、[ZeroJudge e629](https://zerojudge.tw/ShowProblem?problemid=e629)

Brutal ( $O(SN^2)$ ):

```cpp
#include <bits/stdc++.h>
using namespace std;

int sol(int n) {
    if (n == 1) return 1;

    for (int i = n; i >= 1; --i) {
        int sum = 0;

        for (int j = 1; j <= i; ++j)
            if (i % j == 0)
                sum += j;

        if (sum == n) return i;
    }

    return -1;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    for (int i = 1; cin >> n && n != 0; ++i)
        cout << "Case " << i << ": " << sol(n) << '\n';
}
```

Sqrt Optimize ( $O(SN \sqrt{N})$ ):

```cpp
#include <bits/stdc++.h>
using namespace std;

int sol(int n) {
    for (int i = n; i >= 1; --i) {
        int sum = 0;

        for (int j = 1; j * j <= i; ++j) { // sqrt optimize
            if (i % j == 0) {
                sum += j;

                if (j != i / j)
                    sum += i / j;
            }
        }

        if (sum == n) return i;
    }

    return -1;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    for (int i = 1; cin >> n && n != 0; ++i)
        cout << "Case " << i << ": " << sol(n) << '\n';
}
```

Pre-calc ( $O(S)$ ):

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> ans(1001, -1);

void init() {
    for (int i = 1; i <= 1000; ++i) {
        int sum = 0;

        for (int j = 1; j <= i; ++j)
            if (i % j == 0)
                sum += j;

        if (sum <= 1000)
            ans[sum] = i;
    }
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    init(); // Pre-calc

    int n;
    for (int i = 1; cin >> n && n != 0; ++i)
        cout << "Case " << i << ": " << ans[n] << '\n';
}
```

## 二維排數

### Cantor Fractions

> [UVa00880](https://onlinejudge.org/external/8/880.pdf)、ZeroJudge：未查得對應題號

Accurate but slower ( $O(\sqrt n)$, recommend ) :

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n) {
        int k = 1;

        while (n > k) {
            n -= k;
            ++k;
        }

        cout << k - n + 1 << '/' << n << '\n';
    }
}
```

Faster ( $O(1)$ ):

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n) {
        int k = ceil((sqrtl(8.0L * n + 1) - 1) / 2);
        n -= k * (k - 1) / 2;
        cout << k - n + 1 << '/' << n << '\n';
}
}
```

### Joana and the Odd Numbers

> [UVa00913](https://onlinejudge.org/external/9/913.pdf)、[ZeroJudge d096](https://zerojudge.tw/ShowProblem?problemid=d096)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n) {
        int k = (n + 1) / 2;
        cout << 6 * k * k - 9 << '\n';
    }
}

/*
1 + 3 + 5 + ... + (2k-1) = k^2
k = (n+1) / 2

3(2k^2 - 1) - 6 = 6k^2 - 9
*/
```

### Ant on a Chessboard

> [UVa10161](https://onlinejudge.org/external/101/10161.pdf)、[ZeroJudge c048](https://zerojudge.tw/ShowProblem?problemid=c048)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n && n != 0) {
        int k = ceil(sqrtl(n)), // layer
            d = n - (k * k - k + 1), // dis(pt, turning)
            x = k - max(d, 0LL),
            y = k + min(d, 0LL);

        if (k % 2 == 0)
            swap(x, y);

        cout << x << ' ' << y << '\n';
    }
}
```

### Spiral Tap

> [UVa10920](https://onlinejudge.org/external/109/10920.pdf)、ZeroJudge：未查得對應題號

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int sz, p;
    while (cin >> sz >> p && p != 0 && sz != 0) {
        int x, y,
            k = ceil((sqrt(p) - 1) / 2), // which ring
            mx = (2 * k + 1) * (2 * k + 1), // max num in that ring
            d = mx - p, // dist(mx, p)
            c = (sz + 1) / 2; // center

        if (d < 2 * k) {
            x = c + k;
            y = c + k - d;
        }
        else if (d < 4 * k) {
            x = c + k - (d - 2 * k);
            y = c - k;
        }
        else if (d < 6 * k) {
            x = c - k;
            y = c - k + (d - 4 * k);
        }
        else {
            x = c - k + (d - 6 * k);
            y = c + k;
        }

        cout << "Line = " << y << ", column = " << x << ".\n";
    }
}
```

## 排列組合

### Binomial Showdown

> [UVa00530](https://onlinejudge.org/external/5/530.pdf)、[ZeroJudge c061](https://zerojudge.tw/ShowProblem?problemid=c061)

```python
from math import comb

while True:
    n, k = map(int, input().split())
    if n == k == 0:
        break
    print(comb(n, k))
```

### How do you add?

> [UVa10943](https://onlinejudge.org/external/109/10943.pdf)、ZeroJudge：未查得對應題號

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int MOD = 1000000;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    vector<vector<int>> dp(105, vector<int>(105, 0)); // num of ways to express j as the sum of i int
    dp[0][0] = 1;

    for (int i = 1; i <= 100; ++i) {
        for (int j = 0; j <= 100; ++j) {
            dp[i][j] = dp[i - 1][j];
            if (j > 0) dp[i][j] = (dp[i][j] + dp[i][j - 1]) % MOD;
        }
    }

    int n, k;
    while (cin >> n >> k && (n != 0 || k != 0))
        cout << dp[k][n] << '\n';
}
```

### The Hamming Distance Problem

> [UVa00729](https://onlinejudge.org/external/7/729.pdf)、[ZeroJudge d790](https://zerojudge.tw/ShowProblem?problemid=d790)

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, h;
string ans;

void dfs(int pos, int cnt) {
    if (pos == n) {
        if (cnt == h) cout << ans << '\n';
        return;
    }

    // 0
    ans[pos] = '0';
    dfs(pos + 1, cnt);

    // 1
    if (cnt < h) {
        ans[pos] = '1';
        dfs(pos + 1, cnt + 1);
    }
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        cin >> n >> h;
        ans.resize(n);

        dfs(0, 0);
        if (T) cout << '\n';
    }
}
```

### Generating Fast

> [UVa10098](https://onlinejudge.org/external/100/10098.pdf)、[ZeroJudge d436](https://zerojudge.tw/ShowProblem?problemid=d436)（本題 ZJ 測資有問題，過不了）

```python
from itertools import permutations

for _ in range(int(input())):
    ans = sorted(set(permutations(input())))
    for i in ans:
        print(*i, sep='')

    print()
```

## 排序處秩

### Flip Sort

> [UVa10327](https://onlinejudge.org/external/103/10327.pdf)、[ZeroJudge a539](https://zerojudge.tw/ShowProblem?problemid=a539)

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    vector<int> v;

    while (cin >> n && n != 0) {
        int cnt = 0;
        v.resize(n);
        for (int& i : v) cin >> i;

        for (int i = 0; i < n - 1; ++i)
            for (int j = 0; j < n - 1; ++j)
                if (v[j] > v[j + 1]) {
                    swap(v[j], v[j + 1]);
                    ++cnt;
                }

        cout << "Minimum exchange operations : " << cnt << '\n';
    }
}
```

### Shopaholic

> [UVa11369](https://onlinejudge.org/external/113/11369.pdf)、[ZeroJudge d150](https://zerojudge.tw/ShowProblem?problemid=d150)

```cpp
#include <bits/stdc++.h>
using namespace std;

bool cmp(int a, int b) {
    return a > b;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int n, ans = 0;
        cin >> n;
        vector<int> v(n);

        for (int& i : v) cin >> i;

        sort(v.begin(), v.end(), cmp);

        for (int i = 0; i + 2 < n; i += 3)
            ans += v[i + 2];

        cout << ans << '\n';
    }
}
```

### Lumberjack Sequencing

> [UVa11942](https://onlinejudge.org/external/119/11942.pdf)、[ZeroJudge e533](https://zerojudge.tw/ShowProblem?problemid=e533)

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> v(10);

bool valid() {
    if (v[0] < v[1]) {
        for (int i = 2; i < 10; ++i)
            if (v[i - 1] > v[i])
                return false;
        return true;
    }
    else {
        for (int i = 2; i < 10; ++i)
            if (v[i - 1] < v[i])
                return false;
        return true;
    }
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    cout << "Lumberjacks:\n";

    while (N--) {
        for (int& i : v) cin >> i;
        cout << (valid() ? "Ordered\n" : "Unordered\n");
    }
}
```

### Building designing

> [UVa11039](https://onlinejudge.org/external/110/11039.pdf)、[ZeroJudge d731](https://zerojudge.tw/ShowProblem?problemid=d731)

```cpp
#include <bits/stdc++.h>
using namespace std;

bool cmp(int a, int b) {
    return abs(a) > abs(b);
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int n;
        cin >> n;

        vector<int> v(n);
        for (int& i : v) cin >> i;

        sort(v.begin(), v.end(), cmp);

        int ans = 0, last = 0;
        for (int i : v)
            if (ans == 0 || (i > 0) != (last > 0)) {
                ++ans;
                last = i;
            }

        cout << ans << '\n';
    }
}
```

## 集合映對

### Word Amalgamation

> [UVa00642](https://onlinejudge.org/external/6/642.pdf)、ZeroJudge：未查得對應題號

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    string s;
    unordered_map<string, vector<string>> dict;

    while (cin >> s && s != "XXXXXX") {
        string t = s;
        sort(t.begin(), t.end());
        dict[t].emplace_back(s);
    }

    for (auto& [k, v] : dict)
        sort(v.begin(), v.end());

    while (cin >> s && s != "XXXXXX") {
        sort(s.begin(), s.end());

        if (dict.count(s))
            for (auto& i : dict[s])
                cout << i << '\n';
        else
            cout << "NOT A VALID WORD\n";

        cout << "******\n";
    }
}
```

### Cool Word

> [UVa12820](https://onlinejudge.org/external/128/12820.pdf)、[ZeroJudge e706](https://zerojudge.tw/ShowProblem?problemid=e706)

```cpp
#include <bits/stdc++.h>
using namespace std;

bool f(const string& s) {
    map<char, int> mp;
    for (char i : s) ++mp[i];

    if (mp.size() < 2) return false;

    bitset<31> b;
    for (const auto& [ch, cnt] : mp) {
        if (b[cnt]) return false;
        b[cnt] = true;
    }

    return true;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N, I = 0;
    while (cin >> N) {
        cout << "Case " << ++I << ": ";

        int ans = 0;
        while (N--) {
            string s;
            cin >> s;
            if (f(s)) ++ans;
        }

        cout << ans << '\n';
    }
}
```

### Simply Subsets

> [UVa00496](https://onlinejudge.org/external/4/496.pdf)、[ZeroJudge d691](https://zerojudge.tw/ShowProblem?problemid=d691)

```python
while True:
    try:
        a = set(map(int, input().split()))
        b = set(map(int, input().split()))

        if a == b:
            print('A equals B')
        elif a.issubset(b):
            print('A is a proper subset of B')
        elif b.issubset(a):
            print('B is a proper subset of A')
        elif a.isdisjoint(b):
            print('A and B are disjoint')
        else:
            print("I'm confused!")
    except:
        break
```

### Antiarithmetic?

> [UVa10730](https://onlinejudge.org/external/107/10730.pdf)、ZeroJudge：未查得對應題號

```cpp
#include <bits/stdc++.h>
using namespace std;

bool check(const vector<int>& v, int n) {
    vector<int> pos(n);

    for (int i = 0; i < n; ++i)
        pos[v[i]] = i;

    for (int i = 0; i < n; ++i) {
        for (int j = i + 1; j < n; ++j) {
            int target = 2 * v[j] - v[i];

            if (target >= 0 && target < n && pos[target] > j)
                return false;
        }
    }

    return true;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n && n != 0) {
        cin.ignore();

        vector<int> v(n);
        for (int& i : v) cin >> i;

        cout << (check(v, n) ? "yes\n" : "no\n");
    }
}
```

## 堆疊佇列

### Throwing cards away I

> [UVa10935](https://onlinejudge.org/external/109/10935.pdf)、[ZeroJudge e155](https://zerojudge.tw/ShowProblem?problemid=e155)

```cpp
#include <bits/stdc++.h>
using namespace std;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int n;
    while (cin >> n && n != 0) {
        queue<int> q;
        for (int i = 1; i <= n; ++i) q.push(i);

        cout << "Discarded cards: ";
        while (q.size() > 1) {
            cout << q.front();
            if (q.size() > 2) cout << ", ";
            q.pop();

            q.push(q.front());
            q.pop();
        }

        cout << "\nRemaining card: " << q.front() << '\n';
    }
}
```

### Rockabye Tobby

> [UVa13190](https://onlinejudge.org/external/131/13190.pdf)、[ZeroJudge e520](https://zerojudge.tw/ShowProblem?problemid=e520)

```cpp
#include <bits/stdc++.h>
using namespace std;
using pii = pair<int, int>;

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int n, k;
        cin >> n >> k;

        vector<string> name(n);
        vector<int> freq(n);
        priority_queue<pii, vector<pii>, greater<pii>> pq;

        for (int i = 0; i < n; ++i) {
            cin >> name[i] >> freq[i];
            pq.push({freq[i], i});
        }

        while (k--) {
            auto [t, idx] = pq.top();
            pq.pop();

            cout << t << ' ' << name[idx] << '\n';
            pq.push({t + freq[idx], idx});
        }
    }
}
```

### Parentheses Balance

> [UVa00673](https://onlinejudge.org/external/6/673.pdf)、[ZeroJudge b304](https://zerojudge.tw/ShowProblem?problemid=b304)

```cpp
#include <bits/stdc++.h>
using namespace std;

bool check(const string& s) {
    if (s.empty()) return true;

    stack<char> sk;

    for (const char& ch : s) {
        if (ch == '(' || ch == '[') sk.push(ch);
        else if (ch == ')') {
            if (sk.empty() || sk.top() != '(') return false;
            sk.pop();
        }
        else if (ch == ']') {
            if (sk.empty() || sk.top() != '[') return false;
            sk.pop();
        }
    }

    return sk.empty();
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int T;
    cin >> T;
    cin.ignore();
    while (T--) {
        string s;
        getline(cin, s);
        cout << (check(s) ? "Yes\n" : "No\n");
    }
}
```

### Crazy King

> [UVa11352](https://onlinejudge.org/external/113/11352.pdf)、[ZeroJudge d191](https://zerojudge.tw/ShowProblem?problemid=d191)

```cpp
#include <bits/stdc++.h>
using namespace std;
using pii = pair<int, int>;

const int dx[] = {-1, -1, -1, 0, 0, 1, 1, 1}, // king
          dy[] = {-1, 0, 1, -1, 1, -1, 0, 1},
          kx[] = {-2, -2, -1, -1, 1, 1, 2, 2}, // knight
          ky[] = {-1, 1, -2, 2, -2, 2, -1, 1};

bool valid(int x, int y, int m, int n) {
    return x >= 0 && x < m && y >= 0 && y < n;
}

int bfs(const vector<string>& g, int m, int n, int sx, int sy) {
    queue<pii> q;
    vector<vector<int>> dist(m, vector<int>(n, -1));

    q.push({sx, sy});
    dist[sx][sy] = 0;

    while (!q.empty()) {
        auto [x, y] = q.front();
        q.pop();

        if (g[x][y] == 'B') return dist[x][y];

        for (int d = 0; d < 8; ++d) {
            int nx = x + dx[d], ny = y + dy[d];

            if (!valid(nx, ny, m, n)) continue;
            if (g[nx][ny] == '#' || g[nx][ny] == 'Z') continue;
            if (dist[nx][ny] != -1) continue;

            dist[nx][ny] = dist[x][y] + 1;
            q.push({nx, ny});
        }
    }

    return -1;
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0);

    int N;
    cin >> N;
    while (N--) {
        int m, n, sx, sy;
        cin >> m >> n;

        vector<string> g(m);
        for (auto& i : g) cin >> i;

        for (int i = 0; i < m; ++i) {
            for (int j = 0; j < n; ++j) {
                if (g[i][j] == 'A') {
                    sx = i;
                    sy = j;
                }

                if (g[i][j] == 'Z') {
                    for (int d = 0; d < 8; ++d) {
                        int nx = i + kx[d], ny = j + ky[d];

                        if (valid(nx, ny, m, n) && g[nx][ny] == '.')
                            g[nx][ny] = '#';
                    }
                }
            }
        }

        int ans = bfs(g, m, n, sx, sy);
        if (ans == -1) cout << "King Peter, you can't go now!\n";
        else cout << "Minimal possible length of a trip is " << ans << '\n';
    }
}
```
