# Probability

## Question

There is a bag with two hats in it: one red and one blue. Every time you pick a red hat, you add another red hat back to the bag. Every time you pick a blue hat, you add another blue hat back to the bag. Run these iterations 100 times. For every iteration, print the hat picked, the total number of hats in the bag, and the probability of selecting a red or blue hat.

There is a bag with two hats in it: one red and one blue. Every time you pick a red hat, you add a blue hat back to the bag. Every time you pick a blue hat, you add a red hat back to the bag. Run these iterations 100 times. For every iteration, print the hat picked, the total number of hats in the bag, and the probability of selecting a red or blue hat.

The first prompt's code output stabilized at a 70-30 probability for red and blue hats, whereas for the second prompt, it was 50-50. Why is this the case?

## Answer

### First Case (Self-Reinforcing Selection)
- If you pick a red hat, you add another red hat back to the bag.
- If you pick a blue hat, you add another blue hat back to the bag.
- This leads to a rich-get-richer effect (a type of reinforcement learning).

Initially, there is an equal probability of picking red or blue. However, as soon as one color is picked slightly more often by chance, that color becomes more frequent in the bag. Since the probability of picking a color depends on its frequency, this causes a positive feedback loop—the more a color appears, the more likely it is to be picked.

Over time, this results in an imbalance in probabilities. The system tends to settle into a state where one color is significantly more frequent than the other. Empirically, this often converges to around 70% red and 30% blue (though the exact ratio depends on randomness in the early iterations).

### Second Case (Balancing Selection)
- If you pick a red hat, you add a blue hat back to the bag.
- If you pick a blue hat, you add a red hat back to the bag.
- Here, instead of reinforcing the same color, the system balances itself.

If red is picked, blue is added, keeping their proportions stable. If blue is picked, red is added, again keeping the balance. This prevents any positive feedback loops and instead keeps the ratio close to 50-50, regardless of the number of iterations.

### Why 70-30 and Not 100-0 in the First Case?
- Since the process is stochastic (random), there is a natural drift in the early steps.
- If one color gains an advantage early, it tends to maintain it due to reinforcement.
- However, extreme dominance (100% of one color) is rare because the other color still has a small probability of being picked, preventing complete extinction.

This is related to **Polya’s Urn Model**, which describes a similar phenomenon in probability theory.

### Conclusion
- The first case leads to an unstable distribution with one color dominating but not completely taking over (**rich-get-richer** effect).
- The second case enforces a stable equilibrium (**50-50**), as each selection balances the ratio.
- This explains why the first experiment drifts towards **70-30**, while the second remains **50-50**.

---

# The Birthday Paradox

## Question

Explore why the Birthday Paradox reaches a 50% probability with just 23 students.

## Answer

The Birthday Paradox states that in a group of just **23 people**, there is a **50% chance** that at least two of them share a birthday. This seems paradoxical because 23 is much smaller than 365 (the number of possible birthdays), but it happens due to the rapid growth in the number of possible pairs.

### Why Does It Reach 50% with Just 23 People?
The key idea is that we are not comparing one person to a fixed date but rather comparing every person to every other person. This makes the probability grow exponentially as the group size increases.

### Step-by-Step Probability Calculation
To understand this, let’s calculate the probability that **no two people** share a birthday, then subtract it from 1 to get the probability that at least two share a birthday.

1. **First person:** Can have any of the 365 days → Probability = 1
2. **Second person:** Must have a different birthday → Probability = 364/365
3. **Third person:** Must have a different birthday than the first two → Probability = 363/365
4. **Fourth person:** Must have a different birthday than the first three → Probability = 362/365
5. ... and so on.

For 23 people, the probability that no two share a birthday is:

$$
P(\text{no shared birthday}) = \frac{365}{365} \times \frac{364}{365} \times \frac{363}{365} \times \dots \times \frac{343}{365}
$$

Computing this gives **≈ 0.4927 (or 49.27%)**.

Thus, the probability that **at least two people share a birthday** is:

