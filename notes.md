1. Problem with forms in modals which are using `iframe`.
    - add `X_FRAME_OPTIONS = 'SAMEORIGIN'` to the settings

2. Now in order to use google analytics or yandex metrika you just need to specify respective settings:
    - `JET_MODULE_GOOGLE_ANALYTICS_CLIENT_SECRETS_FILE` for google analytics
    - `JET_MODULE_YANDEX_METRIKA_CLIENT_ID` and `JET_MODULE_YANDEX_METRIKA_CLIENT_SECRET` for yandex metrika

URLs will be included automatically.