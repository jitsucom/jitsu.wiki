**EventNative** schema mapping configuration for applying Segment like DB schema:

```    
data_layout:
  mappings:
    keep_unmapped: true #Use true if you would like to have Segment like DB schema + all other fields. Use false for having only Segment data.
    fields:
      - src: /src_payload/name
        dst: /name
      - src: /src_payload/obj/context/page/title
        dst: /title
      - src: /src_payload/obj/context/page/url
        dst: /url
      - src: /src_payload/obj/userId
        dst: /user_id
      - src: /src_payload/obj/anonymousId
        dst: /anonymous_id
      - src: /src_payload/obj/context/library/version
        dst: /context_library_version
      - src: /src_payload/obj/context/page/referrer
        dst: /context_page_referrer
      - src: /src_payload/obj/context/page/url
        dst: /context_page_url
      - src: /src_payload/obj/context/page/userAgent
        dst: /context_user_agent
      - src: /src_payload/obj/context/page/referrer
        dst: /referrer
      - src: /src_payload/obj/context/page/search
        dst: /context_page_search
      - src: /src_payload/obj/timestamp
        dst: /timestamp
        type: timestamp
      - src: /source_ip
        dst: /context_ip
      - src: /src_payload/obj/context/library/name
        dst: /context_library_name
      - src: /src_payload/obj/messageId
        dst: /id
      - src: /src_payload/obj/sentAt
        dst: /sent_at
        type: timestamp
      - src: /src_payload/obj/context/locale
        dst: /context_locale
      - src: /src_payload/obj/context/page/path
        dst: /context_page_path
      - src: /src_payload/obj/context/page/title
        dst: /context_page_title
      - src: /src_payload/obj/traits/name
        dst: /name
      - src: /src_payload/obj/traits/email
        dst: /email
```