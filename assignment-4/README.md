# CS 424 Assignment 4

#### Aidan Pina
#### Mohmed Patel


# How To Run Code

1.) Download WhatnotDataRefined1023.csv, this is our uncleaned dataset with most recent attributes.

2.) Download Assignment_4.ipynb

3.) Open up a Google Colab

4.) Upload Assignment_4.ipynb in Google Colab

5.) Upload WhatnotDataRefined1023.csv into the local files of your Colab.

6.) Run the code (the data cleaning is already part of this notebook so you just need to run the code on WhatnotDataRefined1023.csv)

7.) If you want to download the html instead of interacting with it inside the collab, go to your local file section and you should see whatnot_dashboard.html. Download it and open it to interact with it. 

# Task 1: Build Your Final Visual Analytics Interface

<img width="1004" height="817" alt="image" src="https://github.com/user-attachments/assets/934765d6-3706-4e6a-a55d-93ce6971134c" />


Above is our visual analytics interface. It is a linked dashboard that contains 4 views of all our Whatnot clothing streams. The top left is an interactive visual of mean ending bid per stream. Along with showing the mean ending bid per stream, when you click a bar, it filters the rest of the other views to that specific stream. The top right is an interactive visual of a line chart of ending bid by item order. You can drag to brush to get a specific range of items. Doing so will also update the other views to show only those specific items. The bottom left is a interactive visual of a heatmap that displays mean ending bid by type and size. Clicking a cell will filter other visuals and provide more information of what you clicked such as what stream they were apart of and information depending on what bar chart you have. The bottom right is an interactive visual of a ending bid distribution boxplot where you can see the distribution of ending bid based on bid type, type, style, wear, stain, and starting bid. 


In Assignment 3, we compared a static line chart with a dropdown version where it filters each stream. Our results from the user study showed that most of the testers preferred the static chart. So we made the line chart inherently static and if a user wants to filter then they are allowed to using a different view (bar chart for example). You can see how the visualization changed below with a before and after images. Another observation we saw from the study was that everyone answered our question correctly. Since the dropdown wasn't needed, we wanted to remove it and decided we wanted to see if we could answer more questions from this visualization or make our previous questions be answered more easily. Because of the change we made from our first observation, we were able to add brushing to the line chart. Dragging over a range of items filters the bar chart, heatmap, and boxplot to only those items. This allows us to answer more questions such as whether early or late items in a stream sell for more.


Before

<img width="781" height="411" alt="image" src="https://github.com/user-attachments/assets/7d139b0f-2c59-4738-933d-886544cf31ca" />

After (allows brushing and can be filterd using other views)

<img width="472" height="326" alt="image" src="https://github.com/user-attachments/assets/29f44516-80d7-4cc9-9fa6-576ab7a66174" />







# Task 2: Investigate Your Data and Report Findings

## DQ1:

### Analytical question: How do clothing type and size affect the average final selling price of an item?

  

Analytical process: We used our heatmap to compare the average ending bids across different clothing types and sizes. We looked at the color shade of each cell while also considering the number of items represented by each cell. We then used the Type option in our ending bid distribution visualization to compare the median, spread, and outliers of each clothing category. This allowed us to see whether higher averages were representative of the clothing type or simply caused by a few expensive items.


Finding: We found that clothing type appears to have a stronger relationship with ending bid than clothing size. Jackets generally had higher ending bids compared to other clothing types. However there was no clear indication of any clothing sizes being consistently sold for more.

**Supporting evidence:**


Measurement|Result|
|----------------|-------------------------------|
|Total jackets | 53 |
|Medium jackets | 7 |
|Average ending bid of medium jackets | Approximately $93 |
|Total crewnecks| 157 |
|Large crewnecks | 54 |
| XL crewnecks | 69 |

The jacket row in our heatmap is generally darker than the other clothing types. Our boxplot also shows that jackets have a higher median ending bid and a larger distribution of higher priced items than the majority of other clothing types.


<img width="627" height="263" alt="image" src="https://github.com/user-attachments/assets/c6d97ce9-f930-47da-a8ca-d8b2c05ff62f" />


Interpretation and limitations: This suggests that the type of clothing being auctioned may be more important than its size when determining its final selling price. A big limitation is that certain combinations of clothing types and sizes have very few entries. An example is the highest average in our heatmap comes from only seven medium jackets. Other attributes such as things like brand or vintage date that we didn't record could explain it or even ones like wear and stainage which we did have.



 ## DQ2: 

### Analytical question: Does the type of auction format, traditional Auction or Sudden Death, affect the final selling price of an item?

