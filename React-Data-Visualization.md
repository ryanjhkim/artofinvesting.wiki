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
### 👪 Community
### 📊 Features
### 👚 Design
### 👨‍⚖️ The Verdict
## 📉 [Rechart](https://recharts.org/en-US/)
### 💭 Initial Thoughts
### 📚 Documentation
### 👪 Community
### 📊 Features
### 👚 Design
### 👨‍⚖️ The Verdict
## ✌️ [Victory](https://formidable.com/open-source/victory/)
### 💭 Initial Thoughts
Upon reading up on Victory it seems promising - although it's not the most popular nor the most reviewed (about 1 in 16 people give it a star on github)
it has many features including a candlestick, cursor, zoom, and brush container. However, it does not include heat maps which can be [visually appealing](https://finviz.com/map.ashx?t=sec). As an aside, it has a healthy contribution/maintenance pulse and a on-average number of bugs. However, it ranks low on the size and aesthetic score coming in at 116.7KB with 25 dependencies, and an average score of 4.7 on a scale of 1-6 (1 being best, 6 being worst) respectively. In addition, the website is well documented however it makes your eyes squint because of the tacky color scheme as well as the 5th-grade-make-an-antique-letter-by-putting-in-oven type card aesthetic. 


### 📚 Documentation
### 👪 Community
### 📊 Features
### 👚 Design
### 👨‍⚖️ The Verdict
## 🚗 [React-Vis](https://uber.github.io/react-vis/)
### 💭 Initial Thoughts
### 📚 Documentation
### 👪 Community
### 📊 Features
### 👚 Design
### 👨‍⚖️ The Verdict

