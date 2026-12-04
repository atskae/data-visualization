# Chapter 1: Graphical Excellence
**Excellence** means to communicate complex ideas with clarity, precision, and efficiency
* Encourage the viewer to analyze the data: compare, zoom in/out
* Compact/summarize big datasets

Graphics *reveal* data
* [Anscombe's Quartet](https://en.wikipedia.org/wiki/Anscombe%27s_quartet) (published 1973): all four datasets below have the same statistical features (x-mean, y-mean, variance, correlation, etc.) but visually look very different when visualized:
    <img src="images/anscombes-quartet.png" width="400px" />

    <img src="https://upload.wikimedia.org/wikipedia/commons/e/ec/Anscombe%27s_quartet_3.svg?utm_source=en.wikipedia.org&utm_campaign=imageinfo&utm_content=original" width="1000px" />

**Bivariate scatterplot**: displays the relationship between two quantities (plotted on the x-axis and y-axis)
* We can immediately see outliers A and B when plotted:
    <img src="https://blogs.sas.com/content/iml/files/2019/03/MVOutliers2-1.png" width="400px" />
* **Marginal distribution** - the probability distribution of a variable (x or y), independent of the other variable
    * The marginal distribution of the outliers A and B might not reveal the outlier

The data graphic can only be as good as its dataset
* A visual cannot rescue a small dataset or a bad data model
* Example of a **spurious correlation** - when a dataset only *appears* to be correlated, but only due to coicidence, with no proof of an actual cause-effect
    * Ex) New York stock prices and solar radiation
    <img src="https://figures.semanticscholar.org/53b3b3b2b135b01d9372b3194d3d243575684617/56-Figure22-1.png" width="500px" />