**Analytical process**: We used our horizontal bar chart to compare the mean ending bid of each stream. We compared streams based on their auction format to see whether one format consistently performed better than the other. Our interface also allows us to select individual streams and change the ending bid distribution to group items by Bid Type for further comparison.


**Findings**: We found that Sudden Death shows generally had higher stream-level average ending bids than Auction shows. But that does not mean Sudden Death guarantees higher selling prices since some Auction streams performed better than certain Sudden Death streams.

  

The three streams with the highest average ending bids were all Sudden Death streams but the Nike Sudden Death stream had an average ending bid of $14 which was lower than three Auction streams that averaged $18.

<img width="454" height="303" alt="image" src="https://github.com/user-attachments/assets/96bc4ee8-a886-44d4-a765-b22a683e448a" />

<img width="449" height="383" alt="image" src="https://github.com/user-attachments/assets/a3f21757-1ff6-4023-8445-3f8d896b25ac" />


**Interpretation and limitations**: This means that Sudden Death may be associated with higher selling prices. One possible explanation is that the time pressure of Sudden Death encourages buyers to place higher bids. But due to the different brands and clothing types we cannot assume or conclude that the auction type is solely responsible for the prices. Also each stream contains a different number of items and we only recorded four streams of each format so we didn't have a large pool to analyze from.

## DQ3:


### **Analytical question**: Do sellers save their most valuable items for the end of a show, and does this pattern differ depending on the auction format?


**Analytical process**: We used our line chart to analyze how ending bids changed as each stream progressed. The horizontal axis represents the order in which items were auctioned while the vertical axis represents the ending bid trend. We compared the solid lines representing Auctions and the dashed lines representing Sudden Death. Our interface also allows us to brush a range of items or select individual streams to examine specific portions of a show.

**Findings**: We found no evidence that sellers save their most expensive items for the end of a show. Auction streams seemed to maintain consistent prices throughout their shows, while Sudden Death streams experienced greater fluctuations usually in the beginning.

**Supporting Evidence**:

Several of the highest peaks in our line chart occurred within the first 30 items rather than near the end of the streams. The longer Auction streams did not show a crazy increase in ending bids as they started selling their final items.


Stream | Observed price trend|
|----------------|-------------------------------|
|Carhartt | Large early fluctuations, reaching approximately $85 on the trend line |
|Sports | Peaks near $60 early in the show before decreasing |
|Workwear Pants | Remains relatively consistent around 15–20 |
|VTG Sweater | Remains mostly below $10 throughout the show |

<img width="478" height="318" alt="image" src="https://github.com/user-attachments/assets/371d322a-e05b-4e8f-81bc-aa656393fc1a" />

<img width="455" height="396" alt="image" src="https://github.com/user-attachments/assets/3e760cbf-1f6b-41cc-a0af-44b71445cf5c" />

**Interpretation and limitations**: This suggests that the order in which an item is auctioned may not be a strong predictor of its ending bid. It also suggests that Sudden Death streams may experience greater price variation than Auction streams. The limitation is that our streams have different lengths, clothing categories, and sellers leaving many possible reasons for price variation. We also do not have information about the channel’s intentions when organizing their shows. Because of this we cannot determine whether sellers intentionally place more valuable items at specific parts in a stream.


**Unable to Adequately Resolve**:

One of our original domain questions was whether certain clothing types or styles receive more bids than others. Although our interface allows us to compare ending bids across clothing types and styles our dataset does not contain the actual number of bids placed on each item. For example we can see that jackets generally sell for higher prices but this does not necessarily mean that jackets receive more bids. Any item that had a high ending bid could have received only one or two bids and sell for more than an item that received many smaller bids.

Because of this limitation we can’t accurately determine which clothing types generate the most bidding activity or buyer engagement. In the future we could record the number of bids, unique bidders, and viewer counts for each item to better understand the relationship between buyer engagement and final selling prices.


# Task 3: Document the Evolution of Your Project

Assignment 1:


<img width="627" height="255" alt="image" src="https://github.com/user-attachments/assets/27603fdd-195e-4e47-a5ab-600c2adeb547" />
<img width="626" height="257" alt="image" src="https://github.com/user-attachments/assets/71cc6d71-b80f-4a20-b0af-91f95daa5d89" />


