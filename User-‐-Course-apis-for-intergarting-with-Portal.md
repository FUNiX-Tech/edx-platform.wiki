
## Create a user 
```http
### create a user 
POST http://localhost:18000/api/user/v1/account/registration/
Content-Type: application/x-www-form-urlencoded

name=asdsd
&username=username
&email=email
&password=password
&honor_code=True
&country=VN
```

## Update user password
```http
### update password of a user
POST http://localhost:18000/api/funix_portal/user/update_password
Content-Type: application/json

{
    "email": "email",
    "password": "password",
    "new_password": "new_password"
}
```
## Enroll/Unenroll multiple users in one or more coures

auto_enroll: When set to `true`, students will be enrolled as soon as they register.
email_students: When set to `true`, students will be sent email notifications upon enrollment.
action: "enroll" or "unenroll".
cohorts: Optional. If provided, the number of items in the list should be equal to the number of courses. first cohort coressponds with the first course and so on. The learners will be added to the corresponding cohort.

**Response Values**

If the supplied course data is valid and the enrollments were successful, an HTTP 200 "OK" response is returned.

The HTTP 200 response body contains a list of response data for each enrollment. 
If a cohorts list is provided, additional 'cohort' keys will be added to the 'before' and 'after' states.

    Returns an analog to this JSON structure: 
```json
{
        "action": "enroll",
        "auto_enroll": false,
        "results": [
            {
                "email": "testemail@test.org",
                "before": {
                    "enrollment": false,
                    "auto_enroll": false,
                    "user": true,
                    "allowed": false
                },
                "after": {
                    "enrollment": true,
                    "auto_enroll": false,
                    "user": true,
                    "allowed": false
                }
            }
        ]
    }
```

**Enroll**
```htpp
POST http://localhost:18000/api/bulk_enroll/v1/bulk_enroll
Content-Type: application/json

{
    "identifiers": "email1@example.com,email12@example.com",
    "courses":"course-v1:courseorganization1+coursenumber1+courserun1, course-v1:courseorganization2+coursenumber2+courserun2",
    "auto_enroll": true,
    "email_students": false,
    "action": "unenroll"
}
```


**Unenroll**
```http
POST http://localhost:18000/api/bulk_enroll/v1/bulk_enroll
Content-Type: application/json

{
    "identifiers": "email1@example.com,email12@example.com",
    "courses":"course-v1:courseorganization1+coursenumber1+courserun1, course-v1:courseorganization2+coursenumber2+courserun2",
    "auto_enroll": true,
    "email_students": false,
    "action": "enroll"
}
```


## Example resposnes: 

### Enrolled successfully
```json
{
  "auto_enroll": true,
  "email_students": false,
  "action": "enroll",
  "courses": {
    "course-v1:courseorganization1+coursenumber1+courserun1": {
      "action": "enroll",
      "results": [
        {
          "identifier": "ntav0005@example.com",
          "before": {
            "user": true,
            "enrollment": false,
            "allowed": false,
            "auto_enroll": false
          },
          "after": {
            "user": true,
            "enrollment": true,
            "allowed": false,
            "auto_enroll": false
          }
        },
        {
          "identifier": "ntav0006@example.com",
          "before": {
            "user": true,
            "enrollment": false,
            "allowed": false,
            "auto_enroll": false
          },
          "after": {
            "user": true,
            "enrollment": true,
            "allowed": false,
            "auto_enroll": false
          }
        }
      ],
      "auto_enroll": true
    }
  }
}
```

### Unenrolled successfully
```json
{
  "auto_enroll": true,
  "email_students": false,
  "action": "unenroll",
  "courses": {
    "course-v1:courseorganization1+coursenumber1+courserun1": {
      "action": "unenroll",
      "results": [
        {
          "identifier": "ntav0005@example.com",
          "before": {
            "user": true,
            "enrollment": true,
            "allowed": false,
            "auto_enroll": false
          },
          "after": {
            "user": true,
            "enrollment": false,
            "allowed": false,
            "auto_enroll": false
          }
        },
        {
          "identifier": "ntav0006@example.com",
          "before": {
            "user": true,
            "enrollment": true,
            "allowed": false,
            "auto_enroll": false
          },
          "after": {
            "user": true,
            "enrollment": false,
            "allowed": false,
            "auto_enroll": false
          }
        }
      ],
      "auto_enroll": true
    }
  }
}
```

### Course not found
```json
{
  "detail": "Not found."
}
```


### Invalid identifiers
```json
{
  "auto_enroll": true,
  "email_students": false,
  "action": "enroll",
  "courses": {
    "course-v1:courseorganization1+coursenumber1+courserun1": {
      "action": "enroll",
      "results": [
        {
          "identifier": "xs", // email sai ở đây
          "invalidIdentifier": true
        },
        {
          "identifier": "ntav0006bbb@example.com",
          "before": {
            "user": false,
            "enrollment": false,
            "allowed": true,
            "auto_enroll": true
          },
          "after": {
            "user": false,
            "enrollment": false,
            "allowed": true,
            "auto_enroll": true
          }
        }
      ],
      "auto_enroll": true
    }
  }
}
```

### Missing fields
```json
{
  "identifiers": ["This field is required."],
  "courses": ["This field is required."]
}
```

---

## Update user password

success: 200
invalid field: 400
internal server error: 500

```json
{
  "message": "Tên lỗi",
  "errors": {
    "field1": ["tên lỗi"],
    "field2": ["tên lỗi"]
  }
}
```

```json
{
  "message": "Invalid new password",
  "errors": {
    "new_password": [
      "This password is too short. It must contain at least 2 characters."
    ]
  }
}
```

```json
{
  "message": "Internal Server Error"
}
```

```json
{
  "message": "Updated new password"
}
```