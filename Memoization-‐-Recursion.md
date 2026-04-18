const memo = {};
function solve(n) {
        if (n <= 2) return n;
        if (memo[n]) return memo[n];

        memo[n] = solve(n - 1) + solve(n - 2);
        return memo[n];
}

