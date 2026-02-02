## Solution Code

```cpp
class Solution {
public:
    long long f(int i , int k , int dist , int prev , vector<int>& nums, vector<vector<vector<long long>>> &dp){
        if(k == 0) return 0 ;
        if(i == nums.size()) return 1e15 ;
        if(dp[i][k][prev] !=-1) return dp[i][k][prev] ;
        long long score = f(i+1,k,dist,prev,nums,dp) ;
        if(k>1){
            if(prev == 0) score = min(score , nums[i]+f(i+1,k-1,dist,i,nums,dp));
            else score = min(score , nums[i]+f(i+1,k-1,dist,prev,nums,dp));
        }
        if(k == 1 && i <= dist+prev) score = min(score,nums[i]+f(i+1,0,dist,prev,nums,dp));
        return dp[i][k][prev] = score ;
    }
    long long minimumCost(vector<int>& nums, int k, int dist) {
        vector<vector<vector<long long>>> dp(nums.size(),vector<vector<long long>>(k,vector<long long>(nums.size(),-1))) ;
        return f(1,k-1,dist,0,nums,dp)+nums[0];
    }
};
```
