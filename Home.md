競プロ用ライブラリ
==================

テンプレート
------------

\~/.vim/template/cpp.txt

``` {.cpp}
#include <bits/stdc++.h>
using namespace std;

#define DUMP(x) cerr << #x << "=" << x << endl
#define DUMP2(x, y) cerr<<"("<<#x<<", "<<#y<<") = ("<<x<<", "<<y<<")"<< endl
#define BINARY(x) static_cast<bitset<16> >(x)

#define rep(i,n) for(int i=0;i<(int)(n);i++)
#define REP(i,m,n) for (int i=m;i<(int)(n);i++)

#define in_range(x, y, w, h) (0<=(int)(x) && (int)(x)<(int)(w) && 0<=(int)(y) && (int)(y)<(int)(h))
#define ALL(a) (a).begin(),(a).end()

typedef long long ll;
const int INF   = 1e9;
const ll  INFLL = 1e18;
int dx[4]={0, -1, 1, 0}, dy[4]={-1, 0, 0, 1};
```

vim
---

-   ジャンプ前に戻る `Ctrl-o`
-   ハイライトを消す `:noh`

基本
----

### 小数点以下の桁数を指定

``` {.cpp}
cout << fixed << setprecision(n);
```

### vectorの重複要素を削除

uniqueだけでは後ろにごみが残るため, eraseで削除する.

``` {.cpp}
sort(vec.begin(), vec.end());
vec.erase(unique(vec.begin(), vec.end()), vec.end());
```

### 小数の大小比較

``` {.cpp}
int sgn(double a, double b=0)
{
    if (a < b-EPS) return -1;
    if (a > b+EPS) return 1;
    return 0;
}
```

### 比較演算子

``` {.cpp}
struct state {
    int v;
    ll color, d;
    state(int _v, ll _color, ll _d) : v(_v), color(_color), d(_d) {}
    bool operator < (const state &b) const {return d < b.d;}
    bool operator > (const state &b) const {return d > b.d;}
};
```

### 切り上げ

B/Aの切り上げ

    (B+A-1) / A

文字列
------

### すべて置換

文字列s中のfを全てtに置換する.

``` {.cpp}
string replaceAll(string s, string f, string t)
{
    string r;
    for (int p=0; (p=s.find(f)) != string::npos;) {
        r += s.substr(0, p) + t;
        s = s.substr(p + f.size());
    }
    return r + s;
}
```

### スプリット

``` {.cpp}
vector<string> strSplit(const string &str, char delim) 
{
    istringstream iss(str); string tmp; vector<string> res;
    while (getline(iss, tmp, delim)) res.push_back(tmp);
    return res;
}
```

### 文字のくり返し

``` {.cpp}
string(x, 'c')
```

### 部分文字列

``` {.cpp}
S.substr(i文字目から, 取り出す文字数);
```

### 文字列の変換 (C++11)

``` {.cpp}
std::to_string(value) // 数字から文字列へ
std::stoi(str)        // 文字列からintへ
std::stoll(str)       // 文字列からlong longへ
```

STL
---

### 削除

n 番目の要素を削除

``` {.cpp}
vec.erase(vec.begin() + n);
```

値 x の要素を全て削除

``` {.cpp}
vec.erase(remove(vec.begin(), vec.end(), x), vec.end());
```

### \[ lower | upper \] \_bound ソート済み配列や set において,

-   lower\_bound : 指定した値以上の最初に表れる要素のイテレータ
-   upper\_bound : 指定した値より大きい最初に表れる要素のイテレータ

を O(logN) で求める.

二分探索
--------

基本的に半開区間で考える.\
FFFFFTTTTTという列の場合は (lb , ub\] で考え, 次のように書く.

``` {.cpp}
int lb = 解にならないidx, ub = 解になるidx;
while (ub - lb > 1) {
    int mid = (ub + lb)/2;
    (check(mid) ? ub : lb) = mid;
}
return ub;
```

TTTTFFFFFFのような場合は \[lb, ub) で考える.

部分列
------

### 最長共通部分列

