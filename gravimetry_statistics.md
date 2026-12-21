# Gravimetric Determination of Calcium

## Introduction 

Real-world analytes rarely consist of a single component. In order to measure the concentration of a single component of a mixture or solution it becomes necessary to separate out the desired species. A common method of isolating ions from a solution is by precipitation. By adding the correct precipitating agent to a solution it is often possible to selectively precipitate a single ion. After drying the precipitate, the measured mass is used to determine the amount of the unknown in the initial solution.

### Gravimetric analysis and precipitation 

Gravimetric analysis is the general term given to the class of analytical chemistry techniques by which unknowns are quantified by measuring their mass and using the molar mass to determine the concentration of the original sample. In this experiment, we will study the factors that affect how precipitation occurs, the importance of properly collecting and drying the precipitate, and other factors affecting gravimetric analyses. Done properly, gravimetry can be one of the more powerful and useful analyses for solutions of metal ions. That said, a lot of important decisions go into designing a proper gravimetric analysis that yields reliable results. The conditions under which the precipitate is formed are crucial to obtaining a desirable product -- a product that is easily handled and quantified.

In general, there are three manners in which precipitates form: nucleation, particle growth, and homogeneous precipitation. In *nucleation*, the precipitate forms quickly as the insoluble salt escapes solution as fast as possible. As a result, nucleation yields a solid that can be too fine and small to be easily collected and measured using filtration. When the precipitating agent has been added quickly, or all at once, it is very likely that nucleation will occur in order to reach equilibrium quickly.

There are, however, steps that can be taken to encourage the precipitate to form larger crystals that can be more easily collected: *particle growth*. Specifically, heating the solution and applying vigorous stirring of the solution will encourage particle growth and decrease the likelihood of nucleation. Finally, *homogeneous precipitation* is the practice of adding the precipitating agent slowly so that nucleation does not occur. In general, both of these techniques will lead to much larger particle sizes that are easy to collect.

### Hydrates and molar mass 

In this experiment we will be performing a standard gravimetric analysis for determining the calcium ion concentration of solution. A common method of isolating aqueous calcium is by precipitation as a calcium oxalate hydrate salt ($${\rm Ca C_2 O_4} \cdot n {\rm H_2 O}$$). Hydrates are a class of solids that contain some water. Some compounds can exist at multiple levels of hydration -- monohydrates contain 1 mole of water per mole of compound, hexahydrates contain 6 moles of water per mole of compound, etc. Heating hydrates can usually remove at least some of the waters of hydration. Dry, solid compounds that do not contain waters of hydration are called *anhydrous*.

Notice a very important thing about the precipitate formula above: the $$\cdot n {\rm H_2 O}$$ (i.e., a variable number of waters of hydration) indicates that we will not be able to know the exact hydrate formula for the product as made. In fact, it is very possible that the product we will make will include more than one form of the hydrate. As such, we will need to dry (to remove any solvated waters) and partially-dehydrate the product. We will need to dry the precipitate at a specific and constant temperature until the mass of the precipitate no longer changes. As such, we will ensure that we are left with a single hydrate product (with a known molar mass). If we were to either not dry the precipitate, or not dry it until the mass stops changing, we would not know the identity or molar mass of the precipitate, and that would mean that we would not be able to determine the number of moles of the precipitate.

Drying the calcium oxalate product at $$105^{\circ} {\rm C}$$ will lead selectively to the monohydrate ($${\rm Ca C_2 O_4} \cdot {\rm H_2 O}$$) -- that is our goal. Heating the precipitate at a higher temperature will lead to further dehydration (to the anhydrous calcium oxalate) and, at sufficiently high temperatures, to thermal decomposition of the oxalate to other compounds.

### Grubbs test 

Another important objective of this experiment is to become familiar with additional statistical interpretation of data. Building on our repertoire of mean, standard deviation, and RSD, we introduce the Grubbs test for treating outlying data in a set, Students' $$t$$-statistic, and confidence intervals.

