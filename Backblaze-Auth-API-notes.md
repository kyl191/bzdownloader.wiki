# Login/Auth
Despite using `api.backblazeb2.com`, these are not in the list of [public B2 APIs](https://www.backblaze.com/b2/docs/b2_authorize_account.html).

## Phase 1 - Create Session
I'm guessing this is a Single Sign On check? It responds with a challenge type.

Request:
```
POST https://api.backblazeb2.com/b2api/v1/b2_create_session
Host:	api.backblazeb2.com
User-Agent:	backblaze_agent/8.0.1.567
Accept:	*/*
Content-Length:	168
Content-Type:	application/x-www-form-urlencoded

{
  "identity": { "identityType":"accountEmail", "email":"redacted@redacted.net"},
  "clientInfo": { "deviceName":"bzclient", "clientType":"com/backblaze/backup/win"}
}
```

Response:
```
{
    "apiUrl": "https://api001.backblazeb2.com",
    "asOf": "d20211223_m020029",
    "authToken": "5_001-<guid looking thing>_<timestamp?>_<more characters>",
    "challenge": {
        "challengeType": "password"
    },
    "clientToken": null,
    "credentialProblem": null,
    "idleTimeout": "d20211224_m140029",
    "info": {},
    "isAuthenticated": false,
    "scope": [],
    "sessionExpires": "d20211224_m140000"
}
```
## Phase 2 - Password challenge
This uses the apiUrl and authToken from create_session.

One weird thing is the authToken sent seems to have the trailing `=` switched to `:`. The server accepted the unmodified version though, so /shrug?

The server returned an authToken with a new ending, in my case with 2FA enabled I got a `totp` challenge response.

```
POST https://api001.backblazeb2.com/b2api/v1/b2_present_credentials <- apiUrl from last request!
Host:	api001.backblazeb2.com
User-Agent:	backblaze_agent/8.0.1.567
Accept:	*/*
Content-Length:	265
Content-Type:	application/x-www-form-urlencoded

{
  "credentials": { "credentialsType":"password", "password":"<actual password>"
             },
  "infoRequested": ["accountProfile"],
  "authToken": "<long blob>"
}
```

Response:
```
{
    "apiUrl": "https://api001.backblazeb2.com",
    "asOf": "d20211223_m020030",
    "authToken": "5_001-<long blob>",
    "challenge": {
        "challengeType": "totp",
        "smsFallbackAllowed": false
    },
    "clientToken": null,
    "credentialProblem": null,
    "idleTimeout": "d20211224_m140029",
    "info": {},
    "isAuthenticated": false,
    "scope": [],
    "sessionExpires": "d20211224_m140000"
}
```

## Phase 3 - TOTP/2FA challenge
Exactly the same endpoint as the password, just a different `credentialsType`. Annoying that the field name is specific to each challenge type.

Can tell that the challenges have ended because `challenge` is `null`.

It seems that the only reason it pulls accountProfile is to get at the `clusterNum` field.

Request:
```
POST https://api001.backblazeb2.com/b2api/v1/b2_present_credentials
Host:	api001.backblazeb2.com
User-Agent:	backblaze_agent/8.0.1.567
Accept:	*/*
Content-Length:	239
Content-Type:	application/x-www-form-urlencoded

{
  "credentials": { "credentialsType":"totp", "code":"<code>"},
  "infoRequested": ["accountProfile"],
  "authToken": "5_001-<long blob>"
}
```

Response:
```
{
    "apiUrl": "https://api001.backblazeb2.com",
    "asOf": "d20211223_m020039",
    "authToken": "5_001-<long blob>",
    "challenge": null,
    "clientToken": "ct_1_<long blob>",
    "credentialProblem": null,
    "idleTimeout": "d20211224_m140039",
    "info": {
        "accountProfile": {
            "accountId": "<internal account id>",
            "accountStanding": "B2_GOOD_STANDING",
            "authSetting": "totpSevenDays",
            "canUserReferFriends": true,
            "clusterNum": "001",
            "displayName": "",
            "email": "<email>",
            "emailReceipts": true,
            "emailVerified": true,
            "enabledServices": [
                "backup",
                "storage",
                "groups"
            ],
            "groupsApiEnabledAsOf": null,
            "infoType": "accountProfile",
            "isBackblazeCertifiedReseller": false,
            "isInB2Suspend": false,
            "language": "en_US",
            "memberOfGroupId": null,
            "phone": "<phone>",
            "phoneVerified": true
        }
    },
    "isAuthenticated": true,
    "scope": [
        {
            "scopeType": "signedIn"
        }
    ],
    "sessionExpires": "d20211224_m140000"
}
```
