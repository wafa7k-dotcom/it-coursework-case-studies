# Amazon's "Related to Items You've Viewed"

A decision support systems study (IT435) of one feature: how does a shopping app help a customer decide what to look at next?

## The proposed model

Amazon has published that it uses item-to-item collaborative filtering [1]. The team used that idea to suggest how this feature could work:

1. Take the customer's last five viewed products.
2. Find products that other customers bought together with them.
3. Remove products bought together fewer than 100 times.
4. Rank by most recent view, then by how often products were bought together, then by rating.

**Example with made-up numbers**, after viewing a phone:

| Product | Bought together | Rating | Result |
|---|---|---|---|
| Screen protector | 800 | 4.5 | Shown first |
| Case | 600 | 4.3 | Shown second |
| Repair screwdriver kit | 5 | 4.7 | Removed: below 100 |

The steps, limits and numbers are the team's assumptions. Amazon has not confirmed them.

## A weakness we saw

After viewing a game console and then a phone, console products still appeared next to the phone accessories. Old, unrelated browsing took space from more useful suggestions.

## Team

Roaa Alhammad, Fay Almesfer, Layla Aldahami, Wareef Alsuwayeh and Wafaa Alluhidan.

## Reference

[1] B. Smith and G. Linden, "Two Decades of Recommender Systems at Amazon.com," *IEEE Internet Computing*, vol. 21, no. 3, pp. 12–18, 2017.
