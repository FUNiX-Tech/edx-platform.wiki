Giả sử domain hiện tại của lms là: https://test-xseries.funix.edu.vn.  

### 1. Tạo site
- Vào http://localhost:18000/admin/sites/site/.  
- Tạo site: domain name: `localhost:18000`, display name: `openedx1`. Lưu ý domain cần trùng với `LMS_BASE`.

---

### 2. Tạo site configuration

Vào http://localhost:18000/admin/site_configuration/siteconfiguration/, thêm site configuration cho `localhost:18000`, check `Enabled`, và json như sau (có thể thêm các config khác): 
```json
{
    "PORTAL_HOST": "https://staging-portal.funix.edu.vn"
}
```

---


### 3. Get config trong edx-platform
**Ví dụ code lấy config dựa vào LMS_BASE:**
```python
from openedx.core.djangoapps.site_configuration.models import SiteConfiguration
from django.contrib.sites.models import Site
from django.conf import settings

def get_site_config(domain, setting_name, default_value=None):
    try:
        site = Site.objects.filter(domain=domain).first()
        if site is None: 
            print('NOT FOUND SITE')
            return default_value
        site_config = SiteConfiguration.objects.filter(site=site).first()
        if site_config is None:
            print('NOT FOUND SITE CONFIG')
            return default_value

        return site_config.get_value(setting_name, default_value)
    except Exception as e:
        print(str(e))
        return None

LMS_BASE = settings.get('LMS_BASE') 
PORTAL_HOST = get_site_config(LMS_BASE, 'PORTAL_HOST') 
```

**Nguồn:** [Configuring Open edX Sites](https://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/configuration/sites/index.html)

