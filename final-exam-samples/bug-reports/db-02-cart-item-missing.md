# DB-02 — Product is missing from the shopping cart

| Field | Details |
| --- | --- |
| Application | [Demoblaze](https://www.demoblaze.com/) |
| Type | Functional defect |
| Severity | High (as reported) |
| Priority | High (as reported) |
| Environment | Google Chrome 144.0.7559.97 |
| Test data | Samsung Galaxy S6 |

## Steps to reproduce

1. Open the first product, Samsung Galaxy S6.
2. Click Add to cart.
3. Wait for the success alert described in the test procedure.
4. Click Cart in the navigation.
5. Check whether the product appears.

## Expected result

Samsung Galaxy S6 is listed in the shopping cart.

## Actual result

The product is missing from the cart.

## Evidence

![Empty cart after the reported add-to-cart attempt](../screenshots/demoblaze-empty-cart.png)

The original screenshot shows an empty cart. It does not independently establish the preceding actions or reproducibility; the login state was not separately specified in this bug report.
