## Welcome to the covid_state wiki!

This repository contains a Jupyter Notebook (covid_state.ipynb) and a python file (covid_state.py) which use the covid-19 data from the New York Times repository (https://github.com/nytimes/covid-19-data) to plot case and death data as a function of time for each of the 50 states. This will focus on the usage of covid_state.py which is run from the command line. 

### Installation
1) In some convenient places on your computer, create a folder called **Repos**. This folder will contain both this repo (**covid_state**) and the repo **NYT-covid-19-data**.
2) Change directory to the folder which you just created and clone the **covid_state** and **NYT-covid-19-data** repos by executing the following at the command line:

    a) git clone https://github.com/dpcook1130/covid_state.git

    b) git clone https://github.com/dpcook1130/NYT-covid-19-data.git

3) Change directory to **covid_state** and run the python script **covid_state.py**

### Output
For each state, three plots are made:
1) Cumulative cases and deaths starting on 1-21-2020,
2) Daily and 7-day rolling average of new cases. 
3) Daily and 7-day rolling average of new deaths. 

The three plots (each on its own axes) are combined into a single figure and then saved as a .png file. Shown below is the file for the state of Washington up to 6-3-2020 with the filename "Washington_cases_and_deaths_2020-06-03.png".

<p align="center">
<img src="https://github.com/dpcook1130/covid_state/blob/master/0Plots_2020-06-03/Washington_cases_and_deaths_2020-06-03.png" alt="drawing" width="700" align="center"/>
</p>

### List of functions
The following functions are defined in covid_state.py.
1)  **seven_day(d_list)**: given a list of all case or death data, returns the seven day average for any data starting at 1-28-2020.
2)  **LinePlot(ax, data1, data2, xticks, param_dict, font_size=14)**: creates a line plot of data2 vs. data1 on a given axes with given xticks and the normal plotting parameters (color, marker, etc).
3) **BarPlot(ax, data1, data2, xticks, param_dict, font_size=14)**: creates a bar plot of data2 vs. data1 on a given axes with given xticks and the normal plotting parameters (color, marker, etc).
4)  **read_data(fname, state)**: reads the case and death data for a given state that is contained in fname.csv.
5) **plot_data(data_dict, state, output_dir, xticks)**: creates the three plots (axes) by calling **LinePlot** and **BarPlot**, combines the axes into one figure, and outputs the plot as a .png file.
6) **get_states_date_directory_xticks(fp, repo_dir)**: given the file path of the data file and the location of the repo directory 

   a) updates the local data repo from the remote New York Times repo,

   b) builds a list of all the states with data in the 'us-states.csv' file,

   c) creates a list of all the dates for which there is data,

   d) creates the xticks list which is used to annotate the plots,

   e) creates the output folder to contain the plots for the current data.