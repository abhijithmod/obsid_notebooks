---
{"dg-publish":true,"permalink":"/maths/probability/","tags":["MATHS","PROBABILITY"],"dg-note-properties":{"professor":"TONY","date":"14-11-2026","subjet":"MATHS","tags":["MATHS","PROBABILITY"]}}
---

#### RANDOM EXPERIMENTS :
any experiment in which outcome cannot be predicted even after repeating the experiment under the same conditions

#### sample space :
set of possible outcomes of the random experiment S = {H, T}

#### EVENT :
any subset of sample space

### Definitions of probability :

1) **classical approach** : This approach is used when all possible outcomes have an equal chance of occurring. 
   P(A) = favorable outcomes / total outcomes

2) **frequancy approach** : Probability is calculated based on the number of times an event occurs when an experiment is repeated many times under the same conditions.
   P(A) = number of times **A** occurs / total number of trials
   
3) **Axiomatic approach** : Probability is defined using three basic mathematical rules (axioms).
   - non-negativity : P(A) >= 0
   - probability of the sample space : P(S) = 1
   - Additivity: If A and B are mutually exclusive events : P(A U B) = P(A) + P(B)

#### independent events :
2 events A and B are said to be independent if occurance of A is not related to occurance of B and viceversa 

#### conditional probability :

2 events A & B
- P(A | B) -> probability of occurance of A given that B has occured 
   P(A | B) = P(A n B) / P(B)
- P(A n B) -> probability of occurance of A and B 
   P(B | A) = P(A n B) / P(A)

if A and B are independent events : 
		P(A | B) = P(A)
		P(A n B) / P(B) = P(A)
		**P(A n B) = P(A) . P(B)**


? a fair dice is tossed twice 

	a) find p(getting 4, 5, or 6 in the first toss and 1, 2, 3, or 4 on second)

			p(getting 4, 5, or 6 on first) = 3/6
			p(getting 1, 2, 3, or 4 on second) = 4/6 
			
			p(getting both true) = 
			P(A n B) = P(A) . P(B) - (because these 2 are independent events)
			P(A n B) = 3/6 . 4/6 = 12/36
			
	b) p ( not getting 7 or 11 as sum) 	
			
			getting 7 as sum :
			(1,6), (6,1), (2,5), (5,2), (3,4), (4,3) 
			total 6 ways
			
			getting 11 as sum :
			(5,6), (6,5)
			total 2 ways
			
			P(getting 7 or 11 as sum) = 6/36 + 2/36 = 8/36
			
			P(not getting 7 or 11 as sum) = 1 - 8/36



### Bayes theorem

Bayes' Theorem is used to **find the probability of an event based on new information or evidence that has already occurred.**

$$
P(A | B) = P(B | A) P(A)  /  P(B)
$$

#### Random Variable

A **Random Variable** is a numerical value assigned to the outcome of a random experiment.

In simple words:

A random variable converts the outcomes of an experiment into numbers.

**TYPES :**
- Discrete RV : A random variable is called discrete if it takes a finite or countably infinite set of values with non-zero probabilities. 
  In simple words: Values can be counted.
- Continues RV : A random variable is continuous if it can take values in an interval.
  In simple words: It can take any value within a given range.

| descrete                                      | continues                        |
| --------------------------------------------- | -------------------------------- |
| countable values                              | values within an interval        |
| usually obtained by counting                  | usually obtained by measuring    |
| eg : number of students                       | eg : height of students          |
| uses PMF                                      | uses PDF                         |
| probability distributions : binomial, poisson | exponential, **normal**, uniform |

