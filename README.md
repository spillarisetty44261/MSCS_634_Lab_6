## Purpose

This lab applies **association rule mining** to real retail transactions to find products that are frequently
bought together. It covers the following steps:

1. Cleaning and exploring the transactional data.
2. Mining frequent itemsets with **Apriori** and **FP-Growth** at the same support threshold.
3. Generating **association rules** and evaluating them with support, confidence and lift.
4. Comparing the two algorithms on output and efficiency.
5. Visualizing every stage with **Seaborn**.

## Key Insights

- **400 frequent itemsets** (300 single items, 95 pairs, 5 triples) and **75 association rules** were found.
  Apriori and FP-Growth produced **identical** itemsets, support values and rules.
- **Most popular items:** White Hanging Heart T-Light Holder (in about 12% of baskets), Jumbo Bag Red Retrospot and Regency
  Cakestand 3 Tier.
- **Strongest rule by lift:** *Wooden Heart Christmas Scandinavian ⇔ Wooden Star Christmas Scandinavian*
  (lift ≈ 27). These two decorations are bought together 27 times more often than chance would predict.
- **Most reliable rule:** *Pink + Roses Regency Teacup ⇒ Green Regency Teacup* (confidence ≈ 0.90, lift ≈ 17).
  Customers who buy two colours of the set almost always complete it.
- **Customers buy coordinated sets.** Nearly every rule links variants of the same product line: Regency teacups,
  Jumbo Bags, Lunch Bags, Charlotte Bags, Bakelike alarm clocks, Gardeners kneeling pads and lunch boxes.
- All rules have **lift > 5**, so they are genuine associations rather than side effects of popular items.
- **Business use:** "complete the set" recommendations, multi-colour bundles, placing product variants next to each other
  in the store or on the website, and coordinated stock planning.

## Apriori vs FP-Growth

- **Output:** identical. Both algorithms are exact.
- **Speed:** FP-Growth was faster at every threshold tested (about 1.2–1.5× in our runs). The largest absolute saving was at the
  lowest threshold (0.01, about 2,000 itemsets).
- **Why:** Apriori generates candidate itemsets level by level and rescans the data to count them. FP-Growth scans
  the data only twice, compresses it into an FP-tree, and mines patterns without generating candidates.
- The speed-up is moderate because `mlxtend`'s Apriori is vectorised with NumPy, while its FP-Growth is written in pure Python.
  The gap still grows as the problem gets harder (lower support).

## Challenges and Decisions

- **Cancellations and adjustments** would count returns as purchases. These were removed.
- **Postage and fee codes** (`POST`, `DOT`, …) appear in many baskets and produced meaningless rules.
  Only real product codes (starting with 5 digits) were kept.
- **Inconsistent product names** (extra spaces, case) split one product into several items. The text was normalized.
- **Mixed countries** blurred country-specific patterns, so the analysis focuses on the UK.
- **Sparse data**: textbook thresholds (0.1+) returned almost nothing, while very low thresholds produced thousands of noisy
  itemsets. After testing several values, **0.02** was chosen.
- **Memory and timing noise**: used a boolean matrix, Apriori's `low_memory=True`, and best-of-3 timings across
  multiple thresholds.
- **Missing CustomerIDs were kept**, because basket analysis works per invoice, not per customer.
