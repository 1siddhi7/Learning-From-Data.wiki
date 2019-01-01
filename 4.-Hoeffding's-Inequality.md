Hoeffding's inequality is an inequality that can be used to prove that learning is actually feasible!

While this [lecture](https://www.youtube.com/watch?v=MEG35RDD7RA&hd=1) explains in detail the connection of hoeffding's inequality to learning, I have made an attempt to practically illustrate the hoeffding's inequality in this page.

**But what is Hoeffding's inequality?**

Consider a simple experiment:

Consider a bin that contains red and green marbles. The proportion of red and green marbles in the bin is such that if we pick a marble at random, the probability that it will be red is &mu; and that it will be green is 1-&mu;. We assume that the value of &mu; is unknown to us.<br/>
We pick a random sample of N independent marbles(with replacement) from this bin and observe the fraction &nu; of red marbles within the sample.<br/>
Can &nu; tell us anything about mu;?

Hoeffding's inequality quantifies the relationship between &mu; and &nu;. It states that for any sample size N,

P[|&nu;-&mu;|>&epsilon;] &le; 2e<sup>-2&epsilon;<sup>2</sup>N</sup>     for any &epsilon; > 0.

Here P[e] denotes the probability of an e. Putting inequality in words, it says that as the sample size N grows, it becomes exponentially unlikely that &nu; will deviate from &mu; by more than tolerance &epsilon;.

