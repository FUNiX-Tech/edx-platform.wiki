Giả sử domain hiện tại của lms là: https://test-xseries.funix.edu.vn.  

### 1. Tạo site
- Vào http://localhost:18000/admin/sites/site/.  
- Tạo site: domain name: `http://localhost:18000`, display name: `openedx1`.

---

### 2. Tạo site configuration

Vào http://localhost:18000/admin/site_configuration/siteconfiguration/, thêm site configuration cho `https://test-xseries.funix.edu.vn`, check `Enabled`, và json như sau (có thể thêm các config khác): 
```json
{
    "portal_domain": "https://staging-portal.funix.edu.vn"
}
```

---


### 3. Get config trong edx-platform
Ví dụ 1 đoạn code lấy config:

```python
from openedx.core.djangoapps.site_configuration.models import SiteConfiguration
from django.contrib.sites.models import Site

def get_config(site_name, setting_name):
    try:
        site = Site.objects.get(name=site_name)
        site_config = SiteConfiguration.objects.get(site=site)
        return site_config.get_value(setting_name)
    except Exception as e:
        print(str(e))
        return None

portal_domain = get_config('openedx1', 'portal_domain')
```

**Nguồn:** [Configuring Open edX Sites](https://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/configuration/sites/index.html)

---
## Ví dụ khác
Tạo site với domain = LMS_BASE, tên hiển thị tùy ý > tạo site config, enable.
**Code lấy config dựa vào LMS_BASE:**
```python
from openedx.core.djangoapps.site_configuration.models import SiteConfiguration
from django.contrib.sites.models import Site
from django.conf import settings

def get_site_config(domain, setting_name):
    try:
        site = Site.objects.get(domain=domain)
        site_config = SiteConfiguration.objects.get(site=site)
        return site_config.get_value(setting_name)
    except Exception as e:
        print(str(e))
        return None
    
LMS_BASE = settings.get('LMS_BASE') 
PORTAL_HOST = get_site_config(LMS_BASE, 'PORTAL_HOST') 
```