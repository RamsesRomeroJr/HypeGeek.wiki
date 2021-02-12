[Sketches of Wirefram](https://www.figma.com/file/IfuHx63uL8N3ylhUASggDj/Untitled?node-id=0%3A1)
---
[db diagram](https://drawsql.app/flavorgram/diagrams/hypegeek)
---
## Project Description

HypeGeek is THE site for sneaker heads to get all the info they need on their favorite pair of shoes or to find out what shoes are trending1!
Through HypeGeek sneaker heads can find the cheapest price on a particular size saving them time from looking across multiple sites.

## MVP

- User search for shoes
- User favorite shoes
- User find cheapest price
- Graph on price change over time

## Technologies

- React
- Node.js
- Express
- Sneaker-Api
- (some library to turn data into line graph)
- date library(still gotta figure out)
- Heroku
- Sequelize
- PostgresSQL
- CSS
- Styled Components
- react icons
- Material UI
- Chart.js

## stretch goals

- s3 for user Avatar
- user post? and tag what shoes they're posting

## Planned Routes

### /home [“GET”]
- gonna use Sneaker-Api “trending” function to return an object of shoes
- Use info like Thumbnail, StyleID, Lowest Price and name of shoe to generate a couple shoes on landing page

### /search/:sneaker [“GET”]
- make api call through Sneaker-Api to search shoe and send a response of an object the exact same as the home route 

### /sneaker/:styleID [“GET”]
- Make api call through Sneaker-Api to search pricing info on shoe through the styleID
- Response object containing 
    - Shoe Name
    - Shoe prices for each size from each website(StockX, goat, flight club etc)
    - Links of each site for that shoe
    - Thumbnail, and images array
- Maybe good time to save data for graph?
    - Like styleID, Date(today’s), lowest-price, 
    - Then when someone hits this route again I’d save the info again, then use saved info to query Table (“data”) and use that info to create line graph?? Not sure haven’t worked with graphs yet
    - Then also return query of all table(“data”) that matches the styleID?


### /sneaker/favorite/:styleID [“POST”]
- expecting to receive userID
- Grabs Params styleID
- Creates new row on table FavoriteShoes with userID and styleID
- So when users go to there favorites table the StyleID is used to fetch shoe info through Sneaker-Api and grab thumbnail, and name of shoe

### /sneaker/unfavorite/:styleID [“POST”]
- Expects UserID
- Grabs params styleID
- Checks database to see if something matches userID and StyleID
    - If so it deletes instance of favoriteShoes so the user doesn’t have it on their favorites list
### Other Routes:
- boilerplate Auth (can’t check routes atm my pc’s dead waiting for electricity to come back)

## React-Components:

### NavBar-Splash
- gonna have HypeGeek Logo top left (check wireFrame for reference)
- About button for info on the creator(me)
- Doc button for GitHub repo
- Login button for login (modal?) still tryna think if it’ll be a page or a modal 
* Sign-Up Component

### NavBar-Landing Page
- the exact same as NavBar-Splash component except that instead of login button it’ll be a profile button
- Profile button will be a drop down with the option to see favorites (modal) or profile which will return user info from session store in redux 
- And will also include search component

### Sign-up
- Has following inputs
    - Username
    - Email
    - Password
    - Confirm password 
- Button for sign-up which makes fetch to back-end to sign up
- Button for login (either opens login or changes page to have a login instead of signup)-check wireframe for reference 

### Login
- either a modal
- Or the same as signup but instead of all inputs it has Email/password inputs 
- Makes call to login route

### Search 
- gonna be styled search bar
- Takes user input and calls [/search/:sneaker] on enter key
- Returns Search-Result’s page

### Search-results-page
- Dispatch thunk [/search/:sneaker] gets info to display list with Thumbnail, shoe name and lowest price 
- If user clicks on shoe, takes them to individual page

### Landing-Page
- Dispatch thunk to [/home] to get object of info use that to display containers with Thumbnail, shoe name and the lowest price (check wireframe for reference)
- If user clicks on shoe it takes them to individual page

### Individual-page 
- Dispatch Thunk [/sneaker/:styleID] to get imagesArray, shoe name, all prices/sizes
- Display images like corsal so user can user arrows to go to next picture
- Display table with sizes and prices from each size with each price being links to site
- Favorite component
- Figure out how to do graph with data

### Favorite 
- star icon? If clicked it changes to yellow?
- Checks redux (maybe change session to include users favorites) and if current styleID is in session the star is yellow
    - Then on click it’ll dispatch[”/sneaker/unfavorite/:styleId”] and after it returns with no error it’ll turn from yellow to empty star
- If current styleID is not in session store then star displays empty 
    - Then on click it’ll dispatch[“sneaker/favorite/:styleId”] and after it returns with no error star fills yellow(maybe look up animation style)

### About page
- top of page (below NavBar-Landing) shows images of GitHub, LinkedIn, AngelList and when hover over image it shows my username for each of those then on click it’ll open a page of my page for those
- Below that it’ll show a description about the page 
- Include the technologies I used? (Ask Advicer)
- Maybe not own page maybe make this modal? 
