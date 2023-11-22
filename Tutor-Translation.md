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