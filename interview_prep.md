# Interview Preparation — Faith Audisa

## Technical Questions

**1. Explain a LEFT JOIN.**  
A LEFT JOIN keeps every row from the left table and adds matching values from the right; unmatched right-side columns are NULL. For example, joining users to transactions keeps users with no transactions, which is useful when measuring retention. In SQL, filtering for `t.user_id IS NULL` identifies users with no matching transaction.

**2. How do you handle missing data?**  
I first measure how much is missing and investigate why. Depending on the context, I may remove a small, random subset, impute values when defensible, or flag informative missingness; I document each decision. In my agent-cleanup project, I imputed and flagged 20 missing amounts. In my rainfall analysis, I flagged two estimated Machakos readings and noted that they made the advisory less certain.

**3. What is the difference between the mean and median?**  
The mean uses every value and is sensitive to outliers; the median is the middle value and is more robust for skewed data. In my PesaPap capstone, median transaction size was about KES 670 across channels, while transaction frequency differed substantially. That helped explain why fee revenue per user varied even when typical transaction size did not.

**4. What does a p-value mean?**  
A p-value is the probability, assuming the null hypothesis is true, of observing a result at least as extreme as the one measured. It is not the probability that the null is true, nor does it measure practical importance. In my capstone, channel retention differed (chi-square p < 0.001; Cramér's V = 0.29). In my onboarding experiment, conversion was 13.8% versus 10.5% (p = 0.005; 95% CI for the difference: +1.0 to +5.7 percentage points). I report effect sizes or intervals alongside p-values.

**5. How would you investigate a sudden drop in sales?**  
First, I would check data completeness, pipeline changes, and tracking. Then I would define when and how large the drop is, compare it with seasonal patterns, and segment by product, branch, channel, and time. I would test plausible causes such as stock, price, or promotion changes, then report evidence and a recommendation. In my Duka board report, laptops explained most of the decline after April: monthly laptop revenue fell from KES 8.1M to KES 5.7M.

## STAR Stories

**1. Finding a data-quality issue before it distorted results**

- **Situation:** While building a PesaPap KPI scorecard, I validated transaction dates against user signup dates.
- **Task:** Decide whether the transaction data was reliable enough to support a growth recommendation.
- **Action:** I found 3,737 of 12,000 transactions (31%, KES 5.0M across 1,749 users) dated before signup. Because the true dates were unknown, I excluded them using `t.txn_date >= u.signup_date`, documented the rule, and used complete months for KPIs.
- **Result:** The KPIs and cohorts used a consistent data base, with the limitation disclosed. The separate onboarding experiment supported a cautious rollout recommendation: +3.3 percentage points in conversion, with an estimated KES 50,000 in additional monthly transaction value—not revenue—and a holdout to confirm the result.

**2. Turning analysis into a stakeholder decision**

- **Situation:** PesaPap's Head of Growth needed to compare the quality of users from five acquisition channels before reallocating next quarter's budget.
- **Task:** Identify which channels brought users who stayed and spent, and communicate the findings for a non-technical decision-maker.
- **Action:** I audited and cleaned the synthetic data, analysed it with SQL, tested channel differences with effect sizes, and presented the results in a dashboard and executive summary. I suppressed small groups to protect privacy.
- **Result:** Month-three retention ranged from 41.5% to 78.1%, and Employer/SACCO users generated 3.8 times the six-month fee revenue per acquired user of SMS users. I recommended a 10% acquisition pilot estimated to add about KES 20,400 in six-month fee revenue per 1,000 users, while noting that the data was synthetic, results were associations rather than causes, and acquisition costs were unavailable.
