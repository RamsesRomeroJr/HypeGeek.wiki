# Planned Routes

## /sneaker/home [“GET”]
---
- gonna use Sneaker-Api “trending” function to return an object of shoes
- Use info like Thumbnail, StyleID, Lowest Price and name of shoe to generate a couple shoes on landing page

## /sneaker/search/:sneaker [“GET”]
---
- make api call through Sneaker-Api to search shoe and send a response of an object the exact same as the home route 

## /sneaker/info/:styleID [“GET”]
---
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


## /sneaker/favorite/:styleID [“POST”]
---
- expecting to receive userID
- Grabs Params styleID
- Creates new row on table FavoriteShoes with userID and styleID
- So when users go to there favorites table the StyleID is used to fetch shoe info through Sneaker-Api and grab thumbnail, and name of shoe

## /sneaker/unfavorite/:styleID [“POST”]
---
- Expects UserID
- Grabs params styleID
- Checks database to see if something matches userID and StyleID
    - If so it deletes instance of favoriteShoes so the user doesn’t have it on their favorites list
## Other Routes:
---
- boilerplate Auth (can’t check routes atm my pc’s dead waiting for electricity to come back)