``` {.cpp}
int dp[MAX_N][MAX_M];
int LCS(string S, string T)
{
    memset(dp, 0, sizeof(dp));

    int N = S.size(), M = T.size();
    rep(i, N) {
        rep(j, M) {
            if (S[i] == T[j]) {
                dp[i+1][j+1] = dp[i][j] + 1;
            } else {
                dp[i+1][j+1] = max(dp[i][j+1], dp[i+1][j]);
            }
        }
    }
    return dp[N][M];
}
```

### 最長増加部分列

``` {.cpp}
int dp[MAX_N+1];
    
int LIS(vector<int> a, int N)
{
    fill(dp, dp+N, INF);
    for (int i=0; i<N; i++) {
        *lower_bound(dp, dp+N, a[i]) = a[i];
    }
    return (lower_bound(dp, dp+N, INF) - dp);
}
```

Union Find
----------

``` {.cpp}
class UnionFind {
private:
    vector<int> union_size, rank;

public:
    vector<int> par;
    UnionFind(int n) : union_size(vector<int>(n)), rank(vector<int>(n)), par(vector<int>(n)) { init(n); }

    void init(int n)
    {
        for (int i=0; i<n; i++) {
            par[i] = i;
            rank[i] = 0;
            union_size[i] = 1;
        }
    }
    
    // 木の根を求める
    int find(int x)
    {
        if (par[x] == x) {
            return x;
        } else {
            return par[x] = find(par[x]);
        }
    }

    // xとyの属する集合を併合する
    void merge(int x, int y)
    {
        x = find(x);
        y = find(y);
        if (x == y) return;

        union_size[x] += union_size[y];
        union_size[y] = union_size[x];

        if (rank[x] < rank[y]) {
            par[x] = y;
        } else {
            par[y] = x;
            if (rank[x] == rank[y]) rank[x]++;
        }
    }
    
    // xとyが同じ集合に属するか判定する
    bool is_same(int x, int y) { return find(x) == find(y); }
    // x が含まれる集合の要素数を返す
    int get_union_size(int x) { return union_size[find(x)]; }
};
```

グラフ
------

### 最短経路

-   ダイクストラ法 **O(|E|log|V|)**

priority\_queueは**greater**を指定すると**小さい順**に取り出すことに注意する.

``` {.cpp}
struct Edge{
    int to, cost;
    Edge(int t, int c):to(t), cost(c){}
};
    
vector<int> dijkstra(int s, vector<vector<Edge>> G)
{
    priority_queue<PII, vector<PII>, greater<PII>> Q;
    vector<int> res(G.size(), INF);
    res[s] = 0;
    Q.emplace(0, s);
    
    while (Q.size()) {
        PII p = Q.top(); Q.pop();
        if (p.first > res[p.second]) continue;
        int v = p.second;
        for (auto e : G[p.second]) {
            if (res[e.to] > res[v] + e.cost) {
                res[e.to] = res[v] + e.cost;
                Q.emplace(res[e.to], e.to);
            }
        }
    }
    
    return res;
}
```

-   ダイクストラ法 **O(|V|\^2)**

``` {.cpp}
int cost[MAX_V][MAX_V];
int d[MAX_V];
bool used[MAX_V];
int prev[MAX_V];
int V;
    
void dijkstra(int s)
{
    fill(d, d+V, INF);
    fill(used, used+V, false);
    fill(prev, prev+V, -1);
    d[s]=0;
    
    while (true) {
        int v=-1;
        
        for (int u=0; u<V; u++) {
            if (!used[u] && (v==-1 || d[u]<d[v]))
                v=u;
        }
        if (v==-1) break;
        used[v] = true;
        
        for (int u=0; u<V; u++) {
            if (d[u]>d[v]+cost[v][u]) {
                d[u] = d[v]+cost[v][u];
                // prev[u] = v;
            }
        }
    }
}
    
/** 経路復元 **/
vector<int> get_path(int t)
{
    vector<int> path;
    for (; t!=-1; t=prev[t]) path.push_back(t);
    reverse(path.begin(), path.end());
    return path;
}
```

・**ワーシャルフロイド法 O(|V|\^3)**

``` {.cpp}
void warshall_floyd()
{
    rep(k, V) {
        rep(i, V) {
            rep(j, V) {
                d[i][j] = min(d[i][j], d[i][k]+d[k][j]);
            }
        }
    }
}
```

