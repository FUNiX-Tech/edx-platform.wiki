Ở branch feature/user_course_api

```python
from django.views.decorators.csrf import csrf_exempt

def check_missing_fields(fields, data):
    errors = {}
    for field in fields: 
        if data.get(field) is None: 
            errors[field] = ["This field is required"]
    return errors

class CreateUserAPIView(APIView):
    """
    **Use Case**
        Create a single user.

    **Example Request**

        POST http://localhost:18000/api/funix_portal/user/create_user
        Content-Type: application/json

        {
            "full_name": "",
            "username": "ntav0010",
            "email": "ntav0009@@@example.com",
            "password": "Anhvu123456!"
        }

    **Example Response**
        {
            "message": "success/error message",
            if message is Validation Error, extra field:
            "errors": [ 
                [ "email", ["A properly formatted e-mail is required"] ],
                [ "name", ["Your legal name must be a minimum of one character long"] ]
            ]
        }

    """

    authentication_classes = []
    # permission_classes = (IsStaff,)
    # throttle_classes = (EnrollmentUserThrottle,)

    @method_decorator(csrf_exempt)
    def post(self, request):  # lint-amnesty, pylint: disable=missing-function-docstring
        data = request.data

        username = data.get('username')
        email = data.get('email')
        password = data.get('password')
        name = data.get('name')

        missing_fields = check_missing_fields(["username", "email", "password", "name"], data)
        if missing_fields: 
            return Response(data={
                "message": "Missing fields",
                "errors": missing_fields
            }, status=status.HTTP_400_BAD_REQUEST)

        try:
            user = User.objects.get(email=email)
            return Response(data={
                "message": f"User with email '{email}' already exists",
                "errors": {"email": [ f"User with email '{email}' already exists" ]}
            }, status=status.HTTP_400_BAD_REQUEST)
        except User.DoesNotExist:
            pass
        except Exception as e: 
            logging.error(str(e))
            return Response(data={
                "message": "Internal Server Error", 
            }, status=status.HTTP_500_INTERNAL_SERVER_ERROR)

        try:
            user = User.objects.get(username=username)
            return Response(data={
                "message": f"User with username '{username}' already exists",
                "errors": {"username": [ f"User with username '{username}' already exists" ]}
            }, status=status.HTTP_400_BAD_REQUEST)
        except User.DoesNotExist: 
            pass
        except Exception as e: 
            logging.error(str(e))
            return Response(data={
                "message": "Internal Server Error", 
            }, status=status.HTTP_500_INTERNAL_SERVER_ERROR)

        form = AccountCreationForm(
            data={
                'username': username,
                'email': email,
                'password': password,
                'name': name,
            },
            tos_required=False
        )

        try:
            user, profile, reg = do_create_account(form)
            user.is_active = True
            user.save()

            return Response(data={
                "message":  "Created user",
            }, status=status.HTTP_200_OK)
        except ValidationError as e:
            logging.error(str(e))
            # shape of ValidationError: [ "field_name": ["error message"]]
            errors = {}
            for field_error in e:
                errors[field_error[0]] = field_error[1]
            response_dict.update({"errors": e})
            return Response(data={"message": "Vaidlation Error", "errors": errors}, status=status.HTTP_400_BAD_REQUEST)
        except Exception as e:
            logging.error(str(e))
            return Response(data={
                "message": "Internal Server Error", 
            }, status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```

Thêm api này vào lms/djangoapp/funix_portal_api/views.py. Nhớ import các lib liên quan. 
Ở lms/urls.py thêm url tương ứng => done

## request for rest client
```http
###
POST https://test-xseries.funix.edu.vn/api/funix_portal/user/create_user
Content-Type: application/json

{
    "name": "ddd",
    "username": "test0001",
    "email": "test0001@example.com",
    "password": "Anhvu123456!"
}
```

```http
### unenroll
POST https://test-xseries.funix.edu.vn/api/bulk_enroll/v1/bulk_enroll
Content-Type: application/json

{
    "identifiers":  "test0001@example.com",
    "courses":"course-v1:courseorganization1+coursenumber1+courserun1",
    "auto_enroll": true,
    "email_students": false,
    "action": "unenroll"
}

### enroll
POST https://test-xseries.funix.edu.vn/api/bulk_enroll/v1/bulk_enroll
Content-Type: application/json

{
    "identifiers":  "test0001@example.com",
    "courses":"course-v1:e+funx_01+2023_1",
    "auto_enroll": true,
    "email_students": false,
    "action": "enroll"
}
```


