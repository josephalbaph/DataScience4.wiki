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

# Formatting The Plots
## Learning Objectives
- Changing Colors
- Changing line-styles
- Adding Markers
- Combining the 3 formatting option
## Formatting Plots
- The first adjustment you might wish to make to a plot is to control the line colors and styles.

- Look at all the above graphs you’ve created till now. What is the color and style of the plots where it is not explicitly specified? 

- __All blue solid lines. Blue solid line is thus the default formatting style.__

- The plt.plot() function takes additional arguments that can be used to specify the formatting.

- You've already specified the colour of a few plots before using the 'color' argument. Colours can be provided in a number of ways apart from that.
## 1. Changing Colours

To adjust the color, you can use the color keyword, which accepts a string argument representing virtually any imaginable color. The color can be specified in a variety of ways:

![image](https://user-images.githubusercontent.com/65155038/156911240-590d5565-aa91-45c6-b7e0-75bfbad21b7e.png)

If no color is specified, Matplotlib will automatically cycle through a set of default colors for multiple lines.

## 2. Changing Line Styles

Similarly, the line style can be adjusted using the linestyle keyword. You can make the lines dashed, dotted or a combination of both.

![image](https://user-images.githubusercontent.com/65155038/156911252-23c8f071-29eb-40a0-84f9-c3f5e552f86b.png)

## 3. Adding Markers

So you've plotted lines that pass through the points in the dataset. But we can't really see those points in the lines above, can we?

Adding markers to a line plot can be a useful way to distinguish multiple lines or to highlight particular data points. 

![image](https://user-images.githubusercontent.com/65155038/156911269-96bdef7f-945e-4449-907d-46721521f934.png)
​
## Combining the 3 formatting options

Let's plot a red dashed line with triangular markers!

![image](https://user-images.githubusercontent.com/65155038/156911275-c9f1729d-8ec5-43d2-a456-7cc9c68a6065.png)

## Shortcut for above

For every x, y pair of arguments, there is an optional third argument which is the format string that indicates the color and line type of the plot. The letters and symbols of the format string are from MATLAB, and you concatenate a color string with a line style string. The default format string is 'b-', which is a solid blue line.

These linestyle and color codes can be combined into a single non-keyword argument to the plt.plot() function:

![image](https://user-images.githubusercontent.com/65155038/156911287-53837ec6-ccd9-4595-b606-a94e18bbf955.png)

## Scatter Plot with plot function

It turns out that the plot function can produce scatter plots as well. Just don't mention any linestyle.

![image](https://user-images.githubusercontent.com/65155038/156911304-b9b7460b-a0c8-4b27-8a42-2c42086e5980.png)

## More examples

![image](https://user-images.githubusercontent.com/65155038/156911312-b573927d-9ecf-4853-a83d-7d24ad796413.png)

There are plenty of other options. You can try the following:

![image](https://user-images.githubusercontent.com/65155038/156911321-cabe133b-1dfd-4de1-896a-76cd49ed8e76.png)

These single-character color codes reflect the standard abbreviations in the RGB (Red/Green/Blue) and CMYK (Cyan/Magenta/Yellow/blacK) color systems, commonly used for digital color graphics.

# Changing Plot Size
- You may feel that the output images are not of appropriate size and might prefer to enlarge or sometimes downsize them. 

- In such a case, the size of the figure that contains the graph can be changed with the figsize argument as follows:

```
plt.figure(figsize=(new_width_pixels, new_height_pixels))
```

Let's look at this example:

![image](https://user-images.githubusercontent.com/65155038/156911412-f97fdaaa-e96c-4b34-b55f-d0559b04cd48.png)

# Multiple Plots
## Multiple Plots in 1 Figure
- We can make multiple graphics in one figure. This goes very well for comparing charts or for sharing data from several types of charts easily with a single image.

- The .subplot() method is used to add multiple plots in one figure. It takes three arguments:
   - nrows: number of rows in the figure
   - ncols: number of columns in the figure
   - index: index of the plot

- Let's see how variables are plotted with different row and column configurations in the figures.

- The function subplot creates a figure and a set of subplots. It is a wrapper function to make it convenient to create common layouts of subplots, including the enclosing figure object, in a single call.

- You can even give a Title to your subplots using the suptitle method! No, the 'p' is not a typing mistake.

- The subplot function returns a figure and an Axes object or an array of Axes objects.

## Changing Plot Size

If we call the subplot function without any parameters - like we do in the following example - a Figure object and one Axes object will be returned:

![image](https://user-images.githubusercontent.com/65155038/156911463-5f7641da-2f98-4e18-a49b-65e4692acff4.png)

## 1 row and 2 columns - Method 1##

![image](https://user-images.githubusercontent.com/65155038/156911477-2495e315-c78d-4a92-8d9d-349ca8ca4a7c.png)

## 1 row and 2 columns - Method 2##

![image](https://user-images.githubusercontent.com/65155038/156911485-5455f82c-50a7-419c-870d-d999ddc283f4.png)

## Overlapping Values
- PS. Aren't those overlapping axis values annoying? Matplotlib has a solution for that too. 

- Simply put sharey=True inside the subplot function. The two subplots will share the y axis values then. 

- Try it out!
## 2 rows and 1 column
​
![image](https://user-images.githubusercontent.com/65155038/156911526-272906a8-9945-4c1e-90b6-5a3e1d9587d5.png)

## 2 rows and 2 columns

Think of this as a 2X2 grid. You can access the different positions of the axis and plot your graphs there as follows:

![image](https://user-images.githubusercontent.com/65155038/156911536-95eaa73f-b805-44ad-992e-a49f55c03551.png)
