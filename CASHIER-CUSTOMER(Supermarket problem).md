***  Apply Discount Every n Orders (SCENARIO BASED CROSS QNA DURING INTERVIEW *********

There is a supermarket that is frequented by many customers. The products sold at the supermarket are represented as two parallel integer arrays products and prices, where the ith product has an ID of products[i] and a price of prices[i].

When a customer is paying, their bill is represented as two parallel integer arrays product and amount, where the jth product they purchased has an ID of product[j], and amount[j] is how much of the product they bought. Their subtotal is calculated as the sum of each amount[j] * (price of the jth product).

The supermarket decided to have a sale. Every nth customer paying for their groceries will be given a percentage discount. The discount amount is given by discount, where they will be given discount percent off their subtotal. More formally, if their subtotal is bill, then they would actually pay bill * ((100 - discount) / 100).

Implement the Cashier class:

Cashier(int n, int discount, int[] products, int[] prices) Initializes the object with n, the discount, and the products and their prices.
double getBill(int[] product, int[] amount) Returns the final total of the bill with the discount applied (if any). Answers within 10-5 of the actual value will be accepted.
 

Example 1:

Input
["Cashier","getBill","getBill","getBill","getBill","getBill","getBill","getBill"]
[[3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]],[[1,2],[1,2]],[[3,7],[10,10]],[[1,2,3,4,5,6,7],[1,1,1,1,1,1,1]],[[4],[10]],[[7,3],[10,10]],[[7,5,3,1,6,4,2],[10,10,10,9,9,9,7]],[[2,3,5],[5,3,2]]]
Output
[null,500.0,4000.0,800.0,4000.0,4000.0,7350.0,2500.0]
Explanation
Cashier cashier = new Cashier(3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]);
cashier.getBill([1,2],[1,2]);                        // return 500.0. 1st customer, no discount.
                                                     // bill = 1 * 100 + 2 * 200 = 500.
cashier.getBill([3,7],[10,10]);                      // return 4000.0. 2nd customer, no discount.
                                                     // bill = 10 * 300 + 10 * 100 = 4000.
cashier.getBill([1,2,3,4,5,6,7],[1,1,1,1,1,1,1]);    // return 800.0. 3rd customer, 50% discount.
                                                     // Original bill = 1600
                                                     // Actual bill = 1600 * ((100 - 50) / 100) = 800.
cashier.getBill([4],[10]);                           // return 4000.0. 4th customer, no discount.
cashier.getBill([7,3],[10,10]);                      // return 4000.0. 5th customer, no discount.
cashier.getBill([7,5,3,1,6,4,2],[10,10,10,9,9,9,7]); // return 7350.0. 6th customer, 50% discount.
                                                     // Original bill = 14700, but with
                                                     // Actual bill = 14700 * ((100 - 50) / 100) = 7350.
cashier.getBill([2,3,5],[5,3,2]);                    // return 2500.0.  7th customer, no discount.
 

Constraints:

1 <= n <= 104
0 <= discount <= 100
1 <= products.length <= 200
prices.length == products.length
1 <= products[i] <= 200
1 <= prices[i] <= 1000
The elements in products are unique.
1 <= product.length <= products.length
amount.length == product.length
product[j] exists in products.
1 <= amount[j] <= 1000
The elements of product are unique.
At most 1000 calls will be made to getBill.
Answers within 10-5 of the actual value will be accepted.




# LeetCode 1357 - Apply Discount Every n Orders  *************************

*************** Problem Summary

A supermarket sells products where:

- `products[i]` = Product ID
- `prices[i]` = Price of product

Each customer places an order represented by:

- `product[j]` = Product ID purchased
- `amount[j]` = Quantity purchased

The bill is:

```text
Σ (price × quantity)
```

Additionally:

```text
Every nth customer gets a discount.
```

---

## Example

```java
n = 3
discount = 50
```

Customer sequence:

```text
1st Customer -> No Discount
2nd Customer -> No Discount
3rd Customer -> 50% Discount

4th Customer -> No Discount
5th Customer -> No Discount
6th Customer -> 50% Discount
```

---

# Intuition

The prices of products never change.

Since price lookup will happen repeatedly for every customer, we should preprocess:

```text
Product ID -> Price
```

using a `HashMap`.

This allows us to fetch product prices in:

```text
O(1)
```

average time.

We also maintain:

```java
customerCount
```

to determine whether the current customer is eligible for a discount.

---

# Approach

### Step 1: Store Product Prices

Build a HashMap:

```java
productId -> price
```

Example:

```text
1 -> 100
2 -> 200
3 -> 300
```

