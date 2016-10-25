This is loosely based on OAuth2.  Application ID and Secret configured within Kula.  Kula is expecting the request to originate from a specific hostname and IP (use the returned unauthorized response to help troubleshoot).

## Connecting with Kula from Web Application

`POST /api/v1/application/authenticate`

`Body: app_id={APP_ID}&app_secret={APP_SECRET}`

`Return: Application token`

All subsequent requests to have the following header for pages requiring an app token:
`AUTHORIZATION Bearer {APPLICATION TOKEN}`

## Authenticating User

`POST /api/v1/user/authenticate`

`Body: username={USERNAME}&password={PASSWORD}`

`Return: User token`

All subsequent requests to have the following header for API requiring a user token:
`AUTHORIZATION Bearer {USER TOKEN}`

## Testing a fully authenticated user

`GET /api/v1/user/authenticate/test`

`AUTHORIZATION User Token`

`Return: Yay!`

## Getting School List

`GET /api/v1/schools`

`AUTHORIZATION Application Token`

## Getting School Term List

`GET /api/v1/school/{school_abbreviation}/terms`

`AUTHORIZATION Application Token`

## Getting User

`GET /api/v1/user/{user_id}`

`AUTHORIZATION Application Token`

## Create User

`POST /api/v1/user`

`AUTHORIZATION Application Token`

* add[Core.Constituent][new][Core.Constituent.LastName] = Last Name of New User
* add[Core.Constituent][new][Core.Constituent.FirstName] = First Name of New User
* add[Core.User][new][Core.User.Username] = Email address to use as username

## Getting Current User

`GET /api/v1/user/current`

`AUTHORIZATION User Token`