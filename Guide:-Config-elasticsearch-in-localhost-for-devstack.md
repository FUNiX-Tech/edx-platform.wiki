1. Navigate to edx-platform/lms/envs/devstack.py, at line 169, change "ELASTIC_SEARCH_CONFIG" config to below:

```python
ELASTIC_SEARCH_CONFIG = [
    {
       'use_ssl': False,
       'host': 'edx.devstack.elasticsearch710', # Changed from 13.214.22.48
       'port': 9200 # Changed from 9201
    }
]
```

2. Navigate to edx-platform/cms/envs/devstack.py, at line 145, change "ELASTIC_SEARCH_CONFIG" config to below:

```python
ELASTIC_SEARCH_CONFIG = [
    {
       'use_ssl': False,
       'host': 'edx.devstack.elasticsearch710', # Changed from 13.214.22.48
       'port': 9200 # Changed from 9201
    }
]
```