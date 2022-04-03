-------------------------------
Creating Google API Credentials
-------------------------------

At the time of this writing using Google API is free to a point when it started to charge you for using.

Create a project in Google Cloud Platform, for example MyStreamingApp.

Visit https://console.cloud.google.com/apis/dashboard to enable YouTube Data API v3 for your project.

Visit https://console.cloud.google.com/apis/credentials and create credential for OAuth 2.0 Client ID.

I think it's possible to fetch YouTube live chat messages using the API keys (public information).
If you used OAuth 2.0 Client ID, the OBS overlay will be running in the context of the user that authorized it (you will have access to private information).

The OAuth client type is **Web application**.

For Authorised JavaScript origins use "http://localhost:8282".

For Authorised redirect URIs use "http://localhost:8282/google/oauth_callback"

The values localhost and 8282 depends on your configuration in etc/runner.json.
Copy Client ID and Client secret to etc/runner.json.