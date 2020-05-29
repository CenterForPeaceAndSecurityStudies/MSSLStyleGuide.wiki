MSSL follows Hadley Wickham's guide to data visualization as described at https://r4ds.had.co.nz/data-visualisation.html. It is important that our plots are tidy, accurate, and easy to interpret. This section outlines some general rules for visualizing data, as well as some specific plot types. 

### General Rules
* MSSL strives to ensure data visualization is clear and easy to interpret for all audiences.
* Code used to generate these plots must be reproducible.

#### In ggplot2
* Generally speaking (plot style-dependent, of course), it is good to append these theme() settings to one's ggplot2 object: 
```
... + 
theme_bw() +
theme(panel.grid = element_blank(),
        title = element_text(size = 16),
        axis.title.x = element_text(size = 12),
        axis.title.y = element_text(size = 12),
        axis.text.x = element_text(size = 12, angle = 90),
        axis.text.y = element_text(size = 8),
        strip.text = element_text(size = 12)
```
* This ensures that legend text, axis text, and titles are legible. 

#### Further resources
* The [ggplot2 cookbook](http://www.cookbook-r.com/Graphs/) has some very helpful resources.

### Specific Plot Types 

#### Network Plots

* [Katherine Ognyanova PlotNet 2017](http://kateto.net/wp-content/uploads/2017/06/Polnet%202017%20R%20Network%20Visualization%20Workshop.pdf).

* MSSL used this guide to create network plots of [wikidata](https://centerforpeaceandsecuritystudies.github.io/NamedEntities/07_wikidata_hierarchy.nb.html) for polities and [conflict](https://centerforpeaceandsecuritystudies.github.io/BenchmarkingWar/04_war_wikidata_hierarchy.nb.html).

#### UpSet Plots
* [UpSet guide by Thomas Brailey](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/blob/master/docs/upset_plot_brailey.pdf).
* These plots are useful when visualizing multiple columns of binary data.

#### Ontologies and Dendrograms

* [Basic ontology guide by Thomas Brailey](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/blob/master/docs/ontologies.pdf).
* These plots are useful when dealing with hierarchical datasets.

#### Maps

* R's [sf package](https://r-spatial.github.io/sf/articles/sf1.html) allows us to easily reproduce maps. This gives it an advantage over software like ArcGIS and Q-GIS. sf is also follows a tidy format, making integration with dplyr, tidyr, and ggplot2 very easy.

#### Waffle Plots and Heat Plots

* [Waffle plots and heat plots by Thomas Brailey](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/blob/master/docs/waffle_plots.pdf).