### 拡張ダイクストラ法

#### 例 : CODE THANKS FESTIVAL 2015 G - カメレオン

辺に色が決まっているグラフ上で最短経路を求める. ただし,
自分と同じ色の辺しか通れず,
自分は|x-y|の時間をかければ色xから色yに変色できる.

``` {.cpp}
struct Edge {
    int to;
    ll color, cost;
    Edge(int _to, ll _color, ll _cost) : to(_to), color(_color), cost(_cost) {}
};
    
struct State {
    int v;
    ll color, d;
    State(int _v, ll _color, ll _d) : v(_v), color(_color), d(_d) {}
    bool operator < (const State &b) const {return d < b.d;}
    bool operator > (const State &b) const {return d > b.d;}
};
 
int main()
{
    // graph init
 
    map<P, ll> d;
    priority_queue<State, vector<State>, greater<State>> Q;
    d[P(0, 1LL)] = 0LL;
    Q.push(State(0, 1LL, 0LL));
 
    ll ans = INF;
    while (Q.size()) {
        State s = Q.top(); Q.pop();
        if (s.v == V-1) {
            ans = s.d;
            break;
        }
 
        if (d.count(P(s.v, s.color)) && d[P(s.v, s.color)] < s.d) continue;
 
        for (int i=0; i<G[s.v].size(); i++) {
            Edge e = G[s.v][i];
            ll ncost = s.d + e.cost + abs(e.color - s.color);
            if (!d.count(P(e.to, e.color)) || (d[P(e.to, e.color)] > ncost)) {
                d[P(e.to, e.color)] = ncost;
                Q.push(State(e.to, e.color, ncost));
            }
        }
    }
    cout << ans << endl;
}
```

### 最小全域木

クラスカル法　**O(|E|log|V|)**

``` {.cpp}
struct Edge {
    int u, v, cost;
    Edge(int _u, int _v, int _c) : u(_u), v(_v), cost(_c) {}
    bool operator<(const Edge &rhs) const { return cost < rhs.cost; }
};

vector<Edge> es;
int N;
    
ll kruskal()
{
    UnionFind UF(N);
    sort(es.begin(), es.end());
    UF.init(V);
    ll res=0;
    for (Edge e : es) {
        if (!UF.same(e.u, e.v)) {
            UF.merge(e.u, e.v);
            res += e.cost;
        }
    }
    return res;
}
```

