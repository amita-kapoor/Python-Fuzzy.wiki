A fuzzy inference system (FIS) is a nonlinear mapping of input feature vectors to a scalar output [Mendel, 1995]. It consists of four components: Fuzzifier, Rules, Inferences and Defuzzifier.


![Fuzzy Inference System](https://github.com/amita-kapoor/Python-Fuzzy/blob/master/Images/Screenshot%20from%202017-01-15%2021:37:18.png)


**Fuzzifier**
It converts the crisp input to fuzzy inputs (sets). In general if 'x' is crisp input, we apply a function (membership function) f:x --> y
There are various types of membership functions: <br/>
<ol>
<li> <i>Triangular Membership Function: </i> Here we have a triangular curve, mapping x, based on three values a,b,c. 'a' and 'c' are the feet of the triangle on the x-axis, and 'b' is the peak of the triangle. Mathematically, the function is defined as:  </li>

f(x;a,b,c)= 0 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#x2200; x &#x2264; a <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; <sup> (x-a)</sup> / <sub> (b-a)</sub>   &nbsp;&nbsp;&nbsp;  &#x2200; a < x &#x2264; b <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; <sup> (c-x)</sup> / <sub> (c-b)</sub>   &nbsp;&nbsp;&nbsp;  &#x2200; b < x < c <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#x2200; x &#x2265; c <br/>

<li> <i>Trapezoidal Membership Function: </i> The function depends on four parameters a,b,c and d. The parameters 'a' and 'd' determine the feet of the trapezoid, while parameters 'b' and 'c' determine the shoulders of the trapezoid. Mathematically we define it as: <br/>
f(x;a,b,c,d)= 0 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#x2200; x &#x2264; a <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; <sup> (x-a)</sup> / <sub> (b-a)</sub>   &nbsp;&nbsp;&nbsp;  &#x2200; a < x &#x2264; b <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#x2200; b < x &#x2264; c <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; <sup> (d-x)</sup> / <sub>(d-c)</sub>   &nbsp;&nbsp;&nbsp;  &#x2200; c < x < d <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#x2200; x &#x2265; d <br/>

<li> <i> Symmetric Gaussian Membership Function </i>:  Symmetric Gaussian function is defined by two parametrs, s and v. Mathematically it is defined as:</li> </br>
f(x;s,v) = e <sup> -(x-v)<sup>2</sup>/2c<sup>2</sup></sup>

</ol>

