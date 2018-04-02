# Database Schema

### auctions

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| user_id | integer  | not null, indexed |
| inventory_item_id | integer | not null, indexed |
| starting_bid | integer |  |
| buyout | integer |  |
| end_time | datetime | not null |
| paid | boolean | not null, default: false |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### bids

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| user_id | integer  | not null, indexed |
| auction_id | integer | not null, indexed |
| amount | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### inventories

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| user_id | integer  | not null, indexed |
| gold | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### inventory_items

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| item_id | integer  | not null, indexed |
| inventory_id | integer | not null, indexed |
| for_sale | boolean | not null, default: false |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### items

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| name | string  | not null, indexed |
| level | integer | not null |
| item_type | string | not null |
| image_url | string | not null |
| quality | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer  | not null, primary key |
| username | string  | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |