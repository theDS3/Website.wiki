The Operations Site is on the branch called `datathon-ops` and is used for the following services:

- Collecting Participant responses from Google Forms (Registrations)
- Verifying Participants at In-Person Events
- Participant Tracking (Stage of Application, Event Attendance)
- Access to QR Code Scanner for Volunteers

We will assume that you have already cloned the [Website](https://github.com/theDS3/Website/tree/admin-final/src) and switched to the `datathon-ops` branch

# Setup

## MongoDB Atlas

1. Sign in to the DS3 Developers [MongoDB Atlas](https://account.mongodb.com/account/login), and check to see if the `azure-datathon` cluster is active, if it not activate it

2. Go to `Database Access` and generate a new password for user `netlify-datathon-admin` 

3. Save the `<PASSWORD>` to be used for Deployment


## In-Person Event Configurations

If the Datathon is expected to have In-Person Events, you must create a new commit with changes to the variable called `datathonServices`. This variable creates a mapping between a date and a list of service labels. The exact location of this variable can be found [here](https://github.com/theDS3/Website/blob/d587c4dc59b233be0f357b050e132837dfe7ed8b/src/db/models/participant.ts#L32-L35). For more details about how these objects generate services for the participant can be found [here](https://github.com/theDS3/Website/blob/d587c4dc59b233be0f357b050e132837dfe7ed8b/src/utils.ts#L54-L85).

## Environmental Variables

1. Create a `.env.staging` file inside the root folder of `Website` repository

    ```bash
    touch .env.staging
    ```

2. Copy the below configuration for the `.env.staging`

   ```bash
   # Header Secret
   VALIDATION_SECRET='openssl rand -base64 32'
   NEXT_PUBLIC_VALIDATION_SECRET='insert-validation-secret'

   # MongoDB Congifurations
   MONGO_URI='mongodb+srv://netlify-datathon-admin:<PASSWORD>@azure-datathon.qzzfe1n.mongodb.net/?retryWrites=true&w=majority'
   MONGO_DB='prod'

   # Next-Auth Configurations
   NEXTAUTH_URL='https://datathon-ops.ds3utsc.com/'
   NEXTAUTH_SECRET='openssl rand -base64 32'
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

2. Click the `Deploy with GitHub` button and authenticate

3. Use the dropdown above to select `theDS3` organization

4. Select the `Website` Repository

5. Change the `Branch to deploy` from `main` to `datathon-ops`

6. Scroll down and click the `Add environmental variables` and add the above list of key-value pairs

7. Add this environmental variable for Netlify only: `NEXT_FORCE_EDGE_IMAGES=true`

8. Once all the above environmental variables have been added, click `Deploy Website` and monitor the Deploy log for any issues

9. Once the site has been successfully deployed, go to the side bar and click `Domain Management`

10 Click `Add Domain` Button

11. Update the site domain to `datathon-ops.ds3utsc.com` and then click `Add subdomain`

12. Visit [https://datathon-ops.ds3utsc.com/](https://datathon-ops.ds3utsc.com/) to see if the site is accessible.

## Testing Site

After deploying the site, there needs to be some tests done manually to see if the site is working as expected

### Mock Date

We will need to load the Database with fake participants and volunteers. This can be done using the 2 POST requests found at `\{participant|volunteer}\seed`.

To Mock Participants, run the following command with the query params filled:

```bash
curl --location
  --request POST 'http://localhost:3000/api/participant/seed?numOfParticipants=10&startDate=<START_DATE>&endDate=<END_DATE>&dayStep=1' \
  --header 'ds3-secret: <VALIDATION_SECRET>'
```

To Mock Volunteers, run the following command with the query params filled:

```bash
curl --location
  --request POST 'http://localhost:3000/api/volunteer/seed?numOfVolunteers=5' \
  --header 'ds3-secret: <VALIDATION_SECRET>'
```

For more information about how the data is generated check the respective files: [Participant](https://github.com/theDS3/Website/blob/admin-final/src/app/api/participant/seed/route.ts), [Volunteer](https://github.com/theDS3/Website/blob/admin-final/src/app/api/volunteer/seed/route.ts)


