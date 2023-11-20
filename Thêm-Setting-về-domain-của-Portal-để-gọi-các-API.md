Giả sử domain hiện tại của lms là: https://test-xseries.funix.edu.vn.  

### 1. Tạo site
- Vào https://test-xseries.funix.edu.vn/admin/sites/site/.  
- Tạo site: domain name: `https://test-xseries.funix.edu.vn`, display name: `openedx1`.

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
        return site_config.get_value("portal_domain")
    except Exception as e:
        print(str(e))
        return None

portal_domain = get_config('openedx1', 'portal_domain')
```

**Nguồn:** [Configuring Open edX Sites](https://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/configuration/sites/index.html)