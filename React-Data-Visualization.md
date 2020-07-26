# 📊 Discussion & Comparison of graphing libraries 📚 

The entry is heavily based on a [blog post](https://blog.theodo.com/2019/08/how-i-chose-the-number-one-react-graphing-library/) thoroughly discussing important factors to consider when choosing a graphing library in general and comparisons among the top recommended React graphing libraries.

In summary the author discussed:
* Popularity- lots of community support (stackoverflow, github issues) h/e can have a snowball effect) 
* Reviews - same as any other product, a good review indicates good coverage of fuse cases
* Functionality- types of graphs and features offered 
* Maintenance - bugs fixed, new features added, updated code base as code standards change
* size - stronger performance on mobile
* ease of development/prototyping - well-documented, save time in ready-to-ship products, h/e less customisable


## 🏆 Winners of each category
- 👯  **Popularity**- Recharts
- ⭐  **Reviews**- VX & Nivo (1/4 ppl give star)
- 📑  **Functionality**- React-Vis & Victory
- ⛑️ **Maintainability**- Victory
- 🐭 **Size**- VX
- 👶 **Easy of Development** - Nivo & Victory


# 🚀  The Journey to Graph-Mordor 👁️

## 📈 Procedure & Focus

### The two most important factors I will take into consideration are:

📑  **Functionality**
 
one of the most crucial aspects of our application is data visualization. We have a good idea of what we would like from our data visualization that is special to our use case (ie. combined chart types), however are not 100% sure what features we would like to include.



🎨 **Design**

our team is composed of developers that would not be able to tell the difference between a 🍼 Charlie original (🥘 Kitchen Wall 🖍️ Crayons) (c. 2020) and a Picasso. Therefore, it is crucial that the design looks great straight from the box 🥡 . 

## 💭 Initial Thoughts
Although Nivo and Recharts were the leaders in terms of UX and overall design, Nivo lacked the most crucial functionality which was the ability to compose different chart types. Each of Nivo's chart types took ownership of the plot and therefore attempting to have two or more chart types on the same plot would merely have one chart type layered & nested on the other. 

## Reporting Criteria ✔️ ❌ ✅
* Ease of layering chart types
* Overall frustration/satisfaction with prototyping
* Design & Overall look into web application

Please stay tuned 🎵 for my findings, I will slowly report my findings 🔍  over the course of the next couple of days

## 📀  [Nivo](https://nivo.rocks/)
### 💭 Initial Thoughts

