The Operations Site is on the branch called `datathon-ops` and is used for the following services:

- Collecting Participant responses from Google Forms (Registrations)
- Verifying Participants at In-Person Events
- Participant Tracking (Stage of Application, Event Attendance)
- Access to QR Code Scanner for Volunteers

We will assume that you have already cloned the [Website](https://github.com/theDS3/Website/tree/admin-final/src) and switched to the `datathon-ops` branch

## MongoDB Atlas

1. Sign in to the DS3 Developers [MongoDB Atlas](https://account.mongodb.com/account/login), and check to see if the `azure-datathon` cluster is active, if it not activate it

2. Go to `Database Access` and generate a new password for user `netlify-datathon-admin` 

3. Save the `<PASSWORD>` to be used for Deployment

## In-Person Event Configurations

If the Datathon is expected to have In-Person Events, you must create a new commit with changes to the variable called `datathonServices`. This variable creates a mapping between a date and a list of service labels. The exact location of this variable can be found [here](https://github.com/theDS3/Website/blob/d587c4dc59b233be0f357b050e132837dfe7ed8b/src/db/models/participant.ts#L32-L35). For more details about how these objects generate services for the participant can be found [here](https://github.com/theDS3/Website/blob/d587c4dc59b233be0f357b050e132837dfe7ed8b/src/utils.ts#L54-L85).

## Environmental Variables

1. Create a `.env.staging` file inside the root folder of the `Website` repository

    ```bash
    touch .env.staging
    ```

2. Copy the below configuration for the `.env.staging`

   ```bash
   # Header Secret
   VALIDATION_SECRET=''
   NEXT_PUBLIC_VALIDATION_SECRET='insert-validation-secret'

   # MongoDB Congifurations
   MONGO_URI='mongodb+srv://netlify-datathon-admin:<PASSWORD>@azure-datathon.qzzfe1n.mongodb.net/?retryWrites=true&w=majority'
   MONGO_DB='prod'

   # Next-Auth Configurations
   NEXTAUTH_URL='https://datathon-ops.ds3utsc.com/'
   NEXTAUTH_SECRET=''
   ```

3. Generate `VALIDATION_SECRET` using the following command

    ```bash
    openssl rand -base64 32
    ```

4. Use the value provided to `VALIDATION_SECRET` as the value for `NEXT_PUBLIC_VALIDATION_SECRET`

5. Generate `NEXTAUTH_SECRET` using the following command

    ```bash
    openssl rand -base64 32
    ```

## Deploy Site

1. Log In to the Netlify using the `devDS3` GitHub Account

2. Click the `Add new site` Button

3. Click the `Import an existing project` option from the dropdown

4. Click the `Deploy with GitHub` button and authenticate

5. Use the dropdown above to select `theDS3` organization

6. Select the `Website` Repository

7. Change the `Branch to deploy` from `main` to `datathon-ops`

8. Scroll down and click the `Add environmental variables` and add the above list of key-value pairs

9. Add this environmental variable for Netlify only: `NEXT_FORCE_EDGE_IMAGES=true`

10. Once all the above environmental variables have been added, click `Deploy Website` and monitor the Deploy log for any issues

11. Once the site has been successfully deployed, go to the sidebar and click `Domain Management`

12. Click `Add Domain` Button

13. Update the site domain to `datathon-ops.ds3utsc.com` and then click `Add subdomain`

14. Visit [https://datathon-ops.ds3utsc.com/](https://datathon-ops.ds3utsc.com/) to see if the site is accessible.

## Testing Site

After deploying the site, some tests need to be done manually to see if the site is working as expected. We will do this by creating mock participants and volunteers and using them to log in and test the QR Code Scanner.

### Generate Data

To Mock Participants, run the following command with the query params filled:

```bash
curl --location
  --request POST 'http://localhost:3000/api/participant/seed?numOfParticipants=<INT>&startDate=<YYYY-MM-DD>&endDate=<YYYY-MM-DD>&dayStep=<INT>' \
  --header 'ds3-secret: <VALIDATION_SECRET>'
```

Please save the above data, since it will include QR Codes which will be used for both testing and teaching the volunteers how to use the site.

To Mock Volunteers, run the following command with the query params filled:

```bash
curl --location
  --request POST 'http://localhost:3000/api/volunteer/seed?numOfVolunteers=<INT>' \
  --header 'ds3-secret: <VALIDATION_SECRET>'
```

Save the above date, as it will contain mock logins to be used to test the Authentication and QR Code Scanner

For more information about how the data is generated check the respective files: [Participant](https://github.com/theDS3/Website/blob/admin-final/src/app/api/participant/seed/route.ts), [Volunteer](https://github.com/theDS3/Website/blob/admin-final/src/app/api/volunteer/seed/route.ts)


### Cases

1. Check if you can authenticate using one of the Mock Volunteer 

2. Check if the QR Code Scanner works by using one of the Mock Participants

3. Check if the Mock Participant can be Checked In

4. Check if the Mock Participant can have their service usage updated

5. Check if the Mock Volunteer

Once the above testing is complete, remove all mock volunteers from the Database and Create a list of images that can be used to train the volunteers