---

### Step 2: Calculate Bill

For every purchased product:

```java
bill += price * quantity
```

Example:

```java
product = [1,3]
amount  = [2,4]
```

Bill:

```text
2 × 100 + 4 × 300
= 1400
```

---

### Step 3: Track Customers

Maintain:

```java
customerCount++
```

for every call of `getBill()`.

---

### Step 4: Apply Discount

If:

```java
customerCount % n == 0
```

then apply:

```java
bill = bill * (100 - discount) / 100.0;
```

---

# Dry Run

### Input

```java
n = 3
discount = 50
```

### Customer 1

```text
Bill = 500
Count = 1

1 % 3 != 0
```

Final:

```text
500
```

---

### Customer 2

```text
Bill = 4000
Count = 2

2 % 3 != 0
```

Final:

```text
4000
```

---

### Customer 3

```text
Bill = 1600
Count = 3

3 % 3 == 0
```

Apply Discount:

```text
1600 × 50%
=
800
```

Final:

```text
800
```

---

# Data Members

```java
private int n;
private int discount;
private int customerCount;

private Map<Integer, Integer> priceMap;
```

### Purpose

| Variable | Purpose |
|-----------|----------|
| n | Every nth customer gets discount |
| discount | Discount percentage |
| customerCount | Tracks customer number |
| priceMap | Product → Price mapping |

---

# Java Solution

```java
class Cashier {

    private int n;
    private int discount;
    private int customerCount;
    private Map<Integer, Integer> priceMap;

    public Cashier(int n, int discount,
                   int[] products,
                   int[] prices) {

        this.n = n;
        this.discount = discount;
        this.customerCount = 0;

        priceMap = new HashMap<>();

        for (int i = 0; i < products.length; i++) {
            priceMap.put(products[i], prices[i]);
        }
    }

    public double getBill(int[] product, int[] amount) {

        customerCount++;

        double bill = 0;

        for (int i = 0; i < product.length; i++) {
            bill += (double) priceMap.get(product[i]) * amount[i];
        }

        if (customerCount % n == 0) {
            bill = bill * (100 - discount) / 100.0;
        }

        return bill;
    }
}
```

---

# Complexity Analysis

## Constructor

Building HashMap:

```text
O(products.length)
```

---

## getBill()

Traversing purchased products:

```text
O(product.length)
```

---

## Space Complexity

HashMap storage:

```text
O(products.length)
```

---

# Constraints Explained

### Product Count

```java
1 <= products.length <= 200
```

At most 200 products exist.

---

### Customer Cart Size

```java
1 <= product.length <= products.length
```

A customer can buy up to all available products.

---

### Quantity

```java
1 <= amount[i] <= 1000
```

Customer may buy up to 1000 units of a product.

---

### Product Price

```java
1 <= prices[i] <= 1000
```

Maximum price of any product is 1000.

---

### Calls to getBill()

```java
At most 1000 calls
```

Meaning at most 1000 customers.

---

# Interview Pitch (30 Seconds)

> Since product prices remain fixed, 
I preprocess them into a HashMap for O(1) price lookup. For every bill,
I compute the subtotal by multiplying quantity with price.
I maintain a running customer counter and whenever the customer number becomes a multiple of n, I apply the given discount percentage. This results in O(k) time per bill calculation and O(m) extra space.

---

# Common Interview Follow-Up Questions

### Q1. Why HashMap?

**Answer**

```text
HashMap provides O(1) average-time price lookup using product IDs.
```

---

### Q2. Can we use an array instead?

**Answer**

Yes.

Since:

```java
productId <= 200
```

we can use:

```java
int[] prices = new int[201];
```

and access price directly using:

```java
prices[id]
```

---

### Q3. Why maintain customerCount?

**Answer**

Discount depends on the order of customer arrivals. We need to know whether the current customer is:

```text
nth
2nth
3nth
...
```

customer.

---

### Q4. Why check `customerCount % n == 0`?

**Answer**

Multiples of `n` satisfy:

```java
count % n == 0
```

which exactly matches:

```text
Every nth customer
```

---

### Q5. What if discount = 100?

**Answer**

Eligible customers pay:

```text
0
```

because the entire bill is discounted.

---

### Q6. Why return double?

**Answer**

Discounted values can be fractional.

Example:

```text
Bill = 999
Discount = 33%
```

Result:

```text
669.33
```

Hence return type is `double`.

---

# Key Takeaway

```text
Preprocess prices using HashMap.
Maintain a customer counter.
Apply discount whenever customerCount % n == 0.
```
