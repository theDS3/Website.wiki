# Datathon Page

**Link**: `https://ds3utsc.com/datathon`

This page will serve as a way for us to provide information about the Datathon, show details like the overall themes and place our sponsors upfront. The recommended layout for this page is as follows: 

1. **Hero Section**: Contains the main details like the time and place and must have a link to the registration form 
2. **About Section**: Contains general description of the Datathon and what participants can expect from us.
3. **Theme Section**: Contains the Themes of the Datathon (If Applicable).
4. **Sponsors section**: Contains the Sponsors of the Datathons, usually a logo image and link to their website.

Example implementations can be found in this [folder](https://github.com/theDS3/Website/tree/main/src/components/Datathon)

# Leaderboard

These pages are all responsible for showing leaderboard variants based on the available information. To make use of these pages, the site assumes that the following exists:

* MongoDB Atlas Instance of the DS3 Datathon
* Collection: `leaderboard` to exist on the instance
* (To Show Content) Collection: `leaderboard` must have an entry

To ensure that participants are not spending all their time on these pages, they should be cached so that updates happen infrequently. We do this in Next.js by using [Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config#revalidate)

## Public Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard`

This page shows the team scores based on a small subset of the test cases that everyone has access to. By default, if there is no public leaderboard entry in the Collection, then it will include text explaining why. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push live updates to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Deployment) to deploy the **Datathon-Leaderboard**

## Private Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/private`

This page will be similar to the above leaderboard, except it will display the true scores of the submissions since it will make use of the remaining test cases that only we have access to. This page should not have any links mentioned in the Navigation Bar as it will only be used during the end of the Datathon. By default, if there is no private leaderboard entry in the Collection, then it will include text explaining why. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push the entry to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Update-Non%E2%80%90Public-Leaderboard#for-private-leaderboard)

## Final Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/private`

This page will be similar to the above leaderboard, except it will display the final scores with any bonus points earned from in-person events. This page should not have any links mentioned in the Navigation Bar as it will only be used during the end of the Datathon. By default, if there is no final leaderboard entry in the Collection, then it will include text explaining why. If there exists an entry then it will generate the leaderboard and a timestamp of how fresh the data is.

To push the entry to this page, follow the instructions [here](https://github.com/theDS3/Datathon-Leaderboard/wiki/Update-Non%E2%80%90Public-Leaderboard#for-final-leaderboard)

## Past Leaderboard

**Link**: `https://ds3utsc.com/datathon/leaderboard/past`

This page will be similar to the above leaderboard, except it will display the past final leaderboards. This page should have a link mentioned in the Navigation Bar. Currently, there is only one entry displayed but in the future, more final standings will be entered.

# Setup

## MongoDB Atlas

1. Sign in to the DS3 Developers [MongoDB Atlas](https://account.mongodb.com/account/login) using the DS3 Developer Google Account

2. Check to see if the `aws-ds3-datathon` cluster is active, if it is not activated then activate it

3. Go to the Sidebar to look for `Database Access`

4. Select the User Name: `netlify-datathon-leaderboard` and Click `EDIT`

5. Click `Edit Password` 

6. Click `Autogenerate Secure Password` and save the `<PASSWORD>` to be used for Deployment

Once official dates have been set for the Datathon then: 

1. Update these 2 variables: `datathonStartDate` && `datathonEndDate` [(Permalink)](https://github.com/theDS3/Website/blob/4d771b423725b2ad1972fdd5a4b3377cf9f9afa3/src/utils/datathon.ts#L3-L4)
   - Leaderboard Page (except Past) will query and render if a user visits the site during those days
   - Updates the `robots.txt` to ensure Datathon Pages will be seen by search engines
2. Create an appropriate Datathon Page:
   - Include the Sponsor Logos and Descriptions
   - Include the Offical Registration Form Link
   - If the event is to be held with MLH, make use of the MLH [Badge](https://github.com/theDS3/Website/blob/main/src/components/Datathon/MLH/index.tsx) 
3. Create a new Upcoming Event on the Main Page after the Teams Section for the Datathon

After all the required changes are complete for the Datathon, follow the instructions in the [CONTRIBUTING.md](https://github.com/theDS3/Website/blob/main/CONTRIBUTING.md) to deploy it to the development site and once you have a final sign-off you are free to deploy to the production site.

## Deployment

1. Login to Netlify using the `devDS3` GitHub Account

2. Select from the Sites Card the site called `ds3utsc.com`

3. Click the `Deploy` Tab on the Sidebar

4. Click `Unlock to start auto publishing` Button

5. Click the `Site Configuration` Tab on the Sidebar then `Environmental Variables` on the smaller sidebar

6. Update the Environmental Variables on Netlify used to access MongoDB Atlas: Crucial for the Leaderboard Page
   - Generate the `<PASSWORD>` for the Database User `netlify-datathon-leaderboard` and use it below
   - For Development Site:

      ```bash
      MONGO_URI='mongodb+srv://netlify-datathon-leaderboard:<PASSWORD>@aws-ds3-datathon.gjox5mc.mongodb.net/?retryWrites=true&w=majority&appName=aws-ds3-datathon'
      MONGO_DB='dev'
      ```

   - For Production Site:

      ```bash
      MONGO_URI='mongodb+srv://netlify-datathon-leaderboard:<PASSWORD>@aws-ds3-datathon.gjox5mc.mongodb.net/?retryWrites=true&w=majority&appName=aws-ds3-datathon'
      MONGO_DB='prod'
      ```

7. Create a new PR from `dev` to `main`

8. Merge the new changes from `dev` to `main` once approved, this will cause the Netlify CD pipeline to initiate

9. Monitor the Deploy

# Cleanup

1. Update these 2 variables: `datathonStartDate` && `datathonEndDate`:
   - Ensures the users are unable to pull new data from DB after the event is over

2. Replace the Datathon Page with a CountDownTimer to build anticipation for the next Datathon

3. Replace Upcoming Event on the Main Page with the next event else remove the section

4. Export the Final Leaderboard Document and place it here

5. Ensure the users can access all the previous Final Leaderboards from the Past Leaderboard Page

6. Remove all data from the MongoDB Collection: `leaderboard`

7. Deploy the changes and `Lock Auto-Publishing`