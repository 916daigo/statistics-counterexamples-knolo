# Rare events and reversed conditionals

Question. A detector flags 99% of true events. Only 1% of non-events trigger it. Does a flag mean there is a 99% chance of a true event?

Decision. The base rate is missing. Sensitivity conditions on a true event. The question conditions on a flag.

Check. In a population of 10,000 with exactly 100 true events, the given rates yield 99 true flags and 99 false flags. Only half the flags are correct. Keeping the same rates but using 5,000 events gives 4,950 true flags and 50 false flags, making 99% of flags correct.

For prevalence q, divide 0.99q by 0.99q + 0.01(1-q). Ask which population supplied q and whether the two detector rates transfer to that population.
