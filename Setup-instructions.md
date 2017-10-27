This project can be edited from script.google.com either by importing all the files of the project (using Google Drive REST API or manually) or by copying the shared [script](https://script.google.com/d/1HQyfaugLxrGlcz0m1i3njFE1d6qLSIT9zlGIfMWl90nSYstX6PytdqOs/edit?usp=sharing).

Please note that this project requires [OAuth2 library](https://github.com/googlesamples/apps-script-oauth2) developed by Google.

You need to edit the script so as to make it point to your Jorani instance. Please change these variables:

 * __CLIENT_ID__ OAuth2 client's id created into in your Jorani instance.
 * __CLIENT_SECRET__ OAuth2 client's password created into in your Jorani instance.
 * __BASE_URL__ Location of your Jorani instance, e.g. 'https://demo.jorani.org/'.

You need to edit the manifest of the script (*appsscript.json*) by changing the content of:

 * __openLinkUrlPrefixes__ with the location of your Jorani instance, e.g. 'https://demo.jorani.org/'.
 * __urlFetchWhitelist__ with the location of the Jorani API, e.g. 'https://demo.jorani.org/api'.

Deployment instructions:

 1. Deploy this script in your organization and note the {SCRIPT ID}.
    Don't forget to editing variables and the manifest file.
 2. Create an OAuth2 client in your Jorani instance
    redirect url must include {SCRIPT ID} as in:
    https://script.google.com/macros/d/{SCRIPT ID}/usercallback
 3. Report CLIENT_ID and CLIENT_SECRET in the beginning of script.
 4. Report BASE_URL of your Jorani instance.
 5. Each user must add this addon from their GMail settings.
    they can use the {Deployment ID} that you communicate to them.
    Deployment ID and Script ID are two different things!
 
Authorizations:

 a. GMail will ask a lot of permission (User storage, fetch external
    API, read the content of the current email, etc.).
 b. Then user will be prompted its Jorani login and passowrd the first
    time. 