In terms of design Nivo was the most appealing from the list of six that we initially considered. However, upon searching for the ability to compose a graph with multiple chart types we were disappointed. There was a [github issue with follow-up and examples](https://github.com/plouc/nivo/issues/139) however, from the sandbox they provided we were not impressed. Hopefully upon our experimentation we can get better examples 🤞. Another point against Nivo upon initial glance is that there are not many financial graphs supported. At the time of writing, we have no plans to include financial graphs - however we are a financial website after all... so who knows 🤷.


### 📚 Documentation

The documentation is so far the best I have seen. It is interactive with toggle buttons to be able to quickly visualize what each attribute does to the display of the graph. In addition, it is easy and quick to guide yourself to the resource you need on the current page.

### 👪 Community
Once again, the community seems fairly active and quick google searches of problems we might encounter have shown responses. However, it does not seem to show as many stackoverflow posts as Recharts, but a fairly active github issue thread.

### 📊 Features
From the list, Nivo has many graphs include Sankey Diagrams (commonly used to show the change in data flow over time, map diagrams, gene diagrams, etc. While impressive, it lacks the feature we envy the most which is a composite graph function. From following the [github issue related to composed chart types](https://github.com/plouc/nivo/issues/139) it does not appear as though there is a "clean" or ingrained solution to a composed chart type. Perhaps they will add it to support it in the future 🤞 - as of now no luck.

### 👚 Design
The design is great, the UI is great. It appears to be very fluid and is responsive to the change in web browser. On the scale that the author introduced it ranked the #1 (2.1 on the same scale - ie. 1 is highest, 6 is lowest). 


### 👨‍⚖️ The Verdict
The UX is there, the number of chart types is there, community, maintenance, documentation, and is fairly light weight it misses a crucial and deal-breaking functionality for us. Therefore, although it is heart breaking for me to say 💔 I do not think we should proceed with this library. Perhaps we can keep an eye out for future updates (unlikely? as the linked github issue was opened early 2018 and still nothing on the site) and have a further discussion to transition. At the current state, my verdict is to discontinue the path to Nivo. 

## 📉 [Rechart](https://recharts.org/en-US/)
### 💭 Initial Thoughts

Recharts was most popular in terms of the number of downloads by a large margin. However the author of the blog post I am basing most of my research around attributes this to SEO optimization as they are the first "hits" when searching for react graph (try it yourself). That being said, I am expecting good community support in terms of stackoverflow posts and github issues. However, their contribution pulse is discouraging and couple that with a bug % of 1 in 376 (slightly lower than Victory's 1 in 333) suggests that we may find a trail-ending bug of our graphing journey. One encouraging factor is that it ranks 2.4 on design (1 being highest, 6 being lowest - for reference the highest rated was Nivo coming in at 2.1). 


### 📚 Documentation

The documentation is not anything to write home about. However, it is very similar to most other libraries and contains information in a readily available state for most of our use-cases.


### 👪 Community

After a couple of "odd" error searches on google, I saw an encouraging number of github issues as well as stackoverflow posts. As mentioned in the initial thoughts - due to its popularity there is an active number of posts specific to the library. 


### 📊 Features

Aforementioned, Rechart does not have any "special" financial graphs such as a candlestick, however most of the features that we crave do exist. Examples are on-hover events (showing the data points), custom labels, and most importantly composed charts. 

### 👚 Design

Design is clean and sleek. My personal favorite, nothing for it to be the choosing factor, is that the graph has a re-drawing animation upon loading/re-loading. The color scheme once again is nothing jaw-dropping but we can always customize our own colors.

 
### 👨‍⚖️ The Verdict
A solid library with limited-but very supported functionality that we desire. The design is modern, and in-seam with our overall UI theme. Unless Nivo or React-Vis turn eye-opening design and functionality, this appears to be the current winner (not settling btw, it's not bad).

## ✌️ [Victory](https://formidable.com/open-source/victory/)
### 💭 Initial Thoughts
Upon reading up on Victory it seems promising - although it's not the most popular nor the most reviewed (about 1 in 16 people give it a star on github)
it has many features including a candlestick, cursor, zoom, and brush container. However, it does not include heat maps which can be [visually appealing](https://finviz.com/map.ashx?t=sec). As an aside, it has a healthy contribution/maintenance pulse and a on-average number of bugs. However, it ranks low on the size and aesthetic score coming in at 116.7KB with 25 dependencies, and an average score of 4.7 on a scale of 1-6 (1 being best, 6 being worst) respectively. In addition, the website is well documented however it makes your eyes squint because of the tacky color scheme as well as the 5th-grade-make-an-antique-letter-by-putting-in-oven type card aesthetic. 


### 📚 Documentation
While playing around with the library, the documentation seemed to contain most of the information. However, the documentation didn't seem particularly easy to look around. If we were to proceed, we would need to sit the team down and read through the documentation to have a firm grasp rather than a find-as-you-go approach. 


### 👪 Community
Searching for certain keywords (ie. scale is not aligned victory js) did not turn up any stackoverflow posts but instead their website and very small number of github issues. Overall, the community does not seem very active (ie. my personal stance is that it is used with personal projects rather than commercially). 


### 📊 Features
The key feature (ie. combining chart types) works. Kind of? 😨. Victory's library requires you wrap the individual components of the chart into a VictoryChart component, therefore (theoretically, didn't try it) you could combine all the Victorian chart types into one plot. Also, the XXXContainers mentioned in the initial thoughts turns out to be events/display when you hover over such as being able to select parts of the graph, etc. At this point, I believe that most of the functionality we desire could be implemented using Victory ⚠️ with the caveat being most of it would have to be configured on our own (ie. mouseevents, saving the chart, axis scaling/axis naming etc). 

### 👚 Design
The design is horrid. Just go to their website. It is absolutely horrific. I'm scared to check out the libraries that got a lower rating than this. They offer "themes" which seemed hopeful as they had an ambitious link to "[see all themes](https://formidable.com/open-source/victory/docs/victory-theme)"  (it's just the color scheme that is noticeable). For those lazy to click on the link, there is literally 2 - grey scale (default) and material. 

 
### 👨‍⚖️ The Verdict
Victory seems like a boil-yellow-snow resort for us. It has the capability for us to implement the features that we would like but even that is very bare bone. Just in case I did not make it clear - the design is last-minute rushed 3 A.M. Victorian-themed PPT on Notepad style. Honestly, I reckon I could do better on Paint with my foot. One envious feature is the Native - ie. it is the same in React Native. But... not sure if that's worth the sacrifice ☠️ . Seriously - go check it out but I must warn you - have an eBay page open for new set of eyes that didn't see Victory. 

## 🚗 [React-Vis](https://uber.github.io/react-vis/)
### 💭 Initial Thoughts
React-Vis is a graphing library made and maintained by a dedicated team in Uber. Therefore, as expected the contribution pulse is the healthiest and most active one of the graphing libraries discussed here (by a large margin). Moreover, upon first glance it includes the highest number of charts spanning different use cases. However, it does rank very low (only 2nd from last) on the UX scale.

### 📚 Documentation
No beating around the bush here - the documentation is absolutely horrific. Think 1st year intern on second day of work writing documentation on the firm's entire code base style. There is no clear path to reach a certain target. Once again similar to Victory if we were to pursue this library we would have to sit down the entire dev team and go through the documentation. 

### 👪 Community
Using the common searches used to test the community aspect of previous libraries failed for React-vis. It does not appear to have an active github issue or a stackoverflow community behind react-vis.

### 📊 Features
This may come as a disappointment to the reader - however going through and attempting to figure out their labyrinth of a documentation was too frustrating. However, it appears to have the same ownership-lease relationship as Rechart meaning that composed graph types were most definitely possible.

### 👚 Design
You don't have to be a UX expert to understand the base UX provided by react-vis is not top-of-the-line. It's something I could have made when I was 5 with a whiteboard. 

### 👨‍⚖️ The Verdict
React-vis has a paid, dedicated team supporting and maintaining the library. That being said, I was tempted to find out what this team was being paid - perhaps peanuts? Perhaps they have an internal documentation site they use at Uber because their site as is was horrid. Give it more time, and also some pennies thrown at Uber to keep it out of bankruptcy this may turn out to be a really great library. At this time and for any foreseeable future, this is not a library I could recommend. It has promise, but that's not what we are looking for. 