Having been already exposed to the concepts of mean, standard deviation, and relative standard deviation, we will now explore other (more sophisticated) forms of statistical analysis. We'll start by discussing potential outlying data points. It happens to almost everyone: you record several data points that are very close to each other, but there is one data point that seems very different. If we could ignore that outlying data point our averages and deviations would look much better. The question is: can we ignore it? No, recorded data is not something that can simply be discarded in order to make our numbers look better. If we know for a fact that we made a procedural error, then that is a different story; legitimately recorded data, however, cannot be discarded without statistical treatment: the Grubbs test.

The Grubbs test compares the most outlying data point in a set with the average and standard deviation of a set of data. As data are recorded, it is expected that the vast majority of points will be closely spread around the mean value. Of course, it is always possible that a far-outlying point is recorded, but that is unlikely when the number of data points is small. The premise behind the Grubbs test is that by looking at the number of standard deviations between the potential outlier data point and the mean value, we can assess the likelihood that a far-outlier has been erroneously recorded with only a few measurements. Comparing the calculated Grubbs statistic to a critical value tells us whether the point is validated and must be retained, or if we must discard the point as being statistically irrelevant.

The test is performed by computing the Grubbs statistic, $$G_{\rm calc}$$, which is defined as:

$$G_{\rm calc} = \frac{\vert x^{\prime}-\bar{x} \vert}{s} \tag{4}$$

where $$s$$ is the standard deviation of the data set, $$x^{\prime}$$ is the most outlying data point, and $$\bar{x}$$ is the mean of the data set.

