### 1. What is our independent variable? What is our dependent variable?

* Independent variable: type of tasks (a congruent and an incongruent tasks)
* Dependent variable: a time for the performance of the two tasks

### 2. What is an appropriate set of hypotheses for this task? What kind of statistical test do you expect to perform? Justify your choices.

* Null hypothesis H0 The difference between the congruent task and incongruent task population means is zero. (u2 -u1 = u0 = 0)
* Alternative hypothesis H1: The difference between the congruent task and incongruent task population means are different.  (u2 -u1 = u0 =/= 0)

* A z-test and a t-test are both used in hypothesis testing. But, in this case, a t-test is used.
First, we cannot use a z-test because we don’t know the population mean and the population standard deviation. Second, a t-test is used if we have a small sample size (less than 30). For this reason, I decided to used a t-test.

* I use two-tailed test because we want to ensure that two means in hypothesis are the same or different.
I choose a dependent sample test. Since the congruent task and incongruent task is jointly performed in a trial, two tasks are dependent. 

### 3. Report some descriptive statistics regarding this dataset. Include at least one measure of central tendency and at least one measure of variability.

* The sample averages of a congruent task and an incongruent task, X1 and X2, equal 14.05 sec and 22.02 sec, respectively. the sample standard deviations of the congruent task and the incongruent task, s1 and s2, equal 3.56 sec and 4.80 sec, respectively.
What interests me is  the average and the standard deviation of the difference, which equal 7.96(Xd=X2-X1) and 4.86 (sd=s2-s1), respectively.

### 4. Provide one or two visualizations that show the distribution of the sample data. Write one or two sentences noting what you observe about the plot or plots.

* The figure shows distributions of times received on congruent tasks and incongruent tasks. The bars in blue are for a congruent task, while, the bars in red are for an incongruent task. As can be seen, the congruent task takes less time than the incongruent task. 

### 5. What is your confidence level and your critical statistic value? Do you reject the null hypothesis or fail to reject it? Come to a conclusion in terms of the experiment task. Did the results match up with your expectations?

* My confidence level is 95%. Since we want to know that the two population means are the same or not, two-tailed test is followed. The t-score is calculated as follows:
t=(Xd-u0)sdn, where n is difference sample size. So, t-score is approximately 8.021.

* The degree of freedom (df) is 23 (=48/2-1). From the t-table, the critical statistic value is approximately 2.069.

* Since we have a two-tailed test, the p-value is the probability that a t-score having 40 degrees of freedom is extremely less than -8.021 or greater than 8.021. The p-value is close to 0.

* Since t-score (8.021) is much greater than t-critical value (2.069), we declare statistical significance and reject the null hypothesis. In other words, the the congruent task population mean is different from the incongruent task population mean; the incongruent task takes more time than the congruent task.

### Reference
1. https://en.wikipedia.org/wiki/Student%27s_t­test
2. https://en.wikipedia.org/wiki/Central_tendency
3. https://en.wikipedia.org/wiki/Stroop_effect
4. https://faculty.washington.edu/chudler/java/ready.html
5. http://stattrek.com/m/statistics/dictionary.aspx?definition=lurking%20variable
6. http://study.com/academy/lesson/lurking­variable­in­statistics­definition­example.html
7. http://support.minitab.com/en­us/minitab/17/topic­library/modeling­statistics/regression-and­correlation/regression­models/what­is­a­lurking­variable/
8. http://www.philender.com/courses/intro/notes/opdef.html
9. https://en.wikipedia.org/wiki/Operational_definition
10. https://www.google.co.kr/webhp?sourceid=chrome-instant&ion=1&espv=2&es_th=1&ie=UTF­8#newwindow=1&q=operational+definition+in+statistics
11. http://jalt.org/test/bro_8.htm
12. https://en.wikipedia.org/wiki/Validity_(statistics)#Construct_validity
13. https://en.wikipedia.org/wiki/Construct_validity
14. http://www.statisticshowto.com/construct­validity/
15. http://stattrek.com/m/estimation/confidence­interval.aspx
16. http://stattrek.com/m/statistics/dictionary.aspx?definition=parameter
17. https://en.m.wikipedia.org/wiki/Validity_(statistics)
18. https://en.m.wikipedia.org/wiki/Construct_validity
19. http://support.minitab.com/en­us/minitab/17/topic­library/basic­statistics­and-
graphs/hypothesis­tests/basics/null­and­alternative­hypotheses/
20. http://support.minitab.com/en­us/minitab/17/topic­library/basic­statistics­and-
graphs/hypothesis­tests/basics/what­is­a­hypothesis­test/
21. http://www.statisticshowto.com/when­to­use­a­t­score­vs­z­score/
22. http://support.minitab.com/en­us/minitab/17/topic­library/basic­statistics­and-
graphs/hypothesis­tests/tests­of­means/types­of­t­tests/
23. http://support.minitab.com/en­us/minitab/17/topic­library/basic­statistics­and-
graphs/hypothesis­tests/basics/directional­and­nondirectional­hypotheses/
24. http://support.minitab.com/en­us/minitab/17/topic­library/basic­statistics­and-
graphs/hypothesis­tests/basics/what­is­a­critical­value/
25. https://en.wikipedia.org/wiki/Student%27s_t­test#Unpaired_and_paired_two-
sample_t­tests