When we first started this project our main goal was to better understand what drives the prices of clothing in the vintage community on whatnot. Since we both had experience using the app and going to events like Thriftcon and Thrift2Death we were interested in how viewer counts, bidding activity, clothing categories, starting bids, and auction formats influenced final selling prices. The issue started when we began collecting data in Assignment 1 where we realized that some of the questions weren’t possible to answer given our method of data collection. Since we were manually recording all attributes while watching these livestreams it was very difficult to collect absolutely everything due to the speed at which auctioneers went through items made it difficult to consistently record attributes like brands, viewers, and number of bids. 

So we shifted our focus toward attributes that we could reliably collect and compare. Our original dataset consisted of 310 items across 5 streams. As the project progressed we expanded our dataset to add another 3 streams and introduced additional attributes like wear and stainage to allow us to investigate other possible avenues to explaining trends and prices. We also cleaned the data and standardized the clothing categories to make it more concise using a python script. 

Our domain questions eventually changed to be more centered on the relationship between clothing type, size, and ending bids. As well as things like Auction vs Sudden Death streams, ending bid trends, and stream progression. Rather than fixating on the buyer and their behavior we look at potentially explaining price variation through patterns and more realistic attributes.


Assignment 2:


<img width="627" height="187" alt="image" src="https://github.com/user-attachments/assets/2894f0a3-3c01-4f48-bc5b-af1411193352" />
<img width="627" height="432" alt="image" src="https://github.com/user-attachments/assets/d5a88419-eeae-48a9-b30f-726a5d30ea1b" />
<img width="625" height="440" alt="image" src="https://github.com/user-attachments/assets/623d05a6-c972-4c0e-b08f-cc63e7d64cb8" />
<img width="383" height="300" alt="image" src="https://github.com/user-attachments/assets/efc6a568-41e1-48fc-8749-fb2183282cfa" />


During Assignment 1 we came up with a multitude of visualization sketches using a drawing tablet that explored a wide variety of attribute combinations. One of the largest issues early on was that we wanted to display as much information as possible in a single visualization without it being overwhelming or data vomit. We eventually realized that a simpler approach to avoid visual clutter would make our domain questions easier to answer. 

So in Assignment 2 we began implementing more specific and concise visualizations to target domain question needs. This includes one like our heatmap that evolved from just showing average ending bids by type and size to also displaying a quantity on the cells per item. This was extremely important because some of our highest averages came from a low quantity of sales which is valuable information we can't afford to exclude. Another design choice was removing pants from the heatmap because the sizing system couldn't accommodate Length by Waist sizes properly. 

Our visualization comparing Auction vs Sudden Death originally had a dot plot where each dot was the average ending bid of a stream. We realized averages by themselves would hide valuable information again about the distribution of prices. This led to us introducing a separate boxplot. Our final interface includes a horizontal bar chart that marks it easier to rank and select individual streams while the boxplot serves the purpose of variety and exploration of all attributes.

Our line chart also went through several adaptations where it started as a single line representing one stream, evolved into a multi line chart comparing stream formats, and eventually individual colors for streams and different lines for types of auctions. We considered separating each stream into its own separate chart to reduce clutter but instead we opted for an easier method to differentiate based on user choice. The biggest difference between our initial sketches and final interface is that our visualizations are now part of a single interactive dashboard rather than separate charts which allows the user to explore many aspects of the data for all exploration.


Assignment 3: 

<img width="624" height="559" alt="image" src="https://github.com/user-attachments/assets/d4518336-62f1-472b-82c4-fb0dd993634d" />

<img width="623" height="580" alt="image" src="https://github.com/user-attachments/assets/ebb42982-f5dc-4448-94a0-a06f80517ef5" />

We wanted to evaluate whether introducing interactive filtering would improve the efficiency and accuracy of users completing certain tasks. We compared a static version of our line chart with an interactive dropdown version. Our evaluation consisted of 10 people who all managed to answer the questions perfectly regardless of version. Even though we had 100% accuracy in both versions we had an interesting observation pop up where we saw all testers prefer the 8 stream static version of the chart. They intentionally chose to view the chart with all 8 lines overlapping even though that meant more visual clutter. 

These results made us revisit our assumption of less is better and that actually influenced our final interface by encouraging us to keep the complete overview of data while keeping the option to interact if needed. Our final interface has the ability to select streams from the bar, brush ranges of items, select heatmap cells, and change grouping of our boxplot. Even though the evaluation did not prove interaction is better it still helped us understand that intentional design can outweigh visual clutter.


Findings:


<img width="627" height="481" alt="image" src="https://github.com/user-attachments/assets/733c942b-7d4e-498e-ae27-59910046c555" />


Throughout our exploration we made lots of changes both based on interest and reaction to reality. Passion and interest were a great start to the project and allowed us to have a general direction to go in for our data analysis project but it was the patterns and unexpected observations that helped to refine all of our ideas. 

