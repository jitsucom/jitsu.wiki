**EventNative** schema mapping configuration for applying Segment like DB schema:

```    
data_layout:
      mapping:
        - "/src_payload/name -> /name"
        - "/src_payload/obj/context/page/title -> /title"
        - "/src_payload/obj/context/page/url -> /url"
        - "/src_payload/obj/userId -> /user_id"
        - "/src_payload/obj/anonymousId -> /anonymous_id"
        - "/src_payload/obj/context/library/version -> /context_library_version"
        - "/src_payload/obj/context/page/referrer -> /context_page_referrer"
        - "/src_payload/obj/context/page/url -> /context_page_url"
        - "/src_payload/obj/context/page/userAgent -> /context_user_agent"
        - "/src_payload/obj/context/page/referrer -> /referrer"
        - "/src_payload/obj/context/page/search -> /context_page_search"
        - "/src_payload/obj/timestamp -> (timestamp) /timestamp"
        - "/source_ip -> /context_ip"
        - "/src_payload/obj/context/library/name -> /context_library_name"
        - "/src_payload/obj/messageId -> /id"
        - "/src_payload/obj/sentAt -> (timestamp) /sent_at"
        - "/src_payload/obj/context/locale -> /context_locale"
        - "/src_payload/obj/context/page/path -> /context_page_path"
        - "/src_payload/obj/context/page/title -> /context_page_title"
        - "/src_payload/obj/traits/name -> /name"
        - "/src_payload/obj/traits/email -> /email"
```