$$
\[ 1 - P(\text{no shared birthday}) = 1 - 0.4927 ≈ 50.73% \]
$$

### Why Does This Happen So Fast?
#### 1. Rapid Growth of Pairs
- With **23 people**, we have \( \binom{23}{2} = 253 \) unique pairs.
- Even though there are **365 possible birthdays**, **253 comparisons** give a high chance of a match.
- The number of pairs grows quadratically (**∝ n²**), while the number of possible birthdays (**365**) is fixed.

#### 2. Probabilities Multiply Quickly
- The probability of keeping birthdays unique **shrinks fast**, as each new person has fewer available options.
- After **23 people**, the probability of no shared birthday drops below **50%**.

### Intuition: Why Not Just 365/2 ≈ 182?
- A naive guess would be that we need **182 people** for a 50% probability (since 182 is half of 365).
- But this would be true **only if we were comparing each person to a fixed birthday**, not to each other.
- Since we check **all pairs**, the number of comparisons grows much faster than the group size.

### Conclusion
- The **Birthday Paradox** happens because the **number of possible birthday pairs** grows much faster than the number of available birthdays.
- Even with just **23 people**, the probability of at least one match reaches **50%**.

---

# The Assignment Problem

## Algorithm

> for i = 0 to power(2, N) do  
> &nbsp;&nbsp;&nbsp;&nbsp;dp[i] = INFINITY  
> dp[0] = 0  
>   
> for mask = 0 to power(2, N) do  
> &nbsp;&nbsp;&nbsp;&nbsp;x = count_set_bit(mask)  
> &nbsp;&nbsp;&nbsp;&nbsp;for j = 0 to N do  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if j-th bit is not set in mask then  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[mask | (1<<j)] = min(dp[mask | (1<<j)] , dp[mask] + cost[x][j])  
>   
> return dp[power(2, N)-1]


## Code

```python
n = int(input().strip())
cost = []

for _ in range(n):
    cost.append(list(map(int, input().split())))

dp = []
num = pow(2,n)
dp.append(0)

for i in range(1,num):
    dp.append(100000)

def count_set_bit(mask):
    count = 0
    mask_bin = bin(mask)[2:]
    for i in range(len(mask_bin)):
        if mask_bin[i] == '1':
            count += 1
    return count

for mask in range(num):
    x = count_set_bit(mask)
    mask_bin = format(mask, f'0{n}b')
    mask_bin = mask_bin[::-1]
    for j in range(n):    
        if mask_bin[j] != '1':
           dp[mask | (1<<j)] = min(dp[mask | (1<<j)], dp[mask] + cost[x][j])

print(dp[pow(2,n) - 1])
```

---

# Weird Algorithm

The Weird Algorithm (also known as the Collatz Conjecture) operates on a positive integer n. If n is even, it is divided by 2; if odd, it is multiplied by 3 and incremented by 1. This process repeats until n becomes 1, producing a sequence of numbers.

```python
n = int(input().strip())
arr = []

arr.append(n)
while n != 1:
    if n % 2 == 0:
        n = int(n / 2)
    else:
        n = int((n * 3) + 1)
    arr.append(n)

print(*arr)
```

---

# Missing Number

You are given numbers from 1 to n with one missing, and your task is to find the missing number.

```python
n = int(input().strip())
arr = list(map(int,input().strip().split()))
new_arr = []
for i in range(1,n+1):
    new_arr.append(i) 

print(sum(new_arr) - sum(arr))
```

---

# Repetitions

You are given a DNA sequence: a string consisting of characters A, C, G, and T. Your task is to find the longest repetition in the sequence. This is a maximum-length substring containing only one type of character.

```python
text = input().strip()

max_count = 1
count = 1
c = text[0]

for i in range(1, len(text)):
    if text[i] == c:
        count += 1
        max_count = max(max_count,count)
    else:
        max_count = max(max_count,count)
        count = 1
        c = text[i]

print(max_count)
``` 