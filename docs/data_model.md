Table: orders
columns:
- order_id
- customer_id
- store_id
- order_date
- order_status
- payment_status
- currency
- region

Business columns and ingestion metadata

Metadata column	    Purpose
_ingested_at	    When the record entered the warehouse
_batch_id	        Identifies the ingestion batch
_source_system	    Identifies the originating system
_source_region	    Identifies the source region
_source_updated_at	When the source record was last updated
_record_hash	    Optional fingerprint to help detect changes


Table: order_items
columns:
- order_item_id
- order_id
- product_id
- quantity
- unit_price
- discount_amount
- line_total


Table: customers
columns:
- customer_id
- first_name
- last_name
- email
- phone
- city
- state
- country
- region
- customer_segment
- updated_at


Table: products
columns:
- product_id
- product_name
- category
- subcategory
- brand
- unit_price
- cost_price
- product_status
- updated_at

Table: stores
Columns:
- store_id
- store_name
- region_id
- city
- state
- country
- store_type
- updated_at

Table: regions
Columns:
- region_id
- region_name
- country
- currency
- timezone
- updated_at

Table: user_events
columns:
- event_id
- customer_id (nullable for anonymous visitors)
- session_id
- event_type
- product_id (nullable for non-product events)
- event_timestamp
- device_type
- region
- page_url

