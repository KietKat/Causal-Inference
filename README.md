I became more interested in Causal Inference during a recent internship, where I was finally asked "So what?" multiple times after presenting my data findings. It is also fascinating to see how people carelessly write a statement that implies causality between one event and another. 

Take, for example, [LinkedIn Best 50 Colleges for Long-term Career Success](https://www.linkedin.com/pulse/linkedin-top-colleges-2026-50-best-long-term-career-success-6gyze/). Its methodology tracks various pillars, including **Job placement**, **Internships and Recruiter Demand**, **Career Success**, **Network Strength**, **Knowledge Breadth**. While these sound impressive at a glance, drawing causal conclusions from them poses serious econometric issues:

- **Job placement** and **Network Strength** are two highly correlated pillars; having both of them in our estimation for career outcome may be inflate the effect of one same variable. 
- **Career Success** is very confounded by various factors, such as family profile (high-profile family may have more connections which their children can benefit from), which happens before college enrollment.
- **Network Strength** can be much strong, since small, wealthy, prviate colleges have more resource and history to adopt this strength, comparing to big state school. It is no coincidence that 43 out of the top 50 schools listed are private.

That being said, it is too generalized to say this list include "the 50 U.S. schools that best set their graduates up for career success". Correlation is being packaged and sold as causation.

I started this series to as an "unofficial" independent study during my time at Nova, to document what I have already learnt and will learn! Hopefully, it can help people who are also interested in interpreting statistics in a more responsible way.

The structure of the this repo would look like this:

### P0 Introduction:

- Fundamental problem of causal inference
- Potential Outcome, Counterfactuals
- Estimator: ATE, ATT, ATC, CATE, measure of association vs causal estimator
- Directed Acyclic graph

### P1 Graphical Causal Modeling and Bias
- Assumptions
- Third Variables: Confounders, Mediators, Colliders
- Backdoor Adjustments

### P5 Instrumental Variables

### P6 Compliance and LATE