# Amazon's "Related to Items You've Viewed"

A decision support systems study (IT435) of one feature on Amazon.sa.

**The decision:** after viewing a product, what should the shopper buy with it or compare it to?

**The support:** the feature narrows thousands of listings to a short list based on what the shopper viewed. Each product appears with its price, average rating and number of ratings.

## The proposed model

Amazon has published that it uses item-to-item collaborative filtering [1]. The team used that idea to suggest how this feature could work:

**Data it would need**

| Attribute | Why |
|---|---|
| Viewed products | The starting point for finding related items |
| View date | Gives recent views more weight |
| Co-purchase count | Shows how strongly two products are related |
| Average rating | Separates products with close co-purchase counts |
| Category | Keeps suggestions relevant, such as accessories for a phone |

**Steps**

1. Take the customer's last five viewed products.
2. Find other products that buyers of those items also bought.
3. Remove products with a co-purchase count below 100.
4. Rank by most recent view, then by co-purchase count. Use the rating when counts are close.

**Example with made-up numbers**, after viewing a phone:

| Product | Co-purchase count | Rating | Result |
|---|---|---|---|
| Screen protector | 800 | 4.5 | Shown first |
| Case | 600 | 4.3 | Shown second |
| Repair screwdriver kit | 5 | 4.7 | Removed: below 100 |

The attributes, steps, limits and numbers are the team's assumptions. Amazon has not confirmed them.

## A weakness we saw

After viewing a game console and then a phone, console products still appeared next to the phone accessories. Old, unrelated browsing took space from more useful suggestions.

## Team

Roaa Alhammad, Fay Almesfer, Layla Aldahami, Wareef Alsuwayeh and Wafaa Alluhidan.

## Reference

[1] B. Smith and G. Linden, "Two Decades of Recommender Systems at Amazon.com," *IEEE Internet Computing*, vol. 21, no. 3, pp. 12–18, 2017.
