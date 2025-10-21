# 3346-maximum-frequency-of-an-element-after-performing-operations-I
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int maxFrequency(vector<int>& nums, int k, int numOperations) {
        unordered_map<long long,int> cnt;
        map<long long,int> diff;
        for (long long v : nums) {
            cnt[v]++;
            diff[v - k]++;
            diff[v + k + 1]--;
        }
        vector<long long> events;
        for (auto &p : diff) events.push_back(p.first);
        vector<long long> exacts;
        exacts.reserve(cnt.size());
        for (auto &p : cnt) exacts.push_back(p.first);
        sort(exacts.begin(), exacts.end());
        int ans = 1;
        long long active = 0;
        size_t ptr = 0;
        for (size_t i = 0; i < events.size(); ++i) {
            long long L = events[i];
            active += diff[L];
            long long R = (i + 1 < events.size()) ? events[i+1] - 1 : L;
            if (L > R) continue;
            int max_exact = 0;
            while (ptr < exacts.size() && exacts[ptr] < L) ++ptr;
            size_t q = ptr;
            while (q < exacts.size() && exacts[q] <= R) {
                max_exact = max(max_exact, cnt[exacts[q]]);
                ++q;
            }
            ans = max(ans, (int)min<long long>(active, (long long)max_exact + numOperations));
        }
        return ans;
    }
};
