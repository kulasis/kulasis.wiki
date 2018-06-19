_Version: 1.0.0_

This is loosely based on OAuth2.  Application ID and Secret configured within Kula.  Kula is expecting the request to originate from a specific hostname and IP (use the returned unauthorized response to help troubleshoot).

### Contents
* [Connecting with Kula from Web Application](#connecting-with-kula-from-web-application)
* [Authenticating User](#authenticating-user)
* [Testing a fully authenticated user](#testing-a-fully-authenticated-user)
* [Getting Lookup Table Values](#getting-lookup-table)
* [Getting School List](#getting-school-list)
* [Getting School Term List](#getting-school-term-list)
* [Getting User](#getting-user)
* [Create User](#create-user)
* [Getting Current User](#getting-current-user)
* [Getting Current User Children](#getting-current-user-children)
* [Adding Child to Current User](#adding-child-to-current-user)
* [Updating Current User](#updating-current-user)
* [Getting Student's/Dependent's Information](#getting-studentsdependents-information)
* [Updating Dependent's Information](#updating-dependents-information)
* [Updating Dependent's Enrollment Information](#updating-dependents-enrollment-information)
* [Add Emergency Contact for Student](#add-emergency-contact-for-student)
* [Edit Emergency Contact for Student](#edit-emergency-contact-for-student)
* [Delete Emergency Contact for Student](#delete-emergency-contact-for-student)
* [Get Agreements](#get-agreements)
* [Submit Agreements](#submit-agreements)
* [Getting Course List](#getting-course-list)
* [Getting Course Offering](#getting-course-offering)
* [Adding Class](#adding-class)
* [Deleting Class](#deleting-class)
* [Class List](#class-list)
* [Class List for Specific Organization and Term](#class-list-for-specific-organization-and-term)
* [Pending Classes List (Cart Contents)](#pending-classes-list-cart-contents)
* [Process Payment](#process-payment)
* [Billing Statement](#billing-statement)
* [Get Student Enrollments](#get-student-enrollments)
* [Get Student Grades](#get-student-grades)


***


## Connecting with Kula from Web Application

`POST /api/v1/application/authenticate`

`Body: app_id={APP_ID}&app_secret={APP_SECRET}`

`Return: Application token`

All subsequent requests to have the following header for pages requiring an app token:
`AUTHORIZATION Bearer {APPLICATION TOKEN}`

#### Response
A successful response will return with an HTTP status code of 200 with the appropriate token.

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:35:01 GMT
Server: Apache/2.4.18 (Ubuntu)
Cache-Control: no-cache, private
Content-Length: 42
Connection: close
Content-Type: application/json

{"token":"<valid-application-token>"}
```

If you have invalid Kula API keys, the response will come back as an Unauthorized (401) call. In the `WWW-Authenicate` property you will see the reason for the failure.

```
HTTP/1.1 401 Unauthorized
Date: Sat, 16 Sep 2017 22:46:49 GMT
Server: Apache/2.4.18 (Ubuntu)
Cache-Control: no-cache, private
WWW-Authenticate: Invalid API Key, Host, and IP combination. IP: x.x.x.x Host: yourhost.example.com
Content-Length: 0
Connection: close
Content-Type: text/html; charset=UTF-8
```

## Authenticating User

`POST /api/v1/user/authenticate`

`Body: username={USERNAME}&password={PASSWORD}`

`Return: User token`

All subsequent requests to have the following header for API requiring a user token:
`AUTHORIZATION Bearer {USER TOKEN}`

#### Response
If you make the call successfully, you will see an HTTP 200.

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:35:04 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
Content-Length: 66
Connection: close
Content-Type: application/json

{"user_id":"1234","token":"<valid-user-token>"}
```

If you have an issue with the application token or information in your request (such as header values, etc.) you will receive a Unauthorized (401). Description on the failure is denoted in the `WWW-Authenticate` property.

```
HTTP/1.1 401 Unauthorized
Date: Sat, 16 Sep 2017 22:48:36 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
WWW-Authenticate: Invalid API Key, Host, and IP combination. IP: x.x.x.x Host: yourhost.example.com
Content-Length: 0
Connection: close
Content-Type: text/html; charset=UTF-8
```

## Testing a fully authenticated user

`GET /api/v1/user/authenticate/test`

`AUTHORIZATION User Token`

#### Response
Assuming you have correctly received a valid user token, hitting this endpoint will return an HTTP 200.

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:50:31 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
Content-Length: 17
Connection: close
Content-Type: application/json

{"status":"yay!"}
```

If you have an incorrect user token (or it has expired) you will receive a Unauthorized (401). This is denoted in the `WWW-Authenticate` property.

```
HTTP/1.1 401 Unauthorized
Date: Sat, 16 Sep 2017 22:51:18 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
WWW-Authenticate: Invalid User.
Content-Length: 0
Connection: close
Content-Type: text/html; charset=UTF-8
```

## Getting Lookup Table

`GET /api/v1/lookup/{lookup_table}`

`AUTHORIZATION Application Token`

Lookup tables:
Gender: Constituent.Gender
Identified Gender: Constituent.IdentifiedGender

#### Response
With a valid application token your response will be returned in a HTTP 200.

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:52:45 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
Content-Length: 209
Connection: close
Content-Type: application/json

```

## Getting School List

`GET /api/v1/schools`

`AUTHORIZATION Application Token`

#### Response
With a valid application token your response will be returned in a HTTP 200.

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:52:45 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
Content-Length: 209
Connection: close
Content-Type: application/json

[{"id":"1","name":"Example School","abbreviation":"ORG-ES"},{"id":"2","name":"High School","abbreviation":"ORG-HS"},{"id":"3","name":"Middle School","abbreviation":"ORG-MS"}]
```

Invalid application token or other failures will be denoted with a unsuccessful HTTP status code with the appropriate description of the error documented in the `WWW-Authenticate` property.

## Getting School Term List

`GET /api/v1/school/{school_abbreviation}/terms`

`AUTHORIZATION Application Token`

#### Response
A successful response should include a 200 HTTP status code. The array returned in to the response will include `n` number of term values for the school included in Kula.

```
HTTP/1.1 200 OK
Date: Wed, 19 Apr 2017 02:46:32 GMT
Server: Apache
Vary: Authorization
Cache-Control: no-cache
Content-Length: 6276
Connection: close
Content-Type: application/json

[
{"id":"1","name":"Summer 2000","abbreviation":"SU-00","start_date":"2000-06-13","end_date":"2000-08-22"},{"id":"2","name":"Fall 2000","abbreviation":"FA-00","start_date":"2000-09-19","end_date":"2000-12-01"},
...
]
```

An invalid school abbreviation will return with a 200, but the array will be empty.

An invalid application token will return with an unauthorized (401) and the `WWW-Authenticate` property with include the necessary description of the failure.

## Getting User

`GET /api/v1/user/{user_id}`

`AUTHORIZATION Application Token`

## Create User

`POST /api/v1/user`

`AUTHORIZATION Application Token`

* `add[Core.Constituent][0][Core.Constituent.LastName]` = Last Name of New User (required)
* `add[Core.Constituent][0][Core.Constituent.FirstName]` = First Name of New User
* `add[Core.Constituent][0][Core.Constituent.MiddleName]` = Middle Name of New User
* `add[Core.Constituent][0][Core.Constituent.Gender]` = Gender New User (Lookup: Constituent.Gender)
* `add[Core.Constituent][0][Core.Constituent.IdentifiedGender]` = Identified Gender New User (Lookup: Constituent.IdentifiedGender)
* `add[Core.User][0][Core.User.Username]` = Email address to use as username (required)

The # sign in the array can be incremented to represent multiple items being passed (flattens what would have been a JSON array).  Items start at 0.

* `add[Core.Constituent.Address][#][Core.Constituent.Address.Type]` = Address Type (R, M)
* `add[Core.Constituent.Address][#][Core.Constituent.Address.Thoroughfare]` = Street Address
* `add[Core.Constituent.Address][#][Core.Constituent.Address.Locality]` = City
* `add[Core.Constituent.Address][#][Core.Constituent.Address.AdministrativeArea]` = State Abbreviation
* `add[Core.Constituent.Address][#][Core.Constituent.Address.PostalCode]` = Zip Code

* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Type]` = Phone Type (CEL, HOM, RES, WOR)
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Number]` = Phone Number
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Extension]` = Phone Extension
(Phone numbers should be unique to type for user.  A person's mobile phone number is their mobile phone number, not mobile and home.)

* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.Type]` = Email Address Type (PER, WRK)  (SCH for OCAC address)
* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.EmailAddress]` = Email Address
(Email address should be unique across all users.)

## Getting Current User

Endpoint: `GET /api/v1/user/current`
Authorization: User Token

## Getting Current User Children

Endpoint: `GET /api/v1/user/current/children`
Authorization: User Token

#### Response
A successful response will be an HTTP 200 status code. And should look similar to:

```
HTTP/1.1 200 OK
Date: Sat, 16 Sep 2017 22:35:18 GMT
Server: Apache/2.4.18 (Ubuntu)
Vary: Authorization
Cache-Control: no-cache, private
Content-Length: 101
Connection: close
Content-Type: application/json

[{"CONSTITUENT_ID":"1234","LAST_NAME":"Smith","FIRST_NAME":"John","PERMANENT_NUMBER":"09876"}]
```

## Adding Child to Current User

`POST /api/v1/user/current/children/add`

`AUTHORIZATION User Token`

* `add[Core.Constituent][0][Core.Constituent.LastName]` = Last Name of New User (required)
* `add[Core.Constituent][0][Core.Constituent.FirstName]` = First Name of New User
* `add[Core.Constituent][0][Core.Constituent.MiddleName]` = Middle Name of New User
* `add[Core.Constituent.Relationship][0][Core.Constituent.Relationship.Relationship]` = Relationship to logged in user (01 = Mother; 02 = Father; 03 = Step-Mother; 04 = Step-Father; 05 = Foster Mother; 06 = Foster Father; 07 = Guardian)

## Updating Current User

Endpoint: `PUT/PATCH /api/v1/user/current`
Authorization: User token

Kula will only update the logged in user.

* `edit[Core.Constituent][0][Core.Constituent.LastName]` = Last Name of New User (required)
* `edit[Core.Constituent][0][Core.Constituent.FirstName]` = First Name of New User
* `edit[Core.Constituent][0][Core.Constituent.MiddleName]` = Middle Name of New User
* `edit[Core.Constituent][0][Core.Constituent.Gender]` = Gender New User (Lookup: Constituent.Gender)
* `edit[Core.Constituent][0][Core.Constituent.IdentifiedGender]` = Identified Gender New User (Lookup: Constituent.IdentifiedGender)
* `edit[Core.User][0][Core.User.Username]` = Email address to use as username (required)

The # sign in the array can be incremented to represent multiple items being passed (flattens what would have been a JSON array).  Items start at 0.

* `add[Core.Constituent.Address][#][Core.Constituent.Address.Type]` = Address Type (R, M)
* `add[Core.Constituent.Address][#][Core.Constituent.Address.Thoroughfare]` = Street Address
* `add[Core.Constituent.Address][#][Core.Constituent.Address.Locality]` = City
* `add[Core.Constituent.Address][#][Core.Constituent.Address.AdministrativeArea]` = State Abbreviation
* `add[Core.Constituent.Address][#][Core.Constituent.Address.PostalCode]` = Zip Code

* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Type]` = Phone Type (CEL, HOM, RES, WOR)
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Number]` = Phone Number
* `add[Core.Constituent.Phone][#][Core.Constituent.Phone.Extension]` = Phone Extension
(Phone numbers should be unique to type for user.  A person's mobile phone number is their mobile phone number, not mobile and home.)

* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.Type]` = Email Address Type (PER, WRK)  (SCH for OCAC address)
* `add[Core.Constituent.EmailAddress][#][Core.Constituent.EmailAddress.EmailAddress]` = Email Address
(Email address should be unique across all users.)

#### Response
A successful response should return an HTTP 200.

```
HTTP/1.1 200 OK
Date: Sun, 27 Nov 2016 22:29:33 GMT
Server: Apache
Vary: Authorization
Cache-Control: no-cache
Content-Length: 10
Connection: close
Content-Type: application/json

"Updated."
```

## Getting Student's/Dependent's Information

`GET /api/v1/student/{student_id}`

This endpoint returns all student attributes that are not term-qualified.

`GET /api/v1/student/{student_id}/enrollment/{org}/{term}`

This endpoint returns all student attributes in the endpoint above as well term-qualified student enrollment attributes.  This endpoint includes emergency contacts/drivers and agreements.

## Updating Dependent's Information

`PUT/PATCH /api/v1/student/{student_id}`

`AUTHORIZATION User Token`

(same attributes as Updating Current User call)
* `edit[Core.Constituent][0][Core.Constituent.BirthDate]` = Birth Date
* `edit[Core.Constituent][0][Core.Constituent.PreferredName]` = Student's Preferred First Name
* `edit[Core.Constituent][0][Core.Constituent.Gender]` = Student's Gender (Lookup: Constituent.Gender)
* `edit[Core.Constituent][0][Core.Constituent.IdentifiedGender]` = Identified Gender New User (Lookup: Constituent.IdentifiedGender)
* `edit[HEd.Student][0][HEd.Student.MedicalFoodAllergies]` = Food Allergies
* `edit[HEd.Student][0][HEd.Student.MedicalAllergies]` = Allergies
* `edit[HEd.Student][0][HEd.Student.MedicalLimitations]` = Limitations
* `edit[HEd.Student][0][HEd.Student.MedicalMedications]` = Medications
* `edit[HEd.Student][0][HEd.Student.MedicalBehavioral]` = Behavioral
* `edit[HEd.Student][0][HEd.Student.MedicalMentalEmotionalSocialHealth]` = Mental, Emotional and Social Health
* `edit[HEd.Student][0][HEd.Student.GroupWith]` = Request To Group with Camper
* `edit[HEd.Student][0][HEd.Student.Comments]` = Comments
* `edit[HEd.Student][0][HEd.Student.School]` = School
* `edit[HEd.Student][0][HEd.Student.ShirtSize]` = T-Shirt Size (Lookup: HEd.Student.ShirtSize)
* `edit[HEd.Student][0][HEd.Student.Grade]` = Grade (Lookup: HEd.Student.Enrollment.Grade) (Grade to be copied to HEd.Student.Status.Grade upon creation of StudentStatus record.)
* `edit[HEd.Student][0][HEd.Student.MedicalInsurance]` = Insurance Y/N
* `edit[HEd.Student][0][HEd.Student.MedicalPhysician]` = Physician's Name

## Updating Dependent's Enrollment Information

`PUT/PATCH /api/v1/student/{student_id}/enrollment/{org}/{term}`

`AUTHORIZATION User Token`

* `edit[HEd.Student.Status][0][HEd.Student.Status.Grade]` = Grade

## Add Emergency Contact for Student

`POST /api/v1/student/{student_id}/emergency_contact`

* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Sort]` = Sort
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Name]` = Name
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Relationship]` = Relationship
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Phone]` = Phone
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Email]` = Email
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.EmergencyContact]` = EmergencyContact
* `add[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.AuthorizedDriver]` = AuthorizedDriver

## Edit Emergency Contact for Student

`PUT/PATCH /api/v1/student/{student_id}/emergency_contact/{emergency_contact_id}`

* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Sort]` = Sort
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Name]` = Name
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Relationship]` = Relationship
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Phone]` = Phone
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.Email]` = Email
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.EmergencyContact]` = EmergencyContact
* `edit[HEd.Student.EmergencyContact][0][HEd.Student.EmergencyContact.AuthorizedDriver]` = AuthorizedDriver

## Delete Emergency Contact for Student

`DELETE /api/v1/student/{student_id}/emergency_contact/{emergency_contact_id}`

## Get Agreements

`GET /api/v1/user/current/agreements/pending`

#### Response

```
[
  {
    'STUDENT_ID':'000000',
    'ORGANIZATION_ABBREVIATION':'OCAC-CP-AA',
    'TERM_ABBREVIATION':'FA-17',
    'FORM_ID':1,
    'FORM_TEXT':'Text to agree to.',
    'OPTIONAL':0 (not optional),
    'FORM_NAME':'Agreement Name',
    'AGREE':0 (user did not agree to it),
    'COMPLETED':0 (user did not complete agreement),
    'COMPLETED_TIMESTAMP':'2017-01-01 00:00:00'
  }
]
```

## Submit Agreements

`POST /api/v1/student/{student_id}/enrollment/{org}/{term}/agreements/{form_id}`

* `add[HEd.Student.Form][0][HEd.Student.Form.Agree]` = Agree (0 = no, 1 = yes)
* `add[HEd.Student.Form][0][HEd.Student.Form.CompletedIP]` = IP address of client

## Getting Course List

`GET /api/v1/{org}/{term}/course`

`GET /api/v1/{org}/{term}/courses`

`AUTHORIZATION Application Token`

## Getting Course Offering

`GET /api/v1/{org}/{term}/course/{section_id}`

`AUTHORIZATION Application Token`

## Adding Class

This endpoint adds a class to a user's 

`POST /api/v1/student/{student_id}/classes/add/{section_id}`

`AUTHORIZATION User Token`

#### Request
POST Body

```
discount_id={discount_id from array}&discount_proof={Info to Validate Discount}&marketing_referrer={Lookup: HEd.Schedule.MarketingReferrer}&marketing_referrer_other={Entered marketing referrer}

```

#### Response
If you successfully add the course to the student, you will receive an HTTP success (200).

```
HTTP/1.1 200 OK
Date: Mon, 28 Nov 2016 03:29:41 GMT
Server: Apache
Vary: Authorization
Cache-Control: no-cache
Content-Length: 7
Connection: close
Content-Type: application/json

"32855"
```

## Deleting Class

This endpoint removes the associated student from the class (section id).

`DELETE /api/v1/student/{student_id}/classes/{class_id}`

`AUTHORIZATION User Token`

If you successfully remove a class from the student, you will receive a successful HTTP response (200).

#### Response

```
HTTP/1.1 200 OK
Date: Mon, 28 Nov 2016 04:13:36 GMT
Server: Apache
Vary: Authorization
Cache-Control: no-cache
Content-Length: 4
Connection: close
Content-Type: application/json

null
```

## Class List

This returns a list of all future classes for the user. This is regardless of the organization or term.

`GET /api/v1/student/{student_id}/classes`

`AUTHORIZATION User Token`

## Class List for Specific Organization and Term

`GET /api/v1/student/{student_id}/classes/{org}/{term}`

`AUTHORIZATION User Token`

## Pending Classes List (Cart Contents)

`GET /api/v1/student/current/classes/pending`

`AUTHORIZATION User Token`

Returns nested array with top level as class list.  The inner array for each class lists the charges associated with that class.

Note: It only shows classes that have a start date that is >= today.

## Process Payment

`POST /api/v1/user/current/payment/process`

`AUTHORIZATION User Token`

add[Core.Billing.Payment][0][Core.Billing.Payment.PaymentMethod] = CREDIT, DEBIT OR CHK

CREDIT or DEBIT then requires the below parameters to be sent.

Virtual Merchant parameters:
* cc_number
* cc_exp_date
* cc_cvv
* cc_first_name
* cc_last_name
* cc_address
* cc_address2
* cc_city
* cc_zip_code
* cc_phone

## Billing Statement

`GET /api/v1/user/current/billing/statement/{org}`

## Get Student Enrollments
`GET /api/v1/student/{student_id}/enrollments`

## Get Student Grades
`GET /api/v1/student/{student_id}/grades/{org}/{term}`