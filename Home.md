# Winestore
WineStore  is an online shop that allows consumers to order  bottles of wine.

This specification is not complete, a temporary, style-less website design is being used while functionality is being tested.

## User Profiles
These users are potential users to keep in mind when designing the site. Testing should include tests for the tasks each user is expected to perform when interacting with winestore.

**Larry** drinks wine with meals most nights. Value is his most important factor in choosing wine. He even sells the empty bottles to a recycling plant just so he can squeeze a little more value from them. He accesses the site from a public library with free internet access.

**Gretel** runs a small restaurant in the CBD. Her menu includes a small range of specific red, white and sparkling wines plus whatever is good value as house wines. She runs on a tight budget, so only minimal stock is maintained and Gretel makes regular orders several times a month.

**Reginald** doesn’t usually drink wine, it is reserved for weddings and other special occasions, but he demands the best. He is very particular about his wine selection and will often order cases at a time for storage in his wine cellar. Reginald doesn’t directly interact with the website but shouts instructions at his caddy, who uses the website on their smartphone.

**Francesca** is a sales and marketing representative for WineStore who is responsible for following up customer questions and updating the content of the wine description and winery information. She also has authority to offer customers discounts at her discretion. Francesca also orders stock from wineries. She likes to be prepared, and that means being able to see things in great detail.

**Morgan** works at the WineStore warehouse. His job involves receiving customer orders and preparing the wine for shipping, monitoring inventory levels and letting Francesca know when they are running low on a particular wine. He appreciates simplicity: he can adapt to technology that fits the purpose, but if it’s too confusing he would rather go back to sending emails back and forth with Francesca. He still uses a late 90s Nokia phone and drives a VW Combi.

## Pages
### Search page (search.php)
Default entry to site. Includes a form that allows users to search by various search criteria.
### Answer page (answer.php)
Processes POST requests from Search page. Does not output html - redirect to Results page.
### Results page (results.php)
Displays search results from Answer page with appropriate formatting.