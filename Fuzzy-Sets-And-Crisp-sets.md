Let us consider a set A, then the proposition that “x is a member of A” can have either a true value or false value in the binary valued logic, represented as 0 or 1. But, in the fuzzy logic, “x is a member of fuzzy set A” may be true to some degree, expressed as the degree of truth in the closed interval [0,1]. The extreme values of this interval, 0 and 1, then represent, respectively, the total denial and affirmation of the membership in a given fuzzy set. Thus, fuzzy sets can express gradual transitions from membership to non-membership and vice versa. 

To make it simpler let us consider the case of how we describe the weather, we can without any problem or (vagueness in thought) can say today is 'Sunny' or today is 'Cloudy'. But how can we help a computer make this decision?

In the binary world, one can say that if less than 30% of the sky is covered by clouds (and it is day time, very important condition :smile: ) then it is 'Sunny'. Alright, but what if the sky is only 32 % covered by clouds, does a 2% increase in the cloud make it cloudy? Not necessarily, but in the binary world, it is not possible to accommodate this because if I go on increasing the threshold (30% to 32% and so on) eventually I can end up with even 100% as 'Sunny'.
To deal with this problem let we can use Fuzzy logic.

In the set terminology, let A be a crisp set denoting Sunny days, then x is a member of A can be represented by a **characteristic function**
 
&#x3BC;<sub>A</sub>(x)=1 if x&#x2264;30%   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 otherwise

Now if we have A as a Fuzzy set denoting the "degree of Sunny", "Truthfulness of Sunny day",and we define x degree of truth value by a **membership function**

&#x3BC;<sub>A</sub>(x)=1 - <sup>x</sup>/<sub>100</sub> 

Then, for different values of x we get:
 <table style="width:100%">
  <tr>
    <th>x</th>
    <th>Crisp Set A</th>
    <th>Fuzzy Set A</th>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>10</td>
    <td>1</td>
    <td>0.9</td>
  </tr>
<tr>
    <td>20</td>
    <td>1</td>
    <td>0.8</td>
  </tr>
<tr>
    <td>30</td>
    <td>1</td>
    <td>0.7</td>
  </tr>
<tr>
    <td>40</td>
    <td>0</td>
    <td>0.6</td>
  </tr>
<tr>
    <td>50</td>
    <td>0</td>
    <td>0.5</td>
</tr>
<tr>
    <td>60</td>
    <td>0</td>
    <td>0.4</td>
  </tr>
  <tr>
    <td>70</td>
    <td>0</td>
    <td>0.3</td>
  </tr>
<tr>
    <td>80</td>
    <td>0</td>
    <td>0.2</td>
  </tr>
<tr>
    <td>90</td>
    <td>0</td>
    <td>0.1</td>
  </tr>
<tr>
    <td>100</td>
    <td>0</td>
    <td>0</td>
  </tr>
</table> 
![Crisp set Vs Fuzzy set](https://github.com/amita-kapoor/Python-Fuzzy/blob/master/Images/figure_1.png)

The code for this is available as [Sunny_day.py](https://github.com/amita-kapoor/Python-Fuzzy/blob/master/Python-Tutorial/Sunny_day.py)