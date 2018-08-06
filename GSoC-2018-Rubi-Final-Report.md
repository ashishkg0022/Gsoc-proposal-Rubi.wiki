## About me :

My name is Ashish Kumar Gaurav. I am an undergraduate student at IIT kharagpur. My GSoC project was to complete rubi intgeration module, making it stable and in working state and add missing utility functions.

## About Rubi

Rubi consists of about 10,000 rules to cover a wide variety of indefinite integration. Currently SymPy uses algorithms for indefinite integration which are slow and presents results which are not simplified. Rubi utilizes a set of well defined rules which makes it smart to present the results in a more symmetric and simplified manner.

Last year, Abdullah Javed Nesar and Arihant Parsoya, worked on it as Google Summer of Code project. But there was a lot of work to do, as the rules raise exceptions or give wrong results. This year my aim was to fix those and run make test cases.

## Community Bonding Period

I started my work much before the coding period started. The major done in this period included:

* Removed the repeated definition of constraint. Previously for each rule a constraint was defined. So this caused in the redefining of many constraints. So, I added a `constraints.py` which contains unique constraints, and the rules importing as required.

* Removed `lambda` completely from `constraints` and `replacement rule`.

In addition to these, I fixed few issues of parsetools. Also, I tried to make a new structure of rubi with `combined constraints`, but that would have been slow. So that was dropped.

## Coding Period
