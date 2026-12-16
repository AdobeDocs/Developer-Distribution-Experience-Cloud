---
keywords:
  - Experience Cloud
  - Marketplace
  - Exchange
  - Distribution
  - Extensibility
  - DXP
  - Digital Experience Partner Program
  - app builder apps
  - software integrations
  - analytics
  - experience manager
  - campaign
  - Developer Console
  - Adobe Commerce
  - Workfront
title: Getting Started
description: This is the getting started page
---

# App Builder app

The following screenshots explain the creation and submission of an App Builder listing and version for Adobe review.

Looking for help building your App Builder app? See the [App Builder Public Distribution](https://developer.adobe.com/app-builder/docs/guides/distribution/public) page for more details.

![sample image alt text](../../images/Your_Listings_card_view.png)

## Creating a Listing

A new listing can be created from the home page or the “Your listings” page. Clicking on ‘Create a new listing’ lands the developer on the modal overlay where they must choose the type of listing they want to create.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_1.png)

Some types of listings have prerequisites that developers need to fulfil before they can create the listing. For example, in order to create an App Builder application or a software integration listing, a developer either needs to belong to an Enterprise organization because they have purchased Experience Cloud products or they will need to first register for the [Digital Experience Partner Program](https://partners.adobe.com/digitalexperience/).

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_2.png)

Once the listing type has been chosen, another modal will ask the developer to choose the project they want to be associated with the listing. The developer can either choose an existing project or create a listing in a new project.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_3.png)

Upon successful creation of the listing, the developer will be routed to the "Listing Overview" page. This page provides a high-level overview of the listing, such as its status, listing type, last modified date, and next steps.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_4.png)

The developer can navigate to the “Listing details” page to add listing-level metadata details that help users discover their listing in the marketplace once it’s published.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_5.png)

This is the landing page to create a submission. Note the following items for App Builder listings:

1.	The navigation panel on the left confirms that this is the Listing Details screen.
2.	The requestor's role and organization name are listed in the upper right-hand corner. If any profile details need to be edited, click the "Edit Public Profile" tab.
3.	The menu at the top of the screen indicates the listing status, the platform, the last modified date, and the APP ID.
The listing details for the app are ready to be added now.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_6.png)

## Listing Details

Submit the App Builder new listing metadata in multiple tabs: General, Media, Categories, and Payment. All mandatory fields are marked with an asterisk.  

Listing details and a new version must be submitted together for the first listing. After publishing, the developer can submit an update to the listing details or a new version independently from each other.

New Submission - Once the app has been built, tested, and packaged (using App Builder in the Adobe Developer Distribution portal), create the listing for the marketplace. Executing the command "Distribute" will take you the Developer Console to create a listing for the app.

The General tab has the application’s public name, a short description (subtitle), a long description, URL for documentation, support information (email and URL), URL for Privacy policy, and URL for Terms of Service. Be sure to save a draft if you navigate away from the page.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_5.png)

The Media tab requires three different icon sizes for each integration. To describe the integration, up to ten screenshots and up to ten video links can be used. A caption can be added for each image and video.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_6.png)

The Categories tab has categories (such as Country and Industry) and custom tags that developers can add. These categories and tags help marketplace customers discover and filter/sort App Builder apps published on the marketplace.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_7.png)

The “Marketplaces” checkbox lets the developers choose if they want to publish their application on the Commerce Marketplace, along with the Exchange Marketplace. When choosing to publish on the Commerce Marketplace, additional categories need to be completed.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_7.png)

The Payment tab is used to configure the purchase options for a listing. App Builder supports four payment models: Free, Perpetual, Subscription, and Additional purchase required.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_8.png)

## Version Details

App Builder requires a package to be uploaded and validated before the developer can submit the listing for Adobe’s review. The developer will see the option to ‘Add new version’ in the left navigation bar. Clicking on ‘Add new version’ creates a new version and takes the developer to the “Version Details” page.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_9.png)

Once the app has been built, tested, and packaged (using App Builder in the Adobe Developer Distribution portal), the package can be uploaded by dragging and dropping the package on the “Version Details” tag or by clicking “Select a file”. Upon successful upload of a file, validations are performed to confirm that all the details of the package are in the required format, and the files are the right size and type. A security check also scans the package for malware and known vulnerabilities.

The developer can keep adding more information related to the version (such as optional products that their app supports and release notes) while the scans are performed. The “Package download” checkbox lets developers opt to allow users to download the package once they have acquired it from the marketplace.

![Screenshot of the Version Details page while validations are running on the uploaded package](../../images/AppBuilder_Submission_15.png)

Security Check

Every uploaded package is scanned for malware and known vulnerabilities. The result appears in the “Security check” field on the version details page. The scan usually takes under 2 minutes, depending on the size of your package. The developer can keep adding more information related to the version (such as optional products that their app supports and release notes) while the scans are performed, but they can't submit until the scan finishes.

The check ends in one of the following results.

- Passed

No issues were found. You can continue.

![Security check: passed](../../images/passed.png)

- Passed with warning