有向グラフに対する最小全域木はもっと複雑になる -&gt;
[最小有向全域木](http://www.prefield.com/algorithm/graph/chu-liu-edmonds.html)

### 最小共通祖先

クエリ **O(log N)**\
前処理 **O(N log N)**

``` {.cpp}
class LCA {
    int V, LOG_V;
    vector<vector<int> > G;
    
    vector<vector<int> > parent;
    vector<int> dpth;
    
    void dfs(int v, int p, int d)
    {
        parent[0][v] = p;
        dpth[v] = d;
        for (int i=0; i<G[v].size(); i++) {
            if (G[v][i] != p) dfs(G[v][i], v, d+1);
        }
    }
    
public:
    LCA(int size) : V(size), G(size), dpth(size)
    {
        LOG_V=0;
        for (int i=1; i<V; i*=2) LOG_V++;
        parent.assign(max(1, LOG_V), vector<int>(V));
    }
    
    void add_edge(int a, int b)
    {
        G[a].push_back(b);
        G[b].push_back(a);
    }
    
    void init(int root)
    {
        dfs(root, -1, 0);
        
        for (int k=0; k+1 < LOG_V; k++) {
            for (int v=0; v<V; v++) {
                if (parent[k][v] < 0) parent[k+1][v] = -1;
                else parent[k+1][v] = parent[k][parent[k][v]];
            }
        }
    }
    
    int lca(int u, int v)
    {
        if (dpth[u] > dpth[v]) swap(u, v);
        for (int k=0; k < LOG_V; k++) {
            if (((dpth[v] - dpth[u]) >> k) & 1) {
                v = parent[k][v];
            }
            if (u==v) return u;
        }
        
        for (int k=LOG_V-1; k>=0; k--) {
            if (parent[k][u] != parent[k][v]) {
                u = parent[k][u];
                v = parent[k][v];
            }
        }
        
        return parent[0][u];
    }
    
    int depth(int u)
    {
        return dpth[u];
    }
};
```

### 強連結成分分解

scc( )は強連結成分分解後の頂点数を返す.

**O(|V|+|E|)**

``` {.cpp}
const int MAX_V = 100000;
class SCC {
public:
    int V;
    vector<int> G[MAX_V];
    vector<int> rG[MAX_V];
    vector<int> vs;
    bool used[MAX_V];
    int cmp[MAX_V];
    
    void init(int n)
    {
        V = n;
    }
    
    void add_edge(int from, int to)
    {
        G[from].push_back(to);
        rG[to].push_back(from);
    }
    
    void dfs(int v)
    {
        used[v] = true;
        for (int i=0; i<G[v].size(); i++) {
            if (!used[G[v][i]]) dfs(G[v][i]);
        }
        vs.push_back(v);
    }
    
    void rdfs(int v, int k)
    {
        used[v] = true;
        cmp[v] = k;
        for (int i=0; i<rG[v].size(); i++) {
            if (!used[rG[v][i]]) rdfs(rG[v][i], k);
        }
    }
    
    int scc()
    {
        memset(used, 0, sizeof(used));
        vs.clear();
        for (int v=0; v<V; v++) {
            if (!used[v]) dfs(v);
        }
        
        memset(used, 0, sizeof(used));
        int k=0;
        for (int i= (int)vs.size()-1; i>=0; i--) {
            if (!used[vs[i]]) rdfs(vs[i], k++);
        }
        return k;
    }
    
    bool same(int u, int v)
    {
        return cmp[u] == cmp[v];
    }
};
```

### 橋・関節点の列挙

#### LowLink による実装

**O(|V| + |E|)**

**要整備**

``` {.cpp}
class LowLink {
    const int N;
    vector<vector<int>> G;
    set<int> used_v;
    vector<int> ord, low, parent;

    void dfs(int v, int &k)
    {
        used_v.insert(v);
        ord[v] = low[v] = k++;

        for (auto u : G[v]) {
            if (!used_v.count(u)) {
                parent[u] = v;
                dfs(u, k);
                low[v] = min(low[v], low[u]);
            } else if (u != parent[v]) {
                low[v] = min(low[v], ord[u]);
            }
        }
    }

    void calc_lowlink()
    {
        int k = 0;
        dfs(0, k);
    }

public:
    LowLink(int _N) : N(_N), G(_N), ord(_N), low(_N), parent(_N) {}

    vector<int> articulation_point()
    {
        vector<int> res;

        parent[0] = -1;
        calc_lowlink();

        int root_deg = 0;
        for (int i=1; i<N; i++) {
            int p = parent[i];
            if (p == 0) root_deg++;
            else if (ord[p] <= low[i]) {
                res.push_back(p);
            }
        }

        if (root_deg > 1) res.push_back(0);
        sort(res.begin(), res.end());
        res.erase(unique(res.begin(), res.end()), res.end());

        return res;
    }

    vector<PII> bridge()
    {
        vector<PII> res;
        calc_lowlink();
        for (int v=0; v<N; v++) {
            for (auto u : G[v]) {
                if (ord[v] < low[u]) {
                    res.emplace_back(min(v, u), max(v, u));
                }
            }
        }
        return res;
    }

    void add_edge(int u, int v)
    {
        G[u].push_back(v);
        G[v].push_back(u);
    }
};
```

### 橋・二重辺連結成分分解

#### 橋

``` {.cpp}
class LowLink {
public:
    const int N;
    vector<vector<int>> G;

private:
    set<int> used_v;
    vector<int> ord, low, parent;

    void dfs(int v, int &k)
    {
        used_v.insert(v);
        ord[v] = low[v] = k++;

        for (auto u : G[v]) {
            if (u == parent[v]) continue;
            if (!used_v.count(u)) {
                parent[u] = v;
                dfs(u, k);
                low[v] = min(low[v], low[u]);
            } else {
                low[v] = min(low[v], ord[u]);
            }
            if (ord[v] < low[u]) bridges.emplace_back(min(u, v), max(u, v));
        }
    }

public:
    vector<PII> bridges;
    LowLink(int _N) : N(_N), G(_N), ord(_N), low(_N), parent(_N) {}

    void compute_bridge()
    {
        int k = 0;
        bridges.clear();
        dfs(0, k);
    }

    bool is_bridge(int u, int v)
    {
        if (ord[u] > ord[v]) swap(u, v);
        return ord[u] < low[v];
    }

    void add_edge(int u, int v)
    {
        G[u].push_back(v);
        G[v].push_back(u);
    }
};
```

#### 二重辺連結成分分解

``` {.cpp}
class BICC : public LowLink
{
public:
    vector<vector<int>> tree;
    vector<vector<int>> comps;
    vector<int> belongs;
    BICC(int _N) : LowLink(_N), belongs(_N, -1) {}

    int bicc()
    {
        compute_bridge();
        for (auto b : bridges) {
            add_component(b.first);
            add_component(b.second);
        }
        add_component(0);
        return comps.size();
    }

    void make_tree()
    {
        tree.resize(comps.size());
        for (auto b : bridges) {
            tree[belongs[b.first]].push_back(belongs[b.second]);
            tree[belongs[b.second]].push_back(belongs[b.first]);
        }
    }

private:
    void add_component(int v)
    {
        if (belongs[v] >= 0) return;
        comps.emplace_back();
        dfs_comp(comps.size() - 1, v);
    }

    void dfs_comp(int id, int v)
    {
        comps[id].emplace_back(v);
        belongs[v] = id;
        for (int u : G[v]) {
            if (belongs[u] >= 0) continue;
            if (is_bridge(u, v)) continue;
            dfs_comp(id, u);
        }
    }
};
```

フロー
------

**有向グラフ**であることに注意する

### 最大流

``` {.cpp}
const int MAX_V = 1000;
    
class MaxFlow {
public:
    struct edge { int to, cap, rev, cost;};
    vector<edge> G[MAX_V];
    bool used[MAX_V];
    
    int V;
    
    MaxFlow() {V=MAX_V;}
    MaxFlow(int v) {
        V = v;
    }
    
    void add_edge(int from, int to, int cap) {
        G[from].push_back((edge){to, cap, (int)G[to].size(), 0});
        G[to].push_back((edge){from, 0, (int)G[from].size()-1, 0});
    }
    
    // 最大流
    int dfs(int v, int t, int f) {
        if (v==t) return f;
        used[v] = true;
        for (int i=0; i<(int)G[v].size(); i++) {
            edge &e = G[v][i];
            if (!used[e.to] && e.cap>0) {
                int d = dfs(e.to, t, min(f, e.cap));
                if (d>0) {
                    e.cap-=d;
                    G[e.to][e.rev].cap += d;
                    return d;
                }
            }
        }
        return 0;
    }
    
    int max_flow(int s, int t) {
        int flow = 0;
        for (;;) {
            memset(used, 0, sizeof(used));
            int f = dfs(s, t, INF);
            if (f==0) return flow;
            flow += f;
        }
    }
};
```

### 最小費用流

``` {.cpp}
class MinCostFlow {
    int V;
    
    int dist[MAX_V];
    int prevv[MAX_V], preve[MAX_V];
    
    MinCostFlow() {V=MAX_V;}
    MinCostFlow(int v) {
        V = v;
    }
    
    void add_edge(int from, int to, int cap, int cost) {
        G[from].push_back((edge){to, cap, (int)G[to].size(), cost});
        G[to].push_back((edge){from, 0, (int)G[from].size()-1, -cost});
    }
    
    // 最小費用流
    int min_cost_flow(int s, int t, int f) {
        int res=0;
        while (f>0) {
            fill(dist, dist+V, INF);
            dist[s]=0;
            bool update=true;
            while (update) {
                update = false;
                for (int v=0; v<V; v++) {
                    if (dist[v]==INF) continue;
                    for (int i=0; i<G[v].size(); i++) {
                        edge &e = G[v][i];
                        if (e.cap>0 && dist[e.to] > dist[v] + e.cost) {
                            dist[e.to] = dist[v] + e.cost;
                            prevv[e.to] = v;
                            preve[e.to] = i;
                            update = true;
                        }
                    }
                }
            }
            
            if (dist[t] == INF) {
                return -1;
            }
            
            int d=f;
            for (int v=t; v!=s; v=prevv[v]) {
                d = min(d, G[prevv[v]][preve[v]].cap);
            }
            f -= d;
            res += d*dist[t];
            for (int v=t; v!=s; v=prevv[v]) {
                edge &e = G[prevv[v]][preve[v]];
                e.cap -= d;
                G[v][e.rev].cap += d;
            }
        }
        return res;
    }
};
```

セグメントツリー
----------------

### RMQ

閉区間 **\[a, b)** で考える.\
queryの呼び出しは, **ST.query(a, b);** のように行う.

``` {.cpp}
class RMQ {
    int n;
    vector<int> dat;
    
public:
    RMQ(int _n) {init(_n);}
    RMQ(){}
    
    void init(int _n) {
        n=1;
        while (n<_n) n*=2;
        dat.resize(2*n-1, INT_MAX);
    }
    
    void update(int k, int a) {
        k += n-1;
        dat[k] = a;
        while (k>0) {
            k = (k-1)/2;
            dat[k] = min(dat[k*2+1], dat[k*2+2]);
        }
    }
    
    int size() {
        return n;
    }
    
    int query(int a, int b, int k, int l, int r) {
        if (r <= a || b <= l) return INT_MAX;
        if (a <= l && r <= b) return dat[k];
        else {
            int vl = query(a, b, k*2+1, l, (l+r)/2);
            int vr = query(a, b, k*2+2, (l+r)/2, r);
            return min(vl, vr);
        }
    }
 
    int query(int l, int r)
    {
        return query(l, r, 0, 0, n);
    }
};
```

BIT
---

dat の添字は 1-indexd で考える

``` {.cpp}
template<class T>
class BIT {
    int n;
    vector<T> dat;

public:
    BIT(int _n) : n(_n), dat(vector<T>(_n+1)) {}

    void add(int i, T x)
    {
        while (i <= n) {
            dat[i] += x;
            i += i & -i;
        }
    }

    T sum(int i)
    {
        T res = 0;
        while (i > 0) {
            res += dat[i];
            i -= i & -i;
        }
        return res;
    }

    // [l, r]
    T sum(int l, int r)
    {
        return sum(r) - sum(l-1);
    }
};
```

サイコロ
--------

``` {.cpp}
enum FACE {TOP, FRONT, RIGHT, LEFT, BACK, BOTTOM}; 
enum MOVE {TOP_TO_FRONT, TOP_TO_RIGHT, TOP_TO_LEFT, TOP_TO_BACK, 
        FRONT_TO_LEFT, FRONT_TO_RIGHT};
        
class Dice {
private:
    vector<int> num, i_num;
    
public:
    
    const int tb[6][4] = {
        {FRONT, TOP, BACK, BOTTOM},
        {RIGHT, TOP, LEFT, BOTTOM},
        {LEFT, TOP, RIGHT, BOTTOM},
        {BACK, TOP, FRONT, BOTTOM},
        {LEFT, FRONT, RIGHT, BACK},
        {RIGHT, FRONT, LEFT, BACK}
    };
    
    Dice() 
    { 
        num.assign(6, -1);
        i_num.resize(6);
        i_num = {1, 3, 5, 2, 4, 6};
    }
    
    Dice(int t, int f) 
    {
        num.resize(6), i_num.resize(6);
        i_num = {1, 3, 5, 2, 4, 6};
        roll(t, f);
    }
    
    void set_identity(vector<int> i) { num = i_num = i; }
    int get(FACE f) { return num[f]; }
    
    void rotate(int move)
    {
        int tmp = num[tb[move][0]];
        rep(i, 3) num[tb[move][i]] = num[tb[move][i+1]];
        num[tb[move][3]] = tmp;
    }
    
    bool roll(int t, int f)
    {
        num = i_num;
        for (int j=0; j<6; j++) {
            for (int i=0; i<4; i++) {
                if (num[0] == t && num[1] == f) return true;
                rotate(FRONT_TO_RIGHT);
            }
            if (j%2) rotate(TOP_TO_FRONT);
            else rotate(TOP_TO_RIGHT);
            if (num[0] == t && num[1] == f) return true; // 必要?
        }
        return false;
    }
    
    void print()
    {
        cerr << "[" << num[TOP] << ", " << num[FRONT] << ", " 
            << num[RIGHT] << "]" << endl;
    };
    
    bool operator == (const Dice &other) { return num == other.num; }
};
```

座標圧縮
--------

### 可逆

``` {.cpp}
int compress(vector<int> x, map<int, int> &zip, vector<int> &unzip)
{
    sort(x.begin(), x.end());
    x.erase(unique(x.begin(), x.end()), x.end());
    
    for (int i=0; i<x.size(); i++) {
        zip[x[i]] = i;
        unzip[i] = x[i];
    }
    return x.size();
}
```

### 不可逆

蟻本 p.150

文字列処理
----------

### ローリングハッシュ

// あとで書く

構文解析
--------

### 例 : Smart Calculator

参考 : https://gist.github.com/draftcode/1357281

#### BNF

    <四則演算> ::= <乗除算> | <四則演算> + <乗除算> | <四則演算> - <乗除算>
    <乗除算>   ::= <括弧か数> | <乗除算> * <括弧か数> | <乗除算> / <括弧か数>
    <括弧か数> ::= ( <四則演算> ) | <数>
    <数>      ::= [数]

#### 実装

``` {.cpp}
// 四則演算の式
int expr(State &begin)
{
    int ret = term(begin);
    while (true) {
        if (*begin == '+') {
            begin++; // skip '+'
            ret += term(begin);
        } else if (*begin == '-') {
            begin++;
            ret -= term(begin);
        } else {
            break;
        }
    }
    return ret;
}

// 乗除算
int term(State &begin)
{
    int ret = factor(begin);
    while (true) {
        if (*begin == '*') {
            begin++;
            ret *= factor(begin);
        } else if (*begin == '/') {
            begin++;
            ret /= factor(begin);
        } else {
            break;
        }
    }
    return ret;
}

// 括弧か数
int factor(State &begin)
{
    if (*begin == '(') {
        begin++; // skip '('
        int ret = expr(begin);
        begin++; // skip ')'
        return ret;
    } else {
        return number(begin);
    }
}

// 数字
int number(State &begin)
{
    int ret = 0;
    while (isdigit(*begin)) {
        ret *= 10;
        ret += (*begin - '0');
        begin++;
    }
    return ret;
}
```

数学的なこと
------------

### 最大公約数・最小公倍数

・最大公約数

``` {.cpp}
__gcd(a, b)
```

・最小公倍数\
a \* b = LCM(a, b) \* GCD(a, b) の関係を利用する

``` {.cpp}
ll lcm(ll a, ll b)
{
    return a*b/__gcd(a, b);
}
```

### くり返し二乗法

``` {.cpp}
ll pow_mod(ll x, ll y)
{
    ll res=1;
    for (; y>0; y>>=1, x=(x*x) % MOD) {
        if (y&1) res = (res*x) % MOD;
    }
    return res;
}
```

### 組み合わせ

MOD を法とした組み合わせ ${}_n \mathrm{C} _r$ を求める

``` {.cpp}
ll pow_mod(ll x, ll y)
{
    ll res=1;
    for (; y>0; y>>=1, x=(x*x) % MOD) {
        if (y&1) res = (res*x) % MOD;
    }
    return res;
}

vector<ll> fact, fact_inv;
void comb_init(int max_n)
{
    fact.resize(max_n + 1), fact_inv.resize(max_n + 1);
    fact[0] = fact_inv[0] = 1;
    for (int i=1; i <= max_n; i++) {
        fact[i] = fact[i-1] * i % MOD;
        fact_inv[i] = fact_inv[i-1] * pow_mod(i, MOD-2) % MOD;
    }
}

ll comb(int n, int r)
{
    if (n < r) return 0;
    return fact[n] * fact_inv[r] % MOD * fact_inv[n-r] % MOD;
}
```

### 合同式

#### フェルマーの小定理

-   mod が素数の場合, 任意の整数 x に対して,
    $x^p \equiv x \; (mod \; p)$ が成り立つ.
-   特に, x が p で割り切れない場合, $x^{p-1} \equiv 1$ が成り立つ.

#### 逆元

フェルマーの小定理より, mod が素数の場合には,
$a^{-1} \equiv a^{p-2} \; (mod \; p)$ となる.

### 包除原理

・奇数個重なっている部分は引く\
・偶数個重なっている部分は足す

### 行列

#### 基本

``` {.cpp}
typedef vector<int> Vec;
typedef vector<Vec> Mat;
```

#### 積

``` {.cpp}
Mat mul(Mat &A, Mat &B)
{
    Mat C(A.size(), Vec(B[0].size()));
    for (int i=0; i<A.size(); i++) {
        for (int k=0; k<B.size(); k++) {
            for (int j=0; j<B[0].size(); j++) {
                C[i][j] += A[i][k] * B[k][j];
                //C[i][j] %= mod;
            }
        }
    }
    return C;
}
    
Mat pow(Mat A, ll y)
{
    Mat B(A.size(), Vec(A.size()));
    for (int i=0; i<A.size(); i++) B[i][i]=1;
    
    for (; y>0; y>>=1, A=mul(A, A)) {
        if (y&1) B = mul(B, A);
    }
    
    return B;
}
```

#### 一次連立方程式を解く

``` {.cpp}
Vec solve(const Mat &A, const Vec &b)
{
    int n = (int)A.size();
    Mat B(n, Vec(n+1));
    
    for (int i=0; i<n; i++) {
        for (int j=0; j<n; j++) {
            B[i][j] = A[i][j];
        }
    }
    for (int i=0; i<n; i++)
        B[i][n] = b[i];
    
    for (int i=0; i<n; i++) {
        int pivot = i;
        for (int j=i; j<n; j++) {
            if (abs(B[j][i]) > abs(B[pivot][i])) pivot=j;
        }
        swap(B[i], B[pivot]);
        
        // 不能、不定の場合
        if (abs(B[i][i])<EPS) return Vec();
        
        for (int j=i+1; j<=n; j++) B[i][j] /= B[i][i];
        for (int j=0; j<n; j++) {
            if (i!=j) {
                for (int k=i+1; k<=n; k++) B[j][k] -= B[j][i] * B[i][k];
            }
        }
    }
    
    Vec x(n);
    for (int i=0; i<n; i++) x[i] = B[i][n];
    return x;
}
```

### 数え上げ

#### トポロジカルソート

入次数 0 のノードを順次選んでいく bit DP

ゲーム
------

### 必勝戦略がある

相手と対称な操作をする、偶奇で場合分け など

### 単純なdp

勝ち状態、負け状態をdpで埋める.

``` {.cpp}
is_winning[0] = false;
for (int i=1; i<=N; i++) {
    is_winning[i] = (負けの状態に遷移できるか);
}
cout << (is_winning[初期状態] ? "先手の勝ち" : "後手の勝ち") << endl;
```

### Nim

山iの石の数がAiのとき,

    A1 XOR A2 ... XOR An == 0 -> 負けの状態
    A1 XOR A2 ... XOR An != 0 -> 勝ちの状態

となる.

### Grundy数

負けの状態のGrundy数は0\
各状態のGrundy数は,
遷移できる状態のGrundy数の集合に含まれない最小の非負整数

状態iのGrundy数をGiとすると,

    G1 XOR G2 ... XOR Gn == 0 -> 負けの状態
    G1 XOR G2 ... XOR Gn != 0 -> 勝ちの状態

となる.

メモ
----

### 考察関連

-   全ての木は二部グラフである
-   何かを上書きしていく操作列は逆順に見る
-   平均の最大・最小化は二分探索で解ける (蟻本 p.132)
-   幾何問題でも一応読むべき (やるだけ幾何の可能性あり)

### 数学的な事実

-   M 以下の x の倍数を x=1,...,M について列挙すると,その数の和は M lg M
    ぐらい
-   $10^9$ 以下の正の整数について, 約数の個数は 1344 個で抑えられる

### バグりやすとこ

-   入力を読み終わる前に break してはいけない