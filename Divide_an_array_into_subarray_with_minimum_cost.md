# Divide an Array Into Subarrays With Minimum Cost II

## METHOD 1 (Using DP)

### State Definition

`f(i, k, prev)`  
- `i` → current index  
- `k` → elements left to pick  
- `prev` → index of first picked element  
- return → minimum cost from `i` onward

---

## Base Cases
- `k == 0` → return 0  
- `i == n` → return INF  
- use memo `dp[i][k][prev]`

---

## Transition

### 1. Skip current element
```
f(i+1, k, prev)
```

### 2. Take current element

- If more than one element left (`k > 1`)
```
nums[i] + f(i+1, k-1, new_prev)
```

- If last element (`k == 1`)  
  must satisfy distance:
```
i - prev ≤ dist
```

---

## Final Call
First element always chosen:

```
f(1, k-1, 0) + nums[0]
```

**Complexity:** O(n²k)

---

## Code

```cpp
class Solution {
public:
    long long f(int i, int k, int dist, int prev,
                vector<int>& nums,
                vector<vector<vector<long long>>> &dp){

        if(k == 0) return 0;
        if(i == nums.size()) return 1e15;

        if(dp[i][k][prev] != -1)
            return dp[i][k][prev];

        long long score = f(i+1, k, dist, prev, nums, dp);

        if(k > 1){
            if(prev == 0)
                score = min(score,
                    nums[i] + f(i+1, k-1, dist, i, nums, dp));
            else
                score = min(score,
                    nums[i] + f(i+1, k-1, dist, prev, nums, dp));
        }

        if(k == 1 && i <= dist + prev)
            score = min(score,
                nums[i] + f(i+1, 0, dist, prev, nums, dp));

        return dp[i][k][prev] = score;
    }

    long long minimumCost(vector<int>& nums, int k, int dist) {
        vector<vector<vector<long long>>> dp(
            nums.size(),
            vector<vector<long long>>(k,
                vector<long long>(nums.size(), -1))
        );

        return f(1, k-1, dist, 0, nums, dp) + nums[0];
    }
};
```

## METHOD 2 (Using Two Ordered Set)
# Optimized Sliding Window Approach – Minimum Cost II

## Core Idea

We must select:

- `nums[0]` → always included  
- `nums[i]` → last element of subarray  
- **k-2 smallest elements** from window  
  `[i - dist … i-1]`

So problem reduces to:

> Maintain sum of smallest (k-2) elements in a sliding window efficiently.

---

## Data Structure

### Two Multisets

- `st1` → stores **k smallest elements**  
- `st2` → stores remaining larger elements  
- `sm` → sum of elements in `st1`

This allows:

- Insert → O(log n)  
- Delete → O(log n)  
- Get sum of smallest k → O(1)

---

## Container Operations

### adjust()

Maintains invariant:

```
size(st1) == k
```

- If st1 too small → move smallest from st2  
- If st1 too big → move largest from st1 to st2

---

### add(x)

- If x is large → put in st2  
- Else → put in st1 and update sum  
- Then call adjust()

---

### erase(x)

- Remove from correct set  
- Update sum if removed from st1  
- Then adjust()

---

## Main Algorithm

1. Create container of size `k-2`
2. Initialize with elements `nums[1]` to `nums[k-2]`
3. Slide the window for every possible last element `i`

For each `i`:

- Remove element going out of range  
- Add new element entering  
- Cost = `cnt.sum() + nums[i]`

Finally add `nums[0]`.

---

## Complexity

- Each operation → O(log n)  
- Total → **O(n log n)**  
- Space → O(n)

---

## C++ Code

