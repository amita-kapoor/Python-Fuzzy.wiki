Let us consider a set A, then the proposition that “x is a member of A” can have either a true value or false value in the binary valued logic, represented as 0 or 1. But, in the fuzzy logic, “x is a member of fuzzy set A” may be true to some degree, expressed as the degree of truth in the closed interval [0,1]. The extreme values of this interval, 0 and 1, then represent, respectively, the total denial and affirmation of the membership in a given fuzzy set. Thus, fuzzy sets can express gradual transitions from membership to non-membership and vice versa. 

To make it simpler let us consider the case of how we describe the weather, we can without any problem or (vagueness in thought) can say today is 'Sunny' or today is 'Cloudy'. But how can we help a computer make this decision?

In the binary world, one can say that if less than 30% of the sky is covered by clouds (and it is day time, very important condition :smile: ) then it is 'Sunny'. Alright, but what if the sky is only 32 % covered by clouds, does a 2% increase in the cloud make it cloudy? Not necessarily, but in the binary world, it is not possible to accommodate this because if I go on increasing the threshold (30% to 32% and so on) eventually I can end up with even 100% as 'Sunny'.
To deal with this problem let we can use Fuzzy logic.

In the set terminology, let A be a crisp set denoting Sunny days, then x is a member of A can be represented by a **characteristic function**
 
&#x3BC;<sub>A</sub>(x)=1 if x&#x2264;30%   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 otherwise

Now if we have A as a Fuzzy set denoting the "degree of Sunny", "Truthfulness of Sunny day", then x degree of truth value is represented by a **membership function**

&#x3BC;<sub>A</sub>(x)=1 - <sup>x</sup>/<sub>100</sub> 