* Website of [spurious correlations](https://www.tylervigen.com/spurious-correlations) 笑

## Data Maps
* [National Cancer Institute (NCI) Cancer Atlas](https://gis.cancer.gov/canceratlas/) - shows the map of cancer rates by state, cancer type, and demographics
    <img src="images/nci-cancer-atlas.png" width="600px" />
* The book originally points to the maps in [Cancer rates by US county (1973)](https://www.science.org/doi/10.1126/science.1220005) (but blocked by a paywall 😢)
    * Can analyze regional hotspots for different types of cancer
    * Cancer and common occupations (ex. highest rate of bladder cancer at the time of publishcation was in Salem County, NJ - there were many workers in the chemical industry)
* Need to be careful with data maps:
    * The viewer assumes geographic size is related to population/importance
    * Our attention goes straight to exploring the data on the map, and not *how* the data was collected
        * Ex) How was the cause of death determined? Differences in how cancers are diagnosed in different geographic area or doctor

Data maps, the combination of statistics and cartography, first appeared in the 17th century, 5,000 years after the first maps were drawn on clay tablets
* Yü Chi Thu map, 11th century AD in China
    <img src="https://upload.wikimedia.org/wikipedia/commons/b/ba/Yu_Chi_Thu.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" width="500px" />
    * Precision of river networks and coast was very advanced for its time
    * Nothing like this existed in Europe until the 1500s

* 1546 edition of *Cosmographia* by Petrus Apianus showed various European cities relative to each other in distance
    * (not the map but the artwork is really pretty)
    <img src="https://upload.wikimedia.org/wikipedia/commons/c/c8/Petrus_Apianus%2C_Cosmographia%2C_1545.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" width="350px">

* 1786 - first economic time series plotted
* 1686 - Edmond Halley's map on trade winds and monsoons on a world map:
    <img src="https://upload.wikimedia.org/wikipedia/commons/a/a4/Edmond_Halley%27s_map_of_the_trade_winds%2C_1686.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" width="800px">
    * One of the earliest data maps
    * 💡 Quantum circuits + wind maps?
* 1854 - Dr. John's Snow's dot map of cholera deaths in Central London
    <img src="https://www.york.ac.uk/depts/maths/histstat/images/snow_map.gif" width="500px" style="background-color: white;">
    * Water pumps are marked as an `x`, and observed that most deaths occurred near the Broad Street water pump
        * This waterpump was removed, ending the epidemic that killed 500+ people
* 1864 - Charles Joseph Minard applied quantity and direction in this wine export map:
    <img src="https://upload.wikimedia.org/wikipedia/commons/6/62/Minard%E2%80%99s_map_of_French_wine_exports_for_1864.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" width="700px">
    * ❓ Does thickness correlated with how much wine was exported to that destination?

Computers allow an enormous density of information compared to Halley's wind map from 1686
* [Mapping the galaxies of the universe](https://ui.adsabs.harvard.edu/abs/1977AJ.....82..249S/abstract)
* 1.3 million galaxies
* Darker the tone, the greater number of galaxies

## Time Series

The earliest known time series from the 10th or 11th century plots the planetary orbits created by an anonymous astronomer:

![Planetary orbits time series](https://www.researchgate.net/profile/Grace-Rumantir/publication/2797556/figure/fig1/AS:279556704489474@1443662920253/Graph-of-an-early-time-series-dates-from-the-tenth-or-eleventh-century.png)

* First known attempt to show changing values over time

The next known time series was plottted 800 years later in the late 1700s by Johann Heinrich Lambert plotting soil temperature vs. depth:

![Soil temperature vs. depth](images/Lamberts-chart-of-soil-temperatures-1779.png)

(p.29) A time series from July 1979 plots radio wave emissions from Jupiter, data collected by the Voyager 2
* Was able to find the northern and southern radio source on Jupiter based on the maximum intensity of the radio waves (peak) that were visualized
* 453,600 instrument samples of 8-bits each (~3.6 billion bits), were reduced/averaged to 18,900 points that were plotted

Best to use time-series plots for big data sets with large variability
* No point in plotting a graph that can be best summarized with 1-2 numbers
* Data graphics in general should be used for complex, rich, statistically-difficult(?) datasets

New York City weather chart in 2003:

![NYC weather 2003](https://www.edwardtufte.com/wp-content/uploads/bboard/images/00014g-836.jpg)

* Can easily see what weather to expect in the next year
* Successfully organizes a large collection of numbers that can easily be compared

French scientist E.J. Marey's graphical train schedule of Paris to Lyon created in the 1880s:

![Marey's train schedule](https://badriadhikari.github.io/data-viz-workshop-2021/minards/marey-train-schedule.png)

* Time of day on the horizontal axis, distance on the vertical axis
* Steeper slope = faster the train
* The stations on the vertical axies are proportionally placed based on their actual distnace apart
* Intersections of lines indicates two trains passing each other, going in opposite directions

(found this [data-vis workshop from 2021](https://badriadhikari.github.io/data-viz-workshop-2021/minards/) which seems to go through Tufte material, such as this train map)

* 🗣️ Discussion: why do you think this type of train map did not catch on in future transit information?
    * 💡 Use this train time table design to plot existing train times (MetroNorth, NYC subway, LIRR)
    * 💡 What if we represented qubit connectivity this way? (ex. what is the fastest path from qubit X to qubit y)

The two major inventors of modern data graphics:
* J.H. Lambert (1728-1777): Swiss-German scientist and mathematician
* William Playfair (1759-1823): Scottish political economist
    * Published the earliest known time series of economic data in his book [*The Commerical and Political Atlas* (1786)](https://archive.org/details/bim_eighteenth-century_the-commercial-and-polit_playfair-william_1787/mode/2up)

    ![Imports and Exports, England](https://upload.wikimedia.org/wikipedia/commons/4/4f/1786_Playfair_-_1_Chart_of_all_the_import_and_exports_to_and_from_England_from_the_year_1700_to_1782.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)
    * He stated that graphics allowed the viewer to easily compare values and *retain* the meaning of the data, as opposed to a table of numbers

Playfair invented the bar chart, the first published in his book on imports/exports of Scotland:

![Import and exports, Scotland](https://flourish.studio/images/blog/playfair-bar.jpg)
* The only plot in his book that wasn't a time series
* Imports were represented as cross-hatched bars, exports as solid bars
* 17 countries, sorted by volume of trade
* Interestingly the horizontal axis is at the top, which might be related to being easier to draw the rest of the plot by hand
* Zero is represented by an absense of a bar and a "0"
* The x-axis was always placed on the right-side (which might be related to Playfair's left-handedness)
* 🗣️ Interesting to think about the contraints of a plot from having to create it by hand

Playfair's last book plotted price of wheat vs. wages of workers, across which British king/queen ruled at the time:

![Wheat prices vs. wages](https://www.researchgate.net/profile/Yvonne-Jansen/publication/281533761/figure/fig1/AS:614343674703882@1523482354641/Chart-by-William-Playfair-1821-showing-the-price-of-wheat-and-weekly-wages.png)

* Price of wheat as bar chart, and wage as line graph
    * 🗣️ Interesting to mix bar and line in one plot, maybe to visually contrast prices vs. wages more (as opposed to using two line graphs)
* Showed that wheat was never cheap, even if wages increased over time

E.J. Marey (1830-1904) also pioneered different types of visual time series
* History/geneology of English royalty
* Stop motions of animals and humans
    ![Animals in motion](https://www.researchgate.net/profile/Kurt-Schwenk/publication/44614836/figure/fig1/AS:277517580685329@1443176755291/Examples-of-Etienne-Jules-Mareys-application-of-his-own-motion-picture-technology.png)

Time-series plots can be potentially misleading, as the passage of time is not always the real cause of change
* Notable exceptions: outgoing mail vs. election timing (p37)
* Additional variables can be added to add causal explanation to a graphic
    * (p38) -> Breaks down the Total Retail Sales by seasonal changes, holiday variation, irregularies(?)

Before and after time-series to illustrate some breaking point (p39)

## Narrative Graphics of Space and Time
* Can add a spatial dimension to a time-series to enhance the explanatory power of the data graphic

Charles Joseph Minard (1781-1870), French civil engineer, illustrates this time-series in 1869 of the losses of Napoleon Army in Russia in 1812.

![Minard - Napoloeon Russia Campaign](https://upload.wikimedia.org/wikipedia/commons/2/29/Minard.png?utm_source=en.wikipedia.org&utm_campaign=imageinfo&utm_content=original)

* The thickness of the tan line indicates the size of Napoleon's army. Starting on the left side of the map near the Polish-Russian border, the Grand Army consisted of 422,000 soliders when Napoleon invaded Russia in June 1812
* On the right-most side of the map, the army reaches Moscow, with only 100,000 troops left
* The black line represents Napoloeon's retreat, with various markers linked to the bottom of what the temperature was at that time
    * Can see that many troops died of the severe cold on the retreat
    * Can see that crossing the Berezina River at the temperature resulted in a severe loss
* Napoleon returned to Poland with an army of 10,000

* Good graphics can show multivariate data without overwhelming the viewer and obscuring the message
    * Minard's Napoleon Russia Campaign chart shows 6 variables: army size, location (2D), army's direction of movement, and temperatures across dates

### Air pollutants
Another space-time graphic by Gregory J. McRae at CalTech in 1979
* (p42) 3D representation of 6 counties in California, measuring the volume of three air pollutants throghout the day
* Example of using a **small multiple**: re-using the same base template to represent different air pollulants
    * Viewers can easily understand other air pollutant data having already seen the first air pollutant plot
    * Constant template make is easier to compare values across pollutants

### Lifecycle of a Beetle
![Lifecycle of a beetle](https://www.researchgate.net/profile/Molly-Brown-11/publication/234609031/figure/fig2/AS:487757056352258@1493301752937/The-life-cycle-of-the-Japanese-Beetle-By-L-Hugh-Newman-in-Man-and-Insects-London.png)

* Time-dimension across the y-axis, and physical height of the ground on the x-axis


## More Abstract Designs: Relational Graphics
* It was not obvious to take maps, represented by latitude and longitude, and use other abstract measurement that was not related to geography
    * Example: Playfair discussed representing the money spent by the Navy by literaly laying down rows of guineas (British currency coins from 1663-1814) for each year

Playfair published [*The Statistical Breviary*](https://archive.org/details/statisticalbrev00playgoog/page/n20/mode/2up) which tries to step away from any physical analog in his plots, and rather use the data graphic as a design itself
* First application of the pie chart:
    ![Population vs tax revenue](https://upload.wikimedia.org/wikipedia/commons/a/a1/Playfair_piecharts.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)
    * Circle area = size of the country/empire
    * Left vertical line = population
    * Right vertical line = tax revenue
    * Dotted line connecting the left and right vertical lines to connect the lines of the same country/empire
        * The ascent or descent of this line represent the tax burden experienced by the population
        * Example: can see the excessive tax burden in the British Empire (6th circle from the right)

J.H Lambert thought about abtract ideas in statistical graphics in 1765, 35 years before Playfair's *The Statistical Breviary*, and had a more mathematical perspective than Playfair
* Correlations between two variables, x and y
* A straight or curved line may not connect all points, so we connect the points on the plot as is
* Ex. evaporation rate of water vs. temperature

* By 1800s, any variable that can be quatified can be plotted - it did not alwawys have to have a physical analogy (ex. geography or time) to the real world (ex. lung cancer vs. smoking)
* Can view correlations between any two variables X, Y, or multivariate data
* **Phillips Curve**: inflation vs. unemployment
    * Unemployment rate vs. Consumer Price Index (CPI) p.48

Can also measure experimental observations and compare to theoretical outcomes
* Experimental results of copper connductivity across different labs/publications vs. theoretical (p49)

Catastophy Theory, Zeeman 1952, plots faces on a 2D plot (plot on the right):

![Fight or flight](images/catastrophy-theory-modeling-dog-fight-flight.png)

Another example: White pine seedling growth vs. amount of calcium (p50)


## Principles of Graphical Excellence
* Presentation of *interesting* data
* Complex ideas are communicated clearly, quickly, and precisely
* Instill the viewer with many ideas with the least amount of time, space, and ink
* Multivariate data
* The graphic must tell the truth about the data


## Thoughts and Discussion
Thoughts on Tufte chapter 1

* Never thought about the history of data visualization
    * Example “the first use case of a bar graph, a pie chart”
    * Interesting to see which visualization are still used today and which ones are never seen again
        * Data maps are common
        * The France train line table I’ve never seen
        * 🗣️ Why do you think some graphics survived and some did not?
            * Maybe related to smartphone sizes?
            * Related to automation/computers?
    * A lot can be communicated *without* interactivity
* Limitations of hand-drawn
* I never see Minard-style maps these days
* My idea of what a data vis was expanded
    * Ex. The dog faces, size of plants vs. calcium
* Playfair had a more artistic/graphic design taste, than Lambert (who is a mathematician)
* It was not obvious to plot things that were abstract ideas (ex. Tax revenue vs. population), as opposed to geography and physical things
    * We take it for granted
* 🗣️ I wonder why he didn’t talk about where the general audience typically encountered graphics (ex. Were newspapers the main source? Or only research papers)
    * Or was it intuitive when they first came out to the average person (as opposed to a scientist/economist like Lambert/Playfair)
    * How long did it take for data vis to be a common encounter of everyday life?
* 🗣️ What was your favorite data vis in this chapter?
    * Train time by Marey - it was very unusual/new and it took a second to understand but it made senes
        * It would be a fun puzzle to figure out how to read this with no explanation
        * I like that he also added an example of what it would look like if a the Express Train was added to this time table
        * What would the MTA train/subway maps look like in this format?
* 🗣️ What was the most confusing data vis?
    * The inflation vs unemployment graph
    * You rarely see line graphs that go “backwards” (it’s aways unidirectional, left to right)
    * The train time was slightly confusing but eventually it made sense
* 🗣️ Why don’t people measure the time it takes for the average person to understand a data vis?
    * Would be an interesting measure.
    * Like expose the data vis for the first time, then measure how long it takes to answer certain questions about the data vis
    * Since Tufte highlighted the time it takes to understand and extract info from a data vis is important
* 💡 I think quantum should do soothing like the copper conductivity map, except run the same experiment across different qubit devices
    * And link each research paper to the plot