The scan found issues that aren't critical. Click “Security Check Report (PDF)” to download the file and review the flagged issues. Adobe recommends fixing these issues before you submit, but you can submit the package without fixing them as well.

![Security check: passed with warning](../../images/passed%20with%20warning.png)

- Failed

The scan found a critical issue. Click “Security Check Report (PDF)” to download the file and review the flagged issues, then do one of the following:

    - Fix the issue and re-upload a corrected package.
    - If you believe the issue can't be fixed or was flagged incorrectly, explain why in the required “Reason for flagged issues” field below the report (20 to 1000 characters). Your explanation is shared with the Adobe reviewer as part of the submission. The reviewer will read it and may ask for more clarification or reject the submission.

You can't submit while this field is empty. Critical issues must be resolved or explained before Adobe approves the submission.

![Security check: failed](../../images/failed.png)

<InlineAlert variant="info" slots="header, text1" />

Note

Providing a reason does not guarantee approval. Your package could still be rejected if it does not meet Adobe’s security standards.

When all the mandatory listing and version level details have been added, and the version package has passed the scans, the Preview and submit button will be enabled. Clicking the button will open the submission modal. The modal also gives the developer the option to preview the listing or view their public profile.

For an initial listing, the developer can't choose what they are submitting as a new listing and its first version are always submitted together. The developer must provide a note to Adobe reviewers, mark the checkbox for Adobe brand guidelines, and acknowledge that submitting for review will permanently delete any test deployment environments, in order for the Submit listing button to be enabled.

“Delay publishing” allows the developer to choose whether they want to publish the app immediately on approval by Adobe, or at a later date.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_10.png)

Upon successful submission of the listing, the developer is taken to the “Listing Overview” page, where a success message confirms the submission. The status of the listing changes from draft to “In review."

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_11.png)

## Test Deploy

Before submitting an app for Adobe's review, developers can use 'Test Deploy' to try the acquisition, deployment, and un-deployment experience of their application on Adobe Exchange.

The 'Test Deploy' button on the Version Details page stays disabled until an application package has been uploaded and a draft version has been saved.

![Disabled Test Deploy button with a tooltip](../../images/AppBuilder_Submission_16.png)

Once the package is uploaded and the draft version is saved, the 'Test Deploy' button is enabled. A 'New: Test Deploy' tooltip introduces the feature the first time this happens.

![New Test Deploy tooltip with validations passed](../../images/AppBuilder_Submission_17.png)

Clicking 'Test Deploy' opens a modal letting the developer know they are leaving Developer Distribution to manage their test deployment on Adobe Exchange.

![Manage your deployment on Adobe Exchange confirmation modal](../../images/AppBuilder_Submission_18.png)

Clicking 'Continue' takes the developer to the Application details page for their app on Adobe Exchange, under Manage → App Builder applications. The app does not need to be acquired or approved first, and 'Distribution' shows 'Test' instead of 'Public'.

![Exchange page showing the application approved for test deployment](../../images/AppBuilder_Submission_19.png)

To deploy and start using the app, the developer needs to add an environment. Clicking 'Add environment' opens a modal to name it.

<InlineAlert variant="info" slots="header, text1" />

Environment limit

A single App ID can have up to 10 environments per organization, combining test and production environments.

![List of test environments with Deployed and Draft statuses](../../images/AppBuilder_Submission_20.png)

Clicking an environment's card opens its details page, where the developer can deploy it.

![Environment details page with a Deploy button](../../images/AppBuilder_Submission_21.png)

On the 'Configuration' tab, the developer can set the custom configurations and product profiles for the environment before deploying. These configurations come from the application's package and vary by app. Clicking 'Deploy' shows a toast letting them know deployment is underway and may take a few minutes.

![Configuration tab while the application is deploying](../../images/AppBuilder_Submission_22.png)

On successful deployment, the environment's status changes to 'Deployed', and the option to 'Undeploy' becomes available.

![Deployed environment with the Undeploy option](../../images/AppBuilder_Submission_23.png)

'Application description' and 'Publisher email' on the Application details page only show if the developer filled in 'Description' and 'Support email' on the Listing details page.

After the developer clicks 'Test Deploy' once, the button is relabeled 'Manage Deploy'. It works the same way, opening the same modal to take the developer back to the Exchange Manage page.

## Reviewing A Submission

When an application has been submitted for review, an Adobe administrator will review the application details. If all the information is complete and the requirements are met, the reviewer will approve the submission. The status of the submission will show a green ‘Approved’ or ‘Published’, depending on what the developer chose as the publishing time preference.

The developer is notified by email when the listing is submitted, and when it has been approved and published on the marketplace.

An existing listing can be patched by adding a second or subsequent version. In such cases, the version-level metadata from the earlier version is copied over to the new draft version for the developer to update as they see fit.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_12.png)

Listing details can be edited on a published listing. Metadata edits are highlighted by a yellow outline. The status has an edit suffix.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_Submission_13.png)

Edits can be submitted for review and will take effect immediately upon approval. Note the edit suffix on the submission modal and the fact that “Delayed publishing” is disabled for metadata changes to a published listing.

![Screenshot of the home page with links to three plugins](../../images/AppBuilder_submission_14.png)
