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

