**EventNative** schema mapping configuration for applying Segment like DB schema to events that are captured from Segment pixel calls:

```    
server:
  ...

destinations:
  destination_to_write_segment_data:
    type: ...
    ...
    data_layout:
      table_name_template: ...
      mappings:
        keep_unmapped: true #Use true if you would like to have Segment like DB schema + all other fields. Use false for having only Segment data.
        fields:
          - src: /src_payload/name
            dst: /name
            action: move
          - src: /src_payload/obj/context/page/title
            dst: /title
            action: move
          - src: /src_payload/obj/context/page/url
            dst: /url
            action: move
          - src: /src_payload/obj/userId
            dst: /user_id
            action: move
          - src: /src_payload/obj/anonymousId
            dst: /anonymous_id
            action: move
          - src: /src_payload/obj/context/library/version
            dst: /context_library_version
            action: move
          - src: /src_payload/obj/context/page/referrer
            dst: /context_page_referrer
            action: move
          - src: /src_payload/obj/context/page/url
            dst: /context_page_url
            action: move
          - src: /src_payload/obj/context/page/userAgent
            dst: /context_user_agent
            action: move
          - src: /src_payload/obj/context/page/referrer
            dst: /referrer
            action: move
          - src: /src_payload/obj/context/page/search
            dst: /context_page_search
            action: move
          - src: /src_payload/obj/timestamp
            dst: /timestamp
            action: move
            type: timestamp
          - src: /source_ip
            dst: /context_ip
            action: move
          - src: /src_payload/obj/context/library/name
            dst: /context_library_name
            action: move
          - src: /src_payload/obj/messageId
            dst: /id
            action: move
          - src: /src_payload/obj/sentAt
            dst: /sent_at
            action: move
            type: timestamp
          - src: /src_payload/obj/context/locale
            dst: /context_locale
            action: move
          - src: /src_payload/obj/context/page/path
            dst: /context_page_path
            action: move
          - src: /src_payload/obj/context/page/title
            dst: /context_page_title
            action: move
          - src: /src_payload/obj/traits/name
            dst: /name
            action: move
          - src: /src_payload/obj/traits/email
            dst: /email
            action: move
```