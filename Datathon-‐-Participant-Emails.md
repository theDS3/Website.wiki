# Acceptance Email

The Acceptance Email will be sent out to participants who have met the criteria of the Datathon, it will include the following information

- **RSVP Form Link**
- **Datathon Timeline**: Will inform the participant about how the Datathon will be conducted and highlight important information like whether an event is in-person/ virtual
- **Location**: Where will the in-person events be held and when to arrive there by and what you may need to bring
- **Team Declaration**: The Academics Team must be able to know how many teams there are going to be, thus a link to a **Team Declaration Form** needs to be added with clear warnings about when it should be filled by
- **Communications**: Related to reaching out to use and/or the Discord Server
- **Next Steps**: General Information of what to expect.

[Here](https://github.com/theDS3/Website/files/14553241/Acceptance.Email.-.Datathon.2024.pdf) is an example Acceptance Email that was used for Datathon 2024.

# Hacker Package Email

The Hacker Package Email will be sent out to participants once submissions have closed, it will include the following information

- **DS3Id**: This is the special QR Code we generate for each participant. This will be provided to the user as an Attachment called `DS3Id.jpeg`
- **Kick-off Day**: Details about information about when the Datathon will begin
- **Datathon Starter Pack** and/or **Hacker Checklist**: General List of items for participants to look into like the Rule Book, Schedules, Team Declaration Form and Discord Server Link

[Here](https://github.com/theDS3/Website/files/14553245/Hacker.Package.-.Datathon.2024.pdf) is an example Hacker Package Email that was used for Datathon 2024.


# Edit Emails

We make use of [react-email](https://react.email/docs/introduction), to create the personalized emails sent to each participant. To make changes to the already existing templates follow the instructions below.

## Folder Structure

```
Datathon-Emails/
├── components
│   └── common.tsx
├── emails
│   ├── hacker-package.tsx
│   └── participant-acceptance.tsx
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── readme.md
└── static
    └── datathon.png
```

## Steps

1. Create a new folder called `Datathon-Emails`

   ```bash
   mkdir Datathon-Emails
   ```

2. Install `react-email` and related packages

   ```bash
   pnpm add react-email @react-email/components -E
   ```

3. Update the `package.json` with these scripts

   ```json
   "scripts": {
     "dev": "email dev",
     "export": "email export"
   }
   ```

4. Create a new folder called `emails` and move `acceptance.tsx`, `hacker-package.tsx` from `Website/src/components/Emails/`

5. Create a new folder called `components` and move `common.tsx` from `Website/src/components/Emails/`

6. Create a new folder called static and move the Email Banner Image

7. Create a new file called `pnpm-workspace.yaml`

   ```yaml
    packages:
     - '.react-email/**'
   ```
8. Run `pnpm dev` to start a local server to see changes made to the templates

For more details, check out the official docs for [manual setup](https://react.email/docs/getting-started/manual-setup)

# Email Sending

To send official emails to participants, we will make use of the `thedatasciencecube@gmail.com` email address. We will also require an [App-Specific Password](https://myaccount.google.com/apppasswords) to send emails using the above address. There also needs to be a new Email Banner Image for the Datathon.

## Environmental Variables

The below environment variables are to be used when sending emails to participants

```bash
GMAIL_USER='thedatasciencecube@gmail.com'
GMAIL_PASSWORD='<app-specific-password>'
EMAIL_BANNER_IMAGE_URL='https://github.com/theDS3/Website/blob/main/src/public/Datathon/email-banner.png?raw=true'
```

## Deploy

To send emails to participants with either Acceptance or Hacker Packages, follow the below steps

1. Clone the `Website` repository and select the `operations` branch

2. Configure the above environment variables and Banner Images

3. Update the Templates for `acceptance.tsx` and `hacker-package.tsx`

4. Generate a batch of emails to send

5. Create a Local Server

6. Run the following command with the batch of emails

    ```bash
     curl --location 'http://localhost:3000/api/participant/emails/{acceptance|hacker-package}' \
       --header 'Content-Type: application/json' \
       --data-raw '{"emails": ["<EMAIL_1>", "<EMAIL_2>", ..., "<EMAIL_N>"] }'
    ```
