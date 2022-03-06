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

