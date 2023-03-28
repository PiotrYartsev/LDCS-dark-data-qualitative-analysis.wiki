After the databases have been created from the data in Rucio and the data generated from running the DDS toolkit, we have to extract information about the files. This was done in a number of steps, but was run from a single code [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/run_add_cleaning_delete_all.py):

# Removing test data [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/delete_test_all.py)
It was discovered that the data belonging to the scope validation or scopes containing the word "test" were not accurate data reflecting the actual simulation process, so it was removed. 

This was done by looking at the scope registered in the database, if any of the files were in one of the problem scopes the whole table got deleted.

# Adjust time [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/adjust_time.py)
The time stated in the filename is in UNIX time, while the Job-Submission_time, which we get from Rucio, is registered in regular time. We convert everything to UNIX time to make future analysis and comparisons easier.

# Check if there are many batches in one [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/fix_many_batches_in_one.py)
Mostly solving a problem I had with the old way of formatting the databases, but is still left to double-check that no superdirectories are left or no other tomfoolery is happening. 

If a table contains more than one batch, the function will create a new table for each batch, move the corresponding data to the new table, and then delete the old table. The function also removes any None values from the list of batches.

# Check if for copies, not duplicates [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/remove_duplicate_non_duplicate.py)
Looks for entries that are complete copies of each other, meaning they share exact data location and name, which is impossible as the system can't have two different files at the same location, so it only keeps one version of each copy. Mostly there to solve an old bug, but still there in case of a future error.  

# Add file number [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/add_file_number.py)
To find duplicates we first find the file number, which is the number between the "name" part of the filename and the timestamp. This is done by extracting this information from the filename, although it is provided by rucio for the files that are registered there. 

# Find duplicates [link](https://github.com/PiotrYartsev/LDCS-dark-data-qualitative-analysis/blob/main/clean/add_duplicate_number.py)
After all the steps of cleaning the database, each table should now only have files belonging to a single database. This means that we can find the duplicates by ordering the files with the same file number by their timestamp. 
