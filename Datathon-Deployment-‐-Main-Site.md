# Datathon Page

**Link**: `https://ds3utsc.com/datathon`

This page will serve as a way for us to provide information about the Datathon, show details like the overall themes and way to place our sponsors upfront. The recommended layout for this page is as follows: 

1. **Hero Section**: Contains the main details like the time and place and must have a link to the registration form 
2. **About Section**: Contains general description of the Datathon and what participants can expect from us.
3. **Theme Section**: Contains the Themes of the Datathon (If Applicable).
4. **Sponsors section**: Contains the Sponsors of the Datathons, usually a logo image and link to their website.

# Leaderboard

These pages are all responsible for showing leaderboard variants based on the available information. To make use of these pages, the site assumes that the following exists:

* MongoDB Atlas Instance of the DS3 Datathon
* Collection: `leaderboard` to exist on the instance
* (To Show Content) Collection: `leaderboard` must have an entry

To ensure that participants are not spending all their time on these pages, they should be cached so that updates seem to happen infrequently.

## Public Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard`

This page shows the team scores based on all small subset of the test cases that everyone has access to. By default, if there is no public leaderboard entry in the Collection, then it will state another time to check the page. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push live updates to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Deployment) to deploy the **Datathon-Leaderboard**

## Private Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/private`

This page will be similar to the above leaderboard, except it will display the true scores of the submissions since it will make use of the remaining test cases that only we have access to. This page should not have any links mentioned in the Navigation Bar as it will only be used during the end of the Datathon. By default, if there is no private leaderboard entry in the Collection, then it will state another time to check the page. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push the entry to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Update-Non%E2%80%90Public-Leaderboard#for-private-leaderboard)

## Final Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/private`

This page will be similar to the above leaderboard, except it will display the final scores with any bonus points earned from in-person events. This page should not have any links mentioned in the Navigation Bar as it will only be used during the end of the Datathon. By default, if there is no final leaderboard entry in the Collection, then it will state another time to check the page. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push the entry to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Update-Non%E2%80%90Public-Leaderboard#for-final-leaderboard)

## Past Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/past`

This page will be similar to the above leaderboard, except it will display the past final leaderboard based on the year selected by the user. This page should have a link mentioned in the Navigation Bar.

# Cleanup

## Datathon Page

## Leaderboard