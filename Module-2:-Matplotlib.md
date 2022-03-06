# Introduction
## Learning Objectives
- Introduction to Matplotlib
- Advantages
- Installation
- Importing Matplotlib
- Matplotlib Chart
## Introduction 
- Matplotlib is the most popular Python plotting library. 
- It is a comprehensive library for creating static, animated, and interactive visualizations in Python.
- It is useful for those working with Python and NumPy.
- It is a low-level library with a Matlab like interface which offers lots of freedom at the cost of having to write more code.
## Advantages
- extremely powerful
- fast and efficient
- open source tool
- works well with many operating systems and graphic backends
- high-quality graphics and plots 
- ability to print and view a range of graphs 
- large community support and cross-platform support 
- full control over graph or plot styles
## Installation
- Before Matplotlib's plotting functions can be used, Matplotlib needs to be installed. 
- The Anaconda distribution of Python as well as Google Colab come with Matplotlib pre-installed and no further installation steps are necessary.
- However, if you're not using any of those, you can install it by running a simple pip command in your terminal: pip install matplotlib
## Pyplot

The most used module of Matplotib is Pyplot which is matplotlib's plotting framework. 

Each pyplot function makes some change to a figure: e.g., creates a figure, creates a plotting area in a figure, plots some lines in a plotting area, decorates the plot with labels, etc.

## Importing matplotlib 

There are a lot of modules in Matplotlib but for plotting purposes, we only import pyplot.

Just as we use the np shorthand for NumPy and the pd shorthand for Pandas, we will use the standard shorthand plt for the Matplotlib import:
```
import matplotlib.pyplot as plt
```
## Matplotlib Chart

Matplotlib’s charts are made up of two main components:
- __The axes__: the lines that delimit the area of the chart
- __The figure__: where we draw the axes, titles and elements that come out of the area of the axes.

PS. Unlike the plural of axis, axes in Matplotlib is actually the whole rectangular box containing the axis lines, ticks and labels. 

