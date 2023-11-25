# Tutor deployment
---

## Set tutor env
```shell
export TUTOR_ROOT=TUTOR_ROOT_DIR
export TUTOR_PLUGINS_ROOT=TUTOR_PLUGINS_DIR
```
---

## config.yml

```yml
CMS_HOST: studio.DOMAIN
CMS_OAUTH2_SECRET: SECRET
CONTACT_EMAIL: EMAIL
EDX_PLATFORM_REPOSITORY: GIT_edx-platform
EDX_PLATFORM_VERSION: BRANCH
ENABLE_HTTPS: true
ID: ID
JWT_RSA_PRIVATE_KEY: VERY_LONG_KEY
LANGUAGE_CODE: vi
LMS_HOST: DOMAIN
MFE_AUTHN_MFE_APP:
  name: authn
  port: 1999
  repository: GIT_frontend-app-authn
  version: BRANCH
MFE_DISCUSSIONS_MFE_APP:
  name: discussions
  port: 2002
  repository: GIT_frontend-app-discussions
  version: BRANCH
MFE_LEARNING_MFE_APP:
  name: learning
  port: 2000
  repository: GIT_frontend-app-learning.git
  version: BRANCH
MONGODB_DATABASE: DB
MYSQL_ROOT_PASSWORD: PASSWORD
MYSQL_ROOT_USERNAME: USERNAME
NOTES_MYSQL_PASSWORD: PASSWORD
NOTES_OAUTH2_SECRET: SECRET
NOTES_SECRET_KEY: SECRET
OPENEDX_EXTRA_PIP_REQUIREMENTS:
  - git+GIT_assignmentxblock.git
OPENEDX_MYSQL_DATABASE: DB
OPENEDX_MYSQL_PASSWORD: PASSWORD
OPENEDX_SECRET_KEY: SECRET
PLATFORM_NAME: PLATFORM_NAME
PLUGINS:
  - assignmentxblock
  - forum
  - mfe
  - myplugin
  - notes
PLUGIN_INDEXES:
  - https://overhang.io/tutor/main
RUN_REDIS: true
SMTP_HOST: smtp.sendgrid.net
SMTP_PASSWORD: SMTP_PASSWORD
SMTP_PORT: 587
SMTP_USERNAME: SMTP_USERNAME
```

---

## Plugins

### Cors plugin

```python
from tutor import hooks

hooks.Filters.ENV_PATCHES.add_item(
    (
        "openedx-lms-production-settings",
        "CORS_ORIGIN_ALLOW_ALL = True",

    )
)

hooks.Filters.ENV_PATCHES.add_item(
    (
        "openedx-cms-production-settings",
        "CORS_ORIGIN_ALLOW_ALL = True",

    )
)

```

### enable bulk enroll plugin
```python
from tutor import hooks

hooks.Filters.ENV_PATCHES.add_item(
    (
        "openedx-cms-common-settings",
        "FEATURES['ENABLE_BULK_ENROLLMENT_VIEW'] = True"
    )
)

hooks.Filters.ENV_PATCHES.add_item(
    (
        "openedx-lms-common-settings",
        "FEATURES['ENABLE_BULK_ENROLLMENT_VIEW'] = True",
    )
)
```

### assignmentxblock plugin

https://github.com/uuuuv/assignmentxblock/blob/main/README.md

```python
from tutor import hooks

hooks.Filters.ENV_PATCHES.add_items([
    (
        "lms-env",
        """
AWS_S3_REGION_NAME: your_value
AWS_S3_ACCESS_KEY_ID: your_value
AWS_S3_SECRET_ACCESS_KEY: your_value
AWS_S3_BUCKET_NAME: your_value
PORTAL_SUBMIT_URL: your_value
PORTAL_GET_SUBMISSION_URL: your_value
ASSIGNMENTXBLOCK_STORAGE: your_value
LMS_HOST: your_value
"""
    ),
    (
        "cms-env",
        """
AWS_S3_REGION_NAME: your_value
AWS_S3_ACCESS_KEY_ID: your_value
AWS_S3_SECRET_ACCESS_KEY: your_value
AWS_S3_BUCKET_NAME: your_value
PORTAL_SUBMIT_URL: your_value
PORTAL_GET_SUBMISSION_URL: your_value
ASSIGNMENTXBLOCK_STORAGE: your_value
LMS_HOST: your_value
"""
    )
])

```

---

## Translation

Copy django.po, djangojs.po file to $(tutor config printroot)/env/build/openedx/locale/language_code/LC_MESSAGES.

Commands just for convenient:

```shell
cd $(tutor config printroot)/env/build/openedx
mkdir -p locale/en/LC_MESSAGES locale/vi/LC_MESSAGES
touch locale/en/LC_MESSAGES/django.po locale/vi/LC_MESSAGES/django.po
```

Then rebuild:

```shell
tutor images build openedx
```

django.po vi

```po
msgid ""
msgstr ""
"Content-Type: text/plain; charset=UTF-8"

msgid "Dates"
msgstr "Kế hoạch học tập"

msgid "Date"
msgstr "Kế hoạch học tập"

msgid "Course"
msgstr "Khoá học"

msgid "Progress"
msgstr "Tiến độ"

msgid "Assessment Submission"
msgstr "Hướng dẫn nộp bài"

msgid "Help"
msgstr "Số tay SV"

msgid "About"
msgstr "About"

msgid "View a specific learner's dates"
msgstr "Xem ngày học của học viên cụ thể"

msgid "View Dates Page"
msgstr "Xem kế hoạch học tập"
```

django.po en

```po
msgid ""
msgstr ""
"Content-Type: text/plain; charset=UTF-8"

msgid "Dates"
msgstr "Dates & Progress"

msgid "Date"
msgstr "Dates & Progress"
```

---

## Create staff user

```shell
tutor local do createuser --staff --superuser yourusername user@email.com
```
