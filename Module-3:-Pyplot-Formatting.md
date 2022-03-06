# Plotting Consecutive Plots
## Learning Objectives
- Why Pyplot formatting?
- Plotting consecutive graphs
- Combining the 2 plots into 1
## Pyplot Formatting

Tired of those plain, boring graphs? Want them to convey more information at once? This is the perfect module for you then!

We’ll be working on the same dataset i.e on the .

## Plotting consecutive plots using Matplotlib

Plotting data on multiple consecutive figures can be done by calling the corresponding graphing functions and displaying each figure consecutively:

![image](https://user-images.githubusercontent.com/65155038/156911055-2e389695-70ca-4a86-967b-67ebca4f9d68.png)

## Combining the 2 plots into 1

What happens if you don't use plt.show() after the first figure? Both variables will be plotted in the same figure:
​
![image](https://user-images.githubusercontent.com/65155038/156911069-a97c49b5-6aa5-43e8-b3b6-595caa0b0e8e.png)

# Making The Plots Descriptive
## Learning Objectives
- Why should we make plots descriptive?
- Adding a Title
- Adding Labels
- Adding a legend
## Why should we make plots descriptive?

The plots that we created in the previous module do the job but do you think any person who looks at those will be able to understand what they represent?

It's a good practice to make all the plots descriptive and easy to understand using Title, Labels and Legends.

## 1. Adding a Title

Your graph isn't complete without a title that summarizes what the graph itself depicts. The title is usually placed in the center, either above or below the graph. The proper form for a graph title is "y-axis variable vs. x-axis variable."

Adding title to a plot is very straightforward. It can be done with the title function as follows:

![image](https://user-images.githubusercontent.com/65155038/156911123-d7bc6ac3-89d0-43b9-b769-e47ac406d55a.png)

## 2. Adding Labels

Axis labels are the variable names or descriptions that represent a particular axis. The axis label usually appears below or to the left of the axis.

- To add a label to the X axis, xlabel function is used.
- Similarly, to add a label to the Y axis, ylabel function is used.

## 3. Adding a legend

Now that you've added what the graph, X and Y axis represent, you're already halfway through the process of making your graphs intuitive.

You plotted the income of both work_force and physicians on the same graph above. How would a layman know which plot represents the work_force and which physicians? That's the problem solved by legend.

A legend is an area describing the elements of the graph. In the matplotlib library, there’s a function called legend which is used to place a legend on the axes, as follows:

![image](https://user-images.githubusercontent.com/65155038/156911158-b8669a70-0701-4f00-bf24-d9dc0369ca63.png)