One of the most important unexpected patterns was how much the jackets stood out compared to all other clothing categories. The final heatmap shows not only a high intensity blue that indicates a high average bid ($93) on one cell and all others in that row of jackets were darker than other types. However this also helped us learn the importance of sample size since quantity plays a large role in the average price for jackets considering there were only 7 in the darkest cell.

Another finding was that Sudden Death streams generally had higher average ending bids than Auction streams. This is backed by the top 3 highest average ending bid streams being Sudden Death but it isn't enough to concretely claim that Sudden Death produces more money than Auction since one of the Sudden Death Streams performed worse than most Auction streams. This showed that auction format alone isn't enough to explain differences in prices that other attributes could explain.

Overall our understanding of the Whatnot environment became more complex as the project progressed. We originally wanted to identify specific attributes that determine how much an item sells for but our findings suggested that the selling prices are influenced by a wide range of factors rather than one attribute alone. But we also saw that a single relationship between two attributes does not necessarily mean one causes the other. If we were to continue this project we would need to collect more streams to have a larger sample size and potentially adding attributes like brand, viewers, and bid numbers in order to see if there are other factors at play for price variation.



# Task 4: Development Process and Individual Contributions


One challenge we encountered was figuring out how to return the dashboard to its original state. We found that while we were exploring our linked view that we didn't have a way to return to the beginning. This was difficult for us because we had no experience with Altair and later on knowing that Altair has no built in reset all implementation. From what we knew at the moment the only way to get back to the original state was to rerun the code. We did not want that to be the only way to reset so we tried to find alternatives. Our resolution to this challenge was that we found out that Altair is a python library that generates Vega-Lite specifications. From there, we learned that Vega-Lite had a default behavior of being able to double click to clear a selection. This is essentially the reset we were looking for and was hidden under our noses all along. However, one big issue with this was that when we double clicked to reset our views, it would clear the boxplot completely and leave no fields to group by. We fixed this issue by changing some parameters so when we reset, it wouldn't affect the box plot and keep it as it was. One limitation that we see is that our double click is a global reset (clears every change we made to every view) so we can't reset a specific view. This is something we learned about Altair/Vega-Lite. In the end we decided that making this option would be pretty complex to do and not make sense in our view since if we reset one view specifically, it wouldn't match what the other views show.


<img width="563" height="28" alt="image" src="https://github.com/user-attachments/assets/dbb3152d-c1ac-43a8-97c8-924a8325ba6a" />

Making clear = False allows the boxplot to be unaffected by the double click reset



Another challenge we encountered was when we were trying to display the views together in a presentable format. In our first attempt, we found that the 4 visualizations had different sizes when putting them together. Moreover, our legend from the heat map was nowhere near the actual heat map. This was challenging because one, we had little to no experience/knowledge in combining different visuals and making it actually runnable, and two the library/approach we used, Altair had no built in panel layout. We tried changing the spacing values of each rectangle so they would become aligned but we found no luck and everything just looked the same. The resolution we found was to replace the panel values with hard coded dimensions. This way, all the tiles in the same row have equal height and are able to be side by side. We also made the heatmap legend and the boxplot bubbles share one BAND row so they stay in the position we want. A limitation of this approach is that all the sizes are hard-coded so the layout cannot be resized. We think that this is a good tradeoff given the scope of this project. We learned that Altair can't do everything and it's easiest if we make everything explicit. 


Our original version 

<img width="882" height="678" alt="image" src="https://github.com/user-attachments/assets/055a2780-ef47-4fdc-95a1-f6d77048455d" />





## Collaborations 


Member | Data | Visualizations/code | Analysis & writing | 
|----------------|-----------|-----------|-----------|
|Aidan Pina | Collected 5/8 streams, data dictionary, CSV conversion | Visualizations for Assignments 3 and 4 | Half of the written portions for each assignment; 3 Assignment 1 sketches|
|Mohmed Patel | Collected 3/8 streams | READMEs, Visualizations for Assignments 2, 3 and 4| Half of the written portions for each assignment; 3 Assignment 1 sketches, markdown creation and writeups |



We collaborated on every assignment as equally as possible, and design decisions, analysis and writing were shared between us. Some work was done individually, such as the data collection and the data dictionary. See our GitHub repository for a **rough** picture of who did what. We didn't put commit links here because a commit under one person's name does not mean they did all the work in that file, since the other person may have started it or contributed to it. The table above gives a good idea of who did what. 











