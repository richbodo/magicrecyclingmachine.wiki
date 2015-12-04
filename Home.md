
# Notes:

**M1 flow:**

**Home Page:**
* Top section: User can upload an Image, with Title and a Description by hitting the Create button - this represents an "Artwork".  
* Bottom section: User sees list of all artwork with titles but not descriptions, one per line
* User can click on an artwork to open the artworks page, which has a unique url.

**Artwork Page:**
* User sees image at the top of the page, with title above and description below, and username who uploaded it
* Form below the description allows user to bid (enter a dollar amount) on the auction with a Bid button.
* Below that, the entire bid history, with usernames and amounts, newest to oldest, can be seen.

Right now, we're trying to wrap our heads around mongo and relational data.  We will have a schema something like this (We don't know, exactly, if it should be three collections or something else.  We're just winging it.).

    Artwork
      ID
      Title
      Description
      Image_id
      Bids [bid_id, bid_id, bid_id, ...]

    Bid
      ID
      User_ID
      Amount
      Timestamp

    User
      ID
      Username
      Email
      Blah, blah, blah
      Artworks[artwork_id, artwork_id, artwork_id,...]

**Notes:**

Reading this:

http://blog.mongodb.org/post/72874267152/transitioning-from-relational-databases-to-mongodb