If the calculated Grubbs statistic, $$G_{\rm calc}$$, is smaller than the critical value of the Grubbs statistic ([see the table linked here](tables#statstGQ)), $$G_{\rm table}$$, then the point must be retained. If, however, $$G_{\rm calc}$$ is greater than $$G_{\rm table}$$, then the point is discarded and the mean and standard deviations are recomputed.

---

*Example -- Grubbs test*

Consider the data set:

$$5.55, \mathbf{5.01},  5.54,  5.49,  5.50,  5.52,  5.48\;\;\;\;\;\;\; (\bar{x} = 5.441, s=0.192)$$

The bold point is the most outlying point and, therefore, the first that is considered for possible elimination.

The Grubb statistic is therefore:

$$G_{\rm calc} = \frac{\vert 5.01-5.44 \vert}{0.19} = 2.25$$

For seven data points, $$G_{\rm table} = 1.938$$.  Since $$G_{\rm calc} > G_{\rm table}$$, therefore the point $$5.01$$ is discarded and the statistics must be recomputed.  Since a point has been discarded, this procedure should be repeated using the next most-outlying point.

---

### Confidence interval (type A) 

For a data set containing a limited number of measurements, it is impossible to find the true mean, $$\mu$$, or the true standard deviation, $$\sigma$$. Instead, we compute the sample mean and sample standard deviation, $$\bar{x}$$ and $$s$$. To unite the two (true mean/deviation and sample mean/deviation) we use the confidence interval, $$\Delta$$. The confidence interval represents the range about the sample mean within which there is a specified probability of finding the true mean. We say that the true mean, $$\mu$$, is most likely to lie within a certain range of the sample mean, $$\bar{x}$$. This range is given as:

$$\mu = \bar{x} \pm \Delta = \bar{x} \pm \frac{ts}{\sqrt{N}} \tag{5}$$

where $$s$$ is the sample standard deviation, $N$ is the number of observations, and $$t$$ is Student's $$t$$ - [you can find a table of critical values for Student's *t* linked here](tables#statstGQ). For historical reasons, which have now become the accepted convention in statistics, we will use the 95% confidence limit (i.e., $$\alpha = 0.05$$) values for $$t$$.

In some larger data sets, the statistics in the table will not be sufficient. In those cases, Excel is capable of computing the t-statistic using the formula: **T.INV.2T(alpha, df)** where `alpha` is 0.05 for the 95% confidence limit and `df` is the number of degrees of freedom ($$N-1$$).

---

*Example -- Confidence interval*

Returning to the data in the previous example: after the point 5.01 was discarded, the new set statistics are:

$$\bar{x} = 5.51_3 \;\;\; s= 0.02_8$$

At the 95% confidence limit, the student's $$t$$ value for 5 degrees of freedom (# of data points - 1) is $$t^{(95\%)}_5= 2.571$$. The 95% confidence interval around the sample data is given as:

$$\begin{split}
\Delta &= \pm \frac{2.571\cdot 0.02_8}{\sqrt{6}} = 0.02_9 \\
& \\
\mu &= 5.51_3 \pm 0.02_9 
\end{split}$$

We would report the confidence interval with the mean as $$5.51_3\pm 0.02_9$$ (presumably with a unit) -- always report confidence intervals in this way.

---

Notice in the example (above): since the confidence interval is non-zero in the second decimal place, this means that the second decimal place is the last figure in which we are confident. As a result, the mean is only reported to two decimal places (this is the *real* significant figure rule). Additionally, the first non-significant figure is reported as a subscript. This is common practice **for statistics values** only (averages, standard deviations, and confidence intervals) -- do not report extra figures for any other values.

Until now we have compared our experimental results to literature, or known, values using the concept of percent relative difference, or simply with a qualitative statement regarding the similarities. Now we can also use the confidence interval to ascertain whether or not an experimentally determined data set is statistically consistent with a known value, $$\mu_0$$, or another experimental value. If the value falls inside our confidence interval then we say that they are statistically consistent at the 95% confidence limit. Alternately, in the language of statistics, we say that $$p < 0.05$$, which means that the likelihood of this being a false positive result is less than 5%.

## Procedure 

You will work individually in this experiment. Each section will be provided with a solution of an unknown concentration of $${\rm Ca^{2+}} \, (aq)$$. Glass-sintered funnels will have been placed in the oven to dry overnight by the stockroom.

Make sure to read the [instructions on the proper use of volumetric pipettes linked here](lab_equipment#glass-transfer-pipettes). It would also be valuable to review the introductory material from Lab #2 on the topics of accuracy, precision, uncertainty, and error.

*Notebook tips: (1) remember to prepare your laboratory notebook before arriving at the lab -- in addition to all of the required sections and information, make sure to leave appropriate boxes/tables for the actual volumes and masses of reagents used; (2) balanced equations for all chemical reactions should appear in a logical place in the notebook; and (3) include all safety and waste concerns in the locations that are appropriate in your procedure.* Make sure to review the guidelines at the beginning of the lab manual for how to appropriately prepare lab research notebooks.

- Wash a 25 mL volumetric pipette and rinse with a small amount of the unknown solution. Using this pipette, transfer 25 mL of the unknown to each of two, clean, 250 mL beakers. Dilute each with about 75 mL of $0.1$ M HCl, and add 10 drops of methyl red indicator.

- Add about 25 mL of ammonium oxalate solution to each beaker while stirring with a glass rod. After removing the rod, rinse it into the reaction beaker with a few mL of deionized water.

- Add about 15 g of solid urea to each sample, cover with a watchglass, and boil gently on a hotplate (in the fumehood) until the indicator turns yellow[^1] (about 30 - 45 mins). *Looking ahead: why does the indicator change color? What is going on here? Questions like those are often found in the Questions for Thought in the post-lab assignment. Consider talking with other students and the teaching assistants while you wait in the lab.*

[^1]: If the indicator is dilute the solution will appear clear. This is not a problem.

- Obtain two (2) glass-sintered funnels from the oven. Mark them each with a pen so that you can (a) identify your own funnels, and (b) distinguish which is which. Record their masses (to 4 decimal places) using the analytical balances. Store them in desiccators until use. *Notebook tip: have a table ready in your notebook before lab begins.*

- When you are ready to use each filter, test them with a small amount of deionized water to make sure that they are not clogged. Filter each solution **separately**, while hot, through a pre-weighed funnel using Buchner flask filtration apparatus. Wash out any remaining precipitate with about 3-4 mL of ice-cold water (cool some deionized water in ice; *do not add ice to the deionized water*) using a rubber policeman to help you transfer the solids. Repeat as required until all the precipitate is transferred over. Wash out the beaker with two 10 mL portions of ice-cold water and pour over the precipitate.

- Dry the precipitate under vacuum for a few (5) minutes. Measure the mass of the precipitate and funnel.

- Next, the precipitate is dried in a gravity drying oven or a microwave oven:

  - Drying by gravity drying oven: dry the precipitate in the oven at $$105^{\circ} {\rm C}$$ for 1 hour. *Looking ahead: why at $$105^{\circ} {\rm C}$$?* Measure the mass of the precipitate and funnel, using heat gloves to get them out of the oven. Always use heat gloves to get glassware out of the oven.

    Place the precipitate and funnel back in the oven for 15 more minutes, then measure the mass again; if consistent with the previous measurement within the precision of the balance, cool in a dessicator for 15 minutes before taking a final measurement. Because calcium oxalate is hygroscopic, the funnel and precipitate must be kept in a desiccator until cooled once they have been removed from the oven.

    If the mass significantly decreased between the two measurements, continue drying in 15 minute increments until the mass is consistent.

  - Drying by microwave oven: cover your funnel with a small piece of paper towel and dry in the microwave for 4 minutes. Use small amount of paper towel to cover while heating -- too little may result in splattering, while too much paper towel could catch on fire in the oven. Your instructor will likely direct students to wait until several (3-4) samples are in the microwave before starting the four-minute drying cycle. Because calcium oxalate is hygroscopic, the funnel and precipitate must be kept in a desiccator until cooled once they have been removed from the microwave. After the 4 minutes in the microwave, transfer your funnel to a desiccator for 15 minutes. Repeat drying in the microwave, this time for two (2) minutes and another 15 minutes in the desiccator. Make sure to weigh your funnel (when cool) between heatings to determine if constant mass has been achieved. Repeat the short (2-minute) drying cycle as necessary to achieve a consistent mass. Always use heat gloves to get glassware out of the microwaves. *Looking ahead: why at $$105^{\circ} {\rm C}$$?*

- Using the mass of the oven-dried funnel and precipitate (the previous step) and the weight of the dry funnel alone, calculate the total mass of precipitate collected. **This is the mass you will use in your data analysis.**

- Report your two (2) masses to your lab instructor. In return, obtain six (6) additional data points from your lab instructor (these will be from three of your peers). Altogether you will now have eight (8) masses with which to perform your statistical analysis. *Do not start your analysis without these data, and only use the data provided by your lab instructor. This is one of the only times in this course when you will be provided with data*.

- Use the remaining lab time to complete the first question of the post-lab assignment and show your instructor your confidence interval.

## Safety and Waste Disposal 

Handle all hot glassware using tongs or heat-proof gloves.

All waste should be disposed of in the general aqueous waste container. Do not pour any chemicals down the sink. Subsequent washes may be poured down sinks.

*Notebook tip: safety and waste instructions must be included inside the procedure at appropriate places.  Similarly, a warning about what to do with the waste after each part is appropriate. It is **inappropriate** to leave the safety and waste instructions for the end of the procedure.*

## Post-Lab Assignment 

Prepare an Excel spreadsheet to help you with your data analysis and speed up calculations. Make sure to follow the guidelines set forth in the section at the beginning of the lab manual for preparing your post-lab assignment. There is no scholarly paper due for this lab.

Remember, you should use Excel as a powerful calculation aide in order to streamline your workflow. That said, your post-lab assignments need to be answered in order with the calculations typeset explicitly along with your explanations -- you need to make sure that you have one full set of calculations for each problem. If there are multiple trials you should show one sample calculation for each, and then report the average and standard deviation (as $$\bar{x}\pm s$$) -- there is no need to report individual trials (or even tabulate the values), unless otherwise noted. You are encouraged to continue to use Excel to help make your calculations faster and organized, but you should not submit your Excel spreadsheets unless directed to do so.

In all questions you should make sure you report your final answers to the correct number of significant figures and show all of your work. Remember: do not round until the end of a problem. Only final answers need to be reported to the correct number of significant figures.

Finally, remember that trying to do your work directly in Excel will likely lead to mistakes and a lot of lost time. It is **always** a good idea to write out the calculation by hand, and then use Excel to do the calculation. For subsequent calculations, you would then only use Excel.

### Data analysis

- For each trial (your two data points and the six points that you received from your instructor), use the mass of the dried calcium oxalate monohydrate precipitate and the volume of calcium solution used to calculate the concentration of calcium ions, $${\rm Ca^{2+}}$$, in g/L for the unknown solution. Note: this is *not* the mass of the precipitate divided by the volume.

  **In your post-lab:** show your work for one trial only.

- Compute the average concentration and 95% confidence interval for the entire data set that you have (all eight points, including those given to you by your instructor).

  **In your post-lab:** show your work for the 95% confidence interval.

- Re-examine the eight data points and determine if any of these points are fit to be discarded statistically. Use this process to compute the *best* average concentration and confidence interval for the data set.

  **In your post-lab:** show your work for determining if any of the data points can be discarded, and then report the *best* average concentration and confidence interval for the data set in the appropriate format.

### Sources of error

- Compute the relative standard deviation for your data set (after eliminating any data points).

  **In your post-lab:** show this calculation.

- The listed tolerance for a 25 mL volumetric pipette is $$\pm 0.12\%$$. Analytical balances have an uncertainty of $$\pm 0.0001 \, {\rm g}$$, which means that a 0.1 g sample has $$\pm 0.1\%$$ relative uncertainty.

  **In your post-lab:** using your relative standard deviation as a measure of the total uncertainty in this experiment, comment on whether or not these two sources of uncertainty (pipetting or balance measurements) are the likely causes of the experimental error you observed.

  Regardless whether these could account for the total observed uncertainty, suggest another reasonable source of error that could account for the relative standard deviation you observed. How could that source of uncertainty be minimized or eliminated in the future?

### Questions for thought

**In your post-lab**, answer the following questions:

- You measured the mass of the precipitate and funnel before oven-drying and after. What is the difference in the masses? Explain the cause of this difference. How would your results have been affected if you had not oven-dried your precipitate? Would this have been random error or bias? Explain. (You may find it useful to review some of the introductory material in the [molecular size determination experiment](molecular_size_monolayer).)

- Several procedural choices were made in order to ensure a successful gravimetric analysis. Explain *briefly* each of the following choices.

  - Explain why urea needed to be added to cause the precipitation of the product. Include the relevant, balanced chemical equation as part of your answer.

  - What is the function of the methyl red indicator in this experiment?

  - Why are precipitates for gravimetric analysis usually formed at high temperatures? Explain.

  - If the precipitate were dried at $$700^{\circ} {\rm C}$$ instead of $$105^{\circ} {\rm C}$$, it would undergo a series of thermal decompositions to a final stable oxide. Give the final form of the decomposition product, and write the balanced equations for the decomposition steps. Hint: you should do research on thermal decomposition of calcium oxalate.

- The unknown solution we used should have contained *only* $${\rm Ca^{2+}} \, (aq)$$ cations and some counter ions. What difficulties might have arisen if the solution were contaminated with other species, such as $${\rm Pb^{2+}} \, (aq)$$? Would this have been random error or bias? Explain.

- "Throwing out" data is tricky. Sometimes it is okay to just ignore a data point recorded, and other times you are required to perform a statistical analysis in order to determine if a point is to be discarded. Provide an example of each of these two scenarios, where data is *properly* discarded in these manners. What is the major difference between these two methods of discarding data? (Hint: consider the reason why the data is being thrown out.)

*Post-lab tip: remember to cite all of the sources that you used in your research for the post-lab assignment.  The [Undergraduate's Guide to Writing in the Sciences](https://www.bu.edu/chemed/files/2021/02/UG-Guide-Writing-Sciences-v0.9.pdf\#page=29) chapters 3 and 4 have details for the correct formatting of sources.*

## Footnotes