![image](https://user-images.githubusercontent.com/65155038/156908834-61f3007d-29a0-46e8-bd47-48aa8fbfff4d.png)

# Setting Things Up
## Learning Objectives
- Importing Libraries
- About the Dataset 
- Loading the dataset
## Importing libraries

All Python capabilities are not loaded to our working environment by default (even they are already installed in your system). So, we import each and every library that we want to use.

We’ll import numpy, pandas and matplotlib with their respective aliases: np, pd and plt.

![image](https://user-images.githubusercontent.com/65155038/156909889-0dab213a-ac0d-4655-aaee-056406fb8061.png)

## About the Dataset 

__Dataset Name__: Standard Metropolitan Dataset

__Dataset Description:__
- It contains data of 99 standard metropolitan areas in the US i.e 99 row entries.
- The dataset provides information on 11 variables for each area for the period 1976-1977.
- The areas have been divided into 4 geographic regions: 1=North-East, 2=North-Central, 3=South, 4=West. 
- The variables provided are listed in the table below:

![image](https://user-images.githubusercontent.com/65155038/156909913-8b6ef541-e5cd-4b22-8815-3e4c7503edaa.png)

## Objective

The problem objective is to find the crime rate of each area.

## Loading the dataset

For loading the dataset, we’ll use the Pandas __read_csv__ method.

![image](https://user-images.githubusercontent.com/65155038/156909935-7e75384e-a828-4e43-9366-ae8985ea432e.png)

# Basic Plots
- The terms Plot, Chart and Graph partly overlap, they are used somewhat loosely, and in that overlap there isn't really any significant difference that you need to know right now.
 
- Therefore, there’s no need to be confused if you find Bar Plot, Bar Graph and Bar Chart being used interchangeably at places.

- Let’s have a look at the commonly used plots in Matplotlib now.

## Scatter Plot
### What is Scatter Plot?
- A scatter plot (aka scatter chart, scatter graph) uses dots to represent values for different numeric variables.
- The position of each dot on the horizontal and vertical axis indicates values for an individual data point.
- Scatter plots are used to observe relationships between variables.

![image](https://user-images.githubusercontent.com/65155038/156910014-d4c73043-8a78-432f-827f-55516d7f8231.png)

### Creating a Scatter Plot

To create a scatter plot in Matplotlib we can use the .scatter() method:

![image](https://user-images.githubusercontent.com/65155038/156910034-5bc367eb-4167-45f0-ad65-3f65fc5d876b.png)

### Is plt.show( ) always required?

You might’ve observed the line plt.show( ) after the plt.scatter( ). Is it necessary to use?
- If Matplotlib is used in a terminal, scripts or specialized IDEs such as Spyder, Pycharm or VS Code, plt.show() is a must.
- If Matplotlib is used in a IPython shell or a notebook as Jupyter Notebook or Colab Notebook, plt.show() is usually unnecessary.

The plt.show() command does a lot under the hood, as it must interact with your system's interactive graphical backend. The details of this operation can vary greatly from system to system and even installation to installation, but matplotlib does its best to hide all these details from you.

In the following cell we are executing the same script as above, removing the plt.show() instruction:

![image](https://user-images.githubusercontent.com/65155038/156910066-309dc407-9726-40a5-b731-82b9510113a4.png)

If you want to prevent this from being included as a cell output, use plt.show() at the end of each plotting instruction.

### Applications of Scatter Plot
- A scatter plot can be useful for identifying other patterns in data.
- We can divide data points into groups based on how closely sets of points cluster together.
- Scatter plots can also show if there are any unexpected gaps in the data and if there are any outlier points. (Look at the 2 points away from rest of the data in the scatter plot. Those are outliers.)
- This can be useful if we want to segment the data into different parts, like categorising users into different groups.

## Line Plot
### What is Line Plot?

A line chart is used to represent data over a continuous time span. It is generally used to show trend of a variable over time. Data values are plotted as points that are connected using line segments.

### Creating a Line Plot (with 2 arguments)
- In Matplotlib we can create a line chart by calling the plot method.
- plot() is a versatile command, and can take an arbitrary number of arguments.

![image](https://user-images.githubusercontent.com/65155038/156910554-67cd8a5f-9546-4e1f-9ebd-258e7acef74d.png)

Because it is a line chart, matplotlib automatically draws a line to connect each pair of consecutive points that represent coordinates on the graph.

### Creating a Line Plot (with a single argument)
- We can make a graph with a simple line of code as mentioned in the image:
​
![image](https://user-images.githubusercontent.com/65155038/156910570-5566b36e-981a-443d-a4c5-6b46bdd9af5c.png)

- You may be wondering why the x-axis ranges from 0-3 and the y-axis from 1-4.
- If you provide a list of n elements to the .plot() function, matplotlib will assume it is a sequence of  y  values, and automatically generates the  x  values for you as a range of n elements starting from 0. 
- Since python ranges start with 0, the default list x  has the same length as  y . Hence the  x  data will be [0,1,2,3]. (Length same as y( 4) but starts from 0 instead)
### Applications of Line Plot

Using a line chart one can see the pattern of any dependent variable over time like share price, weather recordings (like temperature, precipitation or humidity), etc. 

Let's look at an example of the graphical representation of Netflix Paid Subscriber Count growth from 2012 to 2018:

![image](https://user-images.githubusercontent.com/65155038/156910599-5deb076e-9d4f-4f3c-88e4-0eeaee36de67.png)

## Histogram
### What is Histogram? 

A histogram is a graphical display of data using bars(rectangles) of different heights.

#### Parts of a Histogram:
- __The title__: The title describes the information included in the histogram.
- __X-axis__: The X-axis are intervals that show the scale of values which the measurements fall under. These intervals are also called bins.
- __Y-axis__: The Y-axis shows the number of times that the values occurred(frequency) for each interval on the X-axis.
- __The bars__: The height of the bar shows the number of times that the values occurred within the interval, while the width of the bar shows the interval that is covered.
### Example: Height of Orange Trees
- You measure the height of every tree in the orchard in centimeters (cm)
- The heights vary from 100 cm to 340 cm
- You decide to put the results into groups of 50 cm:
   - The 100 to just below 150 cm range,
   - The 150 to just below 200 cm range, Etc…
- So a tree that is 260 cm tall is added to the "250-300" range.

![image](https://user-images.githubusercontent.com/65155038/156910688-6c74816b-bda0-4539-8827-3a651fad75b0.png)

- And here is the result: 

![image](https://user-images.githubusercontent.com/65155038/156910712-83261ad2-6187-4a41-804d-bbe855c4731c.png)

- You can see (for example) that there are 30 trees from 150 cm to just below 200 cm tall. You just created a histogram!
- Source: https://www.mathsisfun.com/data/histograms.html
### Creating a Histogram 

Matplotlib can be used to create histograms using the hist() method. 

Parameters:
- x(n,) : this takes either a single array or a sequence of arrays which are not required to be of the same length.
- bins : intervals of any quantity

If the bins are: 

[1, 2, 3, 4]

then the first bin is [1, 2) (including 1, but excluding 2) and the second [2, 3). The last bin, however, is [3, 4], which includes 4.

![image](https://user-images.githubusercontent.com/65155038/156910740-8bfd036b-e790-4893-94d3-3e64459280a2.png)

## Applications of Histogram 
- Histograms are a very common type of plots when we are looking at data like height and weight, stock prices, waiting time for a customer, etc -which are continuous in nature.
- Histograms are good for showing general distributional features of dataset variables. You can see roughly where the peaks of the distribution are, whether the distribution is skewed or symmetric, and if there are any outliers.
