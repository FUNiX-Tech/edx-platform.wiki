# 1. Cài đặt (dành cho dev)
Set `STUDENT_FILEUPLOAD_MAX_SIZE` nếu muốn cho phép học viên upload file lớn hơn 4MB. 

Thêm `PORTAL_HOST` vào Site Configuration. Đọc thêm về Site Configuration tại [ĐÂY](https://github.com/FUNiX-Tech/edx-platform/wiki/Site-Configurations). Ví dụ: PORTAL_HOST: http://localhost:8069.

Nếu sử dụng S3 để lưu các project, cần thêm các config sau: 

**Ở devstack**
Thêm vào `/edx/etc/lms.yml` and `/edx/etc/studio.yml` ở container (make lms-shell, make studio-shell).

```yml
ASSIGNMENTXBLOCK_STORAGE: s3 
AWS_S3_REGION_NAME: your_value
AWS_S3_ACCESS_KEY_ID: your_value
AWS_S3_SECRET_ACCESS_KEY: your_value
AWS_S3_BUCKET_NAME: your_value
```

**Ở tutor**
Thêm plugin: 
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
ASSIGNMENTXBLOCK_STORAGE: s3
"""
    ),
    (
        "cms-env",
        """
AWS_S3_REGION_NAME: your_value
AWS_S3_ACCESS_KEY_ID: your_value
AWS_S3_SECRET_ACCESS_KEY: your_value
AWS_S3_BUCKET_NAME: your_value
ASSIGNMENTXBLOCK_STORAGE: s3
"""
    )
])
```
# Tạo Project ở Studio
## 1. Config
Vào course cần tạo > Settings (ở Header) > Advanced Settings. Tại `Advanced Module List` thêm `assingmentxblock` vào. Sau đó click `Save changes` ở dưới cùng. Ví dụ: 
```json
[
    "assignmentxblock"
]
```
sẽ có trường hợp đã có sẵn các config khác, sẽ trông như thế này: 
```json
[
    "assignmentxblock",
    "labxblock",
    "xblock-drag-and-drop-v2"
]
```

## 2. Tạo thêm 1 Assignment Type là `assignment` ở `Settings` (ở Header) > `Grading`.
## 3. Tạo Subsection đại diện cho 1 learning project. Click hình Gear ở Subsection. Một Modal sẽ hiện lên, chọn Grade as `assignment`.
![image](https://github.com/FUNiX-Tech/edx-platform/assets/126379833/cf77aabd-5f2d-4b3e-97ef-155ae734bf35)
## 4. Tạo Learning Project Component
Một Project cần tạo 2 Learning Project Components: 
- 1 component ở Unit gần cuối, dùng để nộp bài. 
- 1 component ở Unit cuối cùng, dùng để hiển thị kết quả. 

**Tạo component nộp bài**
- Ở Unit gần cuối > New Component > Advanced > Learning Project XBlock. Click `Edit`, sửa các mục sau: 
   - Is Result Unit: bỏ check (field này có nghĩa component có phải là component dùng để display kết quả không).
   - Max File Size (MB): tối đa 4MB. Để upload được file lớn hơn cần dev set `STUDENT_FILEUPLOAD_MAX_SIZE`.
   - Allowed File Types: loại file được cho phép upload, cách nhau bởi dấu phẩy. vd: `zip,pdf,png`
   - Score: điểm cho Project này nếu pass.
   - Instruction: chức năng dự phòng. Bỏ qua.
- Click Save. 

**Tạo component hiển thị kết quả**
- Ở Unit cuối, làm tương tự. Không cần settings (vì mặc định sẽ là `Is Result Unit`, và các settings khác sẽ không có tác dụng với component này).

=> Publish.





