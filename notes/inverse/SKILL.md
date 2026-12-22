# Inverse powers at the boundary

Question. A sensor outputs a uniform random number U strictly between zero and one. Every observed reciprocal is finite. Can a planner use a finite population average of 1/U?

Decision. No. For a real power p, integrate u^p over (0,1). For p greater than -1 the answer is 1/(1+p). At p = -1 the integral from epsilon to one is log(1/epsilon). Below -1 the lower endpoint also makes the integral diverge.

Check. For the reciprocal, each interval from 2^(-j-1) to 2^(-j) adds log 2, forever. For the inverse square root, the whole integral is only 2. Replacing U by max(U,0.01) gives a finite reciprocal mean of 1 + log 100, but describes a different sensor. A finite sample cannot settle the boundary question.
