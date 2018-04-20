### Target
* Only link SnG and FMI when user select store of #2800 (super) and #1059(hyper)
* Light link so that user need to jump between two mini-programs
* Launch product recommendation enabled by WeChat personalization API in this flow

### Benefits
* User can experience a closed-loop experience: search an item, find it using map, scan the code, and purchase it. 
* Traffic flow into FMI from SnG
* Test and understand the personalization API effect through A/B test

### User story version A
1. User select store 2800 or 1059 and see a different homepage with a search bar 
2. User input the search keyword and confirm to search
3. User jump to FMI (repeat user) and land in the search result of that store
3. User jump to FMI (first-time user), agree permission first and land in the search result (possible?) of that store
4.
4. User (check the product detail page) and click “找货” button and see the map with a Scan icon floating on the map
5. User jump to SnG scan window and scan an item
6. The item is added into user's shopping cart

### User story version B
1. User select store 2800 or 1059 and see a different homepage with a search button 
3. User press the button and jump to FMI (repeat user) and land at the homepage of FMI with store selected
3. User press the button and jump to FMI （first-time user) agree permission first and land at the homepage of FMI with store selected
4. User input the search keyword and continue **the verison A flow** 

child story of product recommendation on SnG home page
1. User select store 2800 or 1059 and see a different homepage with a zone of recommended items 
2. User click one item, jump to FMI and land in product detail page of that item in that store and continue the flow