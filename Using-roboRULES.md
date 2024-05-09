Two versions of roboRULES are released each year: one for the Senate, and one for the Assembly. Download the relevant version of roboRULES from Github.

Open the program by double clicking on the application icon. It may take some time to open.

![ouputs](https://github.com/slatersharp/roboRULES/assets/12954923/f1d15136-f8bd-4336-8e5e-1d03e71aeb1e)

Select the appropriate committee from the drop-down menu. Upload bills to analyze. There are 3 output options.

The first output generates a csv file. There are 5 columns: "Bill," "Subject," "Title," "Relevance," and "Rank." The first three contain details about the analyzed bills. "Relevance" is a number between 0 and 1 that describes how relevant a bill is to the selected committee compared to all other committees, with 1 being the most relevant. "Rank" conveys the order of relevant committees: 1 means that the selected committee is the most relevant committee, 2 means that the selected committee is the second most relevant committee, and so on. Bills are listed in order of most relevant to least relevant.

![csv](https://github.com/slatersharp/roboRULES/assets/12954923/1174a1c9-f01f-4c22-ba3a-e2a830dd5945)

The second output generates a png file. Each bill is a bar, with bill numbers listed at the bottom of the graph. The height of the bar reflects the "relevance" value listed in the csv output. Above each bar is the bill's "rank" as listed in the csv output.

![png](https://github.com/slatersharp/roboRULES/assets/12954923/12b26ba7-4e68-434b-9ae4-f3a695a4b454)

The third output generates a pdf file. Each page is an individual bill. Within a bill, each bar represents a committee, with committee names listed at the bottom of the graph. The height of each bar reflects the relevance score for each committee. This output takes longer to complete than the other two: for large lists of bills, generating an output can take several minutes.

![pdf](https://github.com/slatersharp/roboRULES/assets/12954923/717be810-084e-417a-b0ed-f0c786fa0d65)
