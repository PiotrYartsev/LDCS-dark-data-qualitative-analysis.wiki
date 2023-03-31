[link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/tree/main/plot) The first round of analysis was focused on looking at as many correlations as possible, to find a starting point for further research. 

# Generate timeframe
One question that was interesting to research was when were these duplicate files generated. While this was studied more manually by looking at the plots showing all the duplicate files, a general understanding of when we see the first duplicate file  at a storage location and when it "end" (as the problem could still be ongoing for all that I know it's just the latest recorder duplicate file) 

# Make one large plot of all the files/duplicates
To see the entire picture regarding the duplicate files problem, we replicate the plot from the bachelor project that plots the files with the timestamp on the x-axis and the file number on the y-axis. The files are then colored to show files in Rucio, and then different colors depending on the duplicate number. We also retrieve the computational center that generated these duplicate files (the ones that are registered in rucio) and denote them as such using different marker styles, like crosses, start, etc. We then run this for all the datasets simultaneously.

# Make separate plots
Same as above, but only generates a plot for each dataset separately

# Comparing cleaning methods
As discussed in the report [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/LDCS_dark_data_qualitative_analysis-1.pdf) we tried a few different cleaning modes before we finally settled on removing all the files associated with problem scopes. Before we made this decision, we wanted to compare the results of the different cleaning methods. This was simply done by counting the number of duplicates numbered 1, the total number of duplicates, and getting a percentage of all duplicates that are the first duplicate (so if we have a chain of 2 duplicates, duplicate 1 is 50% of the entire chain. but if the length of chain is 20, the percentage is 5%). 

We also calculate the relative change between the three methods as compared to not removing the problem scope files, to measure how much of the duplicates are caused by these bad test data that are not representative of the real simulations. 

# Find out the general state of the storage 
During the bachelor project, we found that almost up to 23% of storage was used up by dark data files, but in this project, several errors were discovered in the DDS toolkit that could have incorrectly influenced the number. Therefore, we designed some code t generate a report on the current state of the system. This was done by counting the total number of files, the total number of duplicates, number of duplicates if we remove one duplicate from each chain (as one of the theories was/is that one of the files in a chain is a good simulation file while some/all of the others are bad, so this shows the number of bad files in such a case. We also find the length of the longest chain, that is the chain with the most duplicates for a single filename. From these values, we also calculate the percentage of files that are duplicates and the percentage of all files that are duplicates if we ignore one file per chain. 

# Duplicate distribution among the computing elements
We wanted to know if there was any specific computing element that generated all or was overrepresented in the generation of duplicate files. This was done by extracting the number of files that were generated at the computing element in total, then looking at what portion of them were first duplicates, a proportion that was seconded, etc.  If a file did not have a computing element registered in the database, meaning it is also missing from the Rucio catalog, we denote it as "None". An error in the original code showed the percentage of duplicates as part of the non-dubplates (which does not make sense as none of the regular files are duplicates by the definition of regular files) so that was corrected and steps were added to verify that this error could not return. 

# Dupplciate file problem simulations/reconstructions
A theory was that reconstructions have an overwhelming amount of duplicates generated compared to simulations, so this was tested. Simply we counted the number of simulations that had duplicates in them and the number of reconstructions that had duplicates in them, as well as the fraction of all files in those simulations/reconstructions that were duplicated to compare the result. 