```cpp
class Container {
public:
    Container(int k) : k(k), sm(0) {}

    void adjust() {
        while (st1.size() < k && !st2.empty()) {
            int x = *st2.begin();
            st1.insert(x);
            sm += x;
            st2.erase(st2.begin());
        }

        while (st1.size() > k) {
            int x = *prev(st1.end());
            st2.insert(x);
            st1.erase(prev(st1.end()));
            sm -= x;
        }
    }

    void add(int x) {
        if (!st2.empty() && x >= *st2.begin())
            st2.insert(x);
        else {
            st1.insert(x);
            sm += x;
        }
        adjust();
    }

    void erase(int x) {
        auto it = st1.find(x);
        if (it != st1.end()) {
            st1.erase(it);
            sm -= x;
        } else {
            st2.erase(st2.find(x));
        }
        adjust();
    }

    long long sum() {
        return sm;
    }

private:
    int k;
    multiset<int> st1, st2;
    long long sm;
};

class Solution {
public:
    long long minimumCost(vector<int>& nums, int k, int dist) {
        int n = nums.size();

        Container cnt(k - 2);

        for (int i = 1; i < k - 1; i++)
            cnt.add(nums[i]);

        long long ans = cnt.sum() + nums[k - 1];

        for (int i = k; i < n; i++) {
            int j = i - dist - 1;

            if (j > 0)
                cnt.erase(nums[j]);

            cnt.add(nums[i - 1]);

            ans = min(ans, cnt.sum() + nums[i]);
        }

        return ans + nums[0];
    }
};
```

---

## Key Takeaways

- Maintain smallest k elements using two multisets  
- Sliding window enforces distance constraint  
- Much faster than DP  
- Classic technique for “k smallest in window” problems

## METHOD 3 (BIT concept also)

# Optimized Sliding Window Approach – Minimum Cost II

## Core Idea

We must select:

- `nums[0]` → always included  
- `nums[i]` → last element of subarray  
- **k-2 smallest elements** from window  
  `[i - dist … i-1]`

So problem reduces to:

> Maintain sum of smallest (k-2) elements in a sliding window efficiently.

---

## Data Structure

### Two Multisets

- `st1` → stores **k smallest elements**  
- `st2` → stores remaining larger elements  
- `sm` → sum of elements in `st1`

This allows:

- Insert → O(log n)  
- Delete → O(log n)  
- Get sum of smallest k → O(1)

---

## Container Operations

### adjust()

Maintains invariant:

```
size(st1) == k
```

- If st1 too small → move smallest from st2  
- If st1 too big → move largest from st1 to st2

---

### add(x)

- If x is large → put in st2  
- Else → put in st1 and update sum  
- Then call adjust()

---

### erase(x)

- Remove from correct set  
- Update sum if removed from st1  
- Then adjust()

---

## Main Algorithm

1. Create container of size `k-2`
2. Initialize with elements `nums[1]` to `nums[k-2]`
3. Slide the window for every possible last element `i`

For each `i`:

- Remove element going out of range  
- Add new element entering  
- Cost = `cnt.sum() + nums[i]`

Finally add `nums[0]`.

---

## Complexity

- Each operation → O(log n)  
- Total → **O(n log n)**  
- Space → O(n)

---

## C++ Code

```cpp
class Container {
public:
    Container(int k) : k(k), sm(0) {}

    void adjust() {
        while (st1.size() < k && !st2.empty()) {
            int x = *st2.begin();
            st1.insert(x);
            sm += x;
            st2.erase(st2.begin());
        }

        while (st1.size() > k) {
            int x = *prev(st1.end());
            st2.insert(x);
            st1.erase(prev(st1.end()));
            sm -= x;
        }
    }

    void add(int x) {
        if (!st2.empty() && x >= *st2.begin())
            st2.insert(x);
        else {
            st1.insert(x);
            sm += x;
        }
        adjust();
    }

    void erase(int x) {
        auto it = st1.find(x);
        if (it != st1.end()) {
            st1.erase(it);
            sm -= x;
        } else {
            st2.erase(st2.find(x));
        }
        adjust();
    }

    long long sum() {
        return sm;
    }

private:
    int k;
    multiset<int> st1, st2;
    long long sm;
};

class Solution {
public:
    long long minimumCost(vector<int>& nums, int k, int dist) {
        int n = nums.size();

        Container cnt(k - 2);

        for (int i = 1; i < k - 1; i++)
            cnt.add(nums[i]);

        long long ans = cnt.sum() + nums[k - 1];

        for (int i = k; i < n; i++) {
            int j = i - dist - 1;

            if (j > 0)
                cnt.erase(nums[j]);

            cnt.add(nums[i - 1]);

            ans = min(ans, cnt.sum() + nums[i]);
        }

        return ans + nums[0];
    }
};
```

---

## Key Takeaways

- Maintain smallest k elements using two multisets  
- Sliding window enforces distance constraint  
- Much faster than DP  
- Classic technique for “k smallest in window” problems



