# NYC Parks Condition Scores Scraper
# nyc_parks_condition_scraper

This is a scraper using BeautifulSoup, pulling the condition scores for each park listed on the [NYC List of Parks](https://www.nycgovparks.org/park-features/parks-list) website.

The scraper works by looping through each borough, and each page per borough. On each page, the scraper opens the link of each park listed, and grabs the HTML plain text 'Condition Score', which is a score out of 100 assigned to a park via the Parks Inspection Program (PIP). 

Because the website will rate limit the scraper, checkpoints and 30 minute sleep timers are coded into the scraper, so that it can still run when the page temporarily blocks the code. The checkpoint code saves a file of all the data scraped so far. If the scraper is ended by accident, the code can read the checkpoint file and pick up where it left off.

#### AI Discolsure

Every line of code was written by a human. However, Claude Code was used to help educate on how to get around the rate limiting of the website. It was Claude's suggestion to save a checkpoint file every 100 parks, for example.

The scraper is annotated with comments, so that every line is understood by users, and it can be replicated without the use of AI assistance in the future.
