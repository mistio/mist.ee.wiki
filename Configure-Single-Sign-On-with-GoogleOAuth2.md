1. Open the Google Cloud Console and select the target project.
2. Go to the section `APIs & Services` -> `Credentials`
3. Click on `Create credentials` -> `OAuth client ID`
4. Select `Web application` in the `Appication type` field
5. Enter a name for your app credential (e.g. `HQ1MistCreds`)
6. Enter the URI of your Mist.io EE portal in the `Authorized JavaScript origins` e.g. `https://mist.mydomain.com`
7. In the `Authorized redirect URIs` field, enter the URI of your Mist.io EE portal followed by `/social_auth/complete/google-oauth2` e.g. `https://mist.mydomain.com/social_auth/complete/google-oauth2`
8. Save and get the generated `Client ID` and `Client secret` tokens
9. Open the configuration settings file of your Mist.io EE portal at `./config/settings.py`
10. Set SOCIAL_AUTH_GOOGLE_OAUTH2_KEY & SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET using the respective values retrieved by Google Cloud. Also make sure that CORE_URI is correctly configured e.g.
```
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY='xxxxxxxx-xxxxxx.apps.googleusercontent.com'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET='xxxxxxxxxx-xxxx'
CORE_URI='https://mist.mydomain.com'
```
11. Set ALLOW_SIGNUP_GOOGLE and ALLOW_SIGNIN_GOOGLE as True. You can optionally disable other auth methods e.g.
```
ALLOW_SIGNUP_EMAIL = False
ALLOW_SIGNUP_GOOGLE = True
ALLOW_SIGNUP_GITHUB = False
ALLOW_SIGNIN_EMAIL = True
ALLOW_SIGNIN_GOOGLE = True
ALLOW_SIGNIN_GITHUB = False
```
12. Restart Mist.io for the changes to take effect `docker-compose restart all`