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

* `add[Core.Constituent][0][Core.Constituent.LastName]` = Last Name of New User (required)
* `add[Core.Constituent][0][Core.Constituent.FirstName]` = First Name of New User
* `add[Core.Constituent][0][Core.Constituent.MiddleName]` = Middle Name of New User
* `add[Core.User][0][Core.User.Username]` = Email address to use as username (required)

* `res[Core.Constituent.Address][0][Core.Constituent.Address.Thoroughfare]` = Residence Address: Street Address
* `res[Core.Constituent.Address][0][Core.Constituent.Address.Locality]` = Residence Address: City
* `res[Core.Constituent.Address][0][Core.Constituent.Address.AdministrativeArea]` = Residence Address: State
* `res[Core.Constituent.Address][0][Core.Constituent.Address.PostalCode]` = Residence Address: Zip Code

* `mail[Core.Constituent.Address][0][Core.Constituent.Address.Thoroughfare]` = Mailing Address: Street Address
* `mail[Core.Constituent.Address][0][Core.Constituent.Address.Locality]` = Mailing Address: City
* `mail[Core.Constituent.Address][0][Core.Constituent.Address.AdministrativeArea]` = Mailing Address: State
* `mail[Core.Constituent.Address][0][Core.Constituent.Address.PostalCode]` = Mailing Address: Zip Code

The # sign in the array can be incremented to represent multiple phone numbers being added.  Items start at 0.

* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Type]` = Phone Type (CEL, HOM, RES, WOR)
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Number]` = Phone Number
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Extension]` = Phone Extension
(Phone numbers should be unique to type for user.  A person's mobile phone number is their mobile phone number, not mobile and home.)

* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.Type]` = Phone Type (CEL, HOM, RES, WOR)
* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.EmailAddress]` = Email Address
(Email address should be unique across all users.)

## Getting Current User

`GET /api/v1/user/current`

`AUTHORIZATION User Token`