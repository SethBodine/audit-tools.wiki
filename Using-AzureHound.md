## Updates
AzureHound is updated at docker image start-up

## Prepare the environment
```
cd /opt/AzureHound/                 # Execution path
```
### Grab AAD Auth Token
1. Open PowerShell
```
pwsh
```
2. Execute the following code
```
$body = @{
    "client_id" =     "1950a258-227b-4e31-a9cf-717495945fc2"
    "resource" =      "https://graph.microsoft.com"
}
$UserAgent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/103.0.0.0 Safari/537.36"
$Headers=@{}
$Headers["User-Agent"] = $UserAgent
$authResponse = Invoke-RestMethod `
    -UseBasicParsing `
    -Method Post `
    -Uri "https://login.microsoftonline.com/common/oauth2/devicecode?api-version=1.0" `
    -Headers $Headers `
    -Body $body
$authResponse
```
3. Navigate to [Microsaoft Device Login](https://microsoft.com/devicelogin) and Authenticate the session
4. Execute the following code
```
$body=@{
    "client_id" =  "1950a258-227b-4e31-a9cf-717495945fc2"
    "grant_type" = "urn:ietf:params:oauth:grant-type:device_code"
    "code" =       $authResponse.device_code
}
$Tokens = Invoke-RestMethod `
    -UseBasicParsing `
    -Method Post `
    -Uri "https://login.microsoftonline.com/Common/oauth2/token?api-version=1.0" `
    -Headers $Headers `
    -Body $body
$Tokens
```
5. Locate the refresh_token in the output, it should start with something similar to "0.ARwA6Wg…" and set the following variable to contain it
```
export REFRESHTOKEN="0.ARwA6Wg…"
```
6. Export Data
```
azurehound -r ${REFRESHTOKEN} list --tenant "[Tenant Name].onmicrosoft.com" -o output.json
```
## Additional Information
- [Github Repo](https://github.com/BloodHoundAD/AzureHound)