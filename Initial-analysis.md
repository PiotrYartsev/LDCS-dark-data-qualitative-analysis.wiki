The first round of analysis was focused on looking at as many correlations as possible, to find a starting point for further research. 

# Generate timeframe
One question that was interesting to research was when were these duplicate files generated. While this was studied more manually by looking at the plots showing all the duplicate files, a general understanding of when we see the first duplicate file  at a storage location and when it "end" (as the problem could still be ongoing for all that I know it's just the latest recorder duplicate file) 

# Make one large plot of all the files/duplicates
To see the entire picture regarding the duplicate files problem, we replicate the plot from the bachelor project that plots the files with the timestamp on the x-axis and the filenumber on the y-axis. The files are then ccolored to show files in Rucio, and then different colors depending on the duplicate number. We also retrieve the computational center that generated these duplicate files (the once that are registered in rucio) and denotes them as such using different markerf styles, like crosses, start etc. We then run this for all the datasets simultaneously.

# Make separate plots
Same as above, but only generates a plot for each dataset separately

# Comparing cleaning methods
As discussed in the report [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/LDCS_dark_data_qualitative_analysis-1.pdf) we tried a few different cleaning modes before we finally settled on removing all the files associated with problem scopes. Before we made this decision, we wanted to compare the results for the different cleaning methods. THis was simply done by counting the number of duplicate numbered 1, total number of duplciates and getting an percentage of all duplciates that are the first duplicate (so if we have a chain of 2 duplciates, duplicate 1 is 50% of the entire chain. but if the length of chain is 20, the percentage is 5%). 

We also calculate the relative change between the three methods as compared to not removing the problem scope files, to measure how much of the duplicates are caused by these bad test data that is not representative of the real simulations. 