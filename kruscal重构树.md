## Kruscal重构树
e 为 0 下标
```cpp

struct KruskalTree {
    struct Edge {
        int u, v, w;
    };

    int n, tot, lg;
    vector<int> dsu, dep, rt, val;
    vector<vector<int>> g, fa;

    int find(int x) {
        return dsu[x] == x ? x : dsu[x] = find(dsu[x]);
    }

    // maximum = false: 最小生成树重构
    // maximum = true : 最大生成树重构
    KruskalTree(int n_, vector<Edge> e, bool maximum = true) {
        n = tot = n_;

        dsu.resize(2 * n + 1);
        iota(dsu.begin(), dsu.end(), 0);
        dep.assign(2 * n + 1, 0);
        rt.assign(2 * n + 1, 0);
        val.assign(2 * n + 1, 0);
        g.resize(2 * n + 1);

        sort(e.begin(), e.end(), [&](const Edge &a, const Edge &b) {
            return maximum ? a.w > b.w : a.w < b.w;
        });

        for (auto [u, v, w] : e) {
            u = find(u);
            v = find(v);

            if(u == v) continue;

            ++tot;
            val[tot] = w;
            g[tot].push_back(u);
            g[tot].push_back(v);

            dsu[u] = dsu[v] = tot;
        }

        lg = 1;
        while((1LL << lg) <= tot) lg++;

        fa.assign(tot + 1, vector<int>(lg));

        auto dfs = [&](auto &&self, int u, int f, int root) -> void {
            dep[u] = dep[f] + 1;
            rt[u] = root;
            fa[u][0] = f;

            for (int j = 1; j < lg; j++) {
                fa[u][j] = fa[fa[u][j - 1]][j - 1];
            }

            for (auto v : g[u]) {
                self(self, v, u, root);
            }
        };

        for (int i = 1; i <= tot; i++) {
            if(find(i) == i) {
                dfs(dfs, i, 0, i);
            }
        }
    }

    int lca(int u, int v) {
        if(rt[u] != rt[v]) return 0;

        if(dep[u] < dep[v]) swap(u, v);

        int d = dep[u] - dep[v];
        for (int j = lg - 1; j >= 0; j--) {
            if(d >> j & 1) {
                u = fa[u][j];
            }
        }

        if(u == v) return u;

        for (int j = lg - 1; j >= 0; j--) {
            if(fa[u][j] != fa[v][j]) {
                u = fa[u][j];
                v = fa[v][j];
            }
        }

        return fa[u][0];
    }

    // 不连通返回 -1；同一点返回 0
    int query(int u, int v) {
        if(rt[u] != rt[v]) return -1;
        if(u == v) return 0;
        return val[lca(u, v)];
    }
};

// 使用
vector<KruskalTree::Edge> e(m);
for (auto &[u, v, w] : e) {
    cin >> u >> v >> w;
}

KruskalTree tr(n, e, true);
```