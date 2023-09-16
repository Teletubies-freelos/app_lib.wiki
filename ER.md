```mermaid 
erDiagram
    %% Entidades de productos
    CATEGORIES ||--|{ PRODUCTS : contains
    CATEGORIES {
        string categorie_code
        string categorie_name
    }

    PRODUCTS ||--|{ ORDERS_DETAIL: contains
    PRODUCTS ||--|{ OFFERS: contains
    PRODUCTS ||--|{ INVENT_PRODUCTS: contains
    PRODUCTS {
        string product_code
        string categorie_code
        string product_name
        string product_image
        int product_stock
        int product_active
        decimal product_price
        decimal product_discount
        string product_offer_status
        date product_admission_date
    }

    INVENT_PRODUCTS {
        string invent_product_code
        string product_code
        int invent_product_stock
        int invent_product_stock_min
        int invent_product_stock_max
        datetime invent_product_expiration_date
    }

    ORDERS ||--|| ORDERS_DETAIL : contains
    ORDERS ||--|| INVOICE : contains
    ORDERS {
        string order_code
        string order_delivery_status
        string order_payment_status
        string order_delivery_type
        string order_delivery_provice
        string order_delivery_district
        string order_delivery_domicile
        string order_status
        date order_operation_date
        int order_quantity_product
    }

    ORDERS_DETAIL{
        string order_detail_code
    }

    POINT_SALE ||--o{ ORDERS: places
    POINT_SALE {
        string point_sale_code
        string point_sale_name
    }

    ROLES ||--|{ ROLES_PERMISSIONS: contains
    ROLES ||--|{ USERS: have
    ROLES {
        int role_code
        string role_name
    }

    PERMISSIONS ||--|{ ROLES_PERMISSIONS: contains
    PERMISSIONS {
        int permission_code
        string permission_name
    }

    ROLES_PERMISSIONS {
        int role_permission_code
    }

    USERS ||--|{ ORDERS : do
    USERS ||--|{ SESSIONS : do
    USERS {
        string user_personnel
        string user_firstname
        string user_email
        string user_password
        int role_code
        date user_creation_date
        date user_update_date
    }
    
    SESSIONS {
        string session_code
        string session_token
        date session_start_date
        date session_end_date
    }

    INVOICE {
        string invoice_code
    }

    INVOICE ||--|| INVOICE_DETAIL : have
    INVOICE_DETAIL {
        string invoice_detail_code
    }

    TICKET {
        string ticket_code
    }

    TICKET ||--|| TICKET_DETAIL : have
    TICKET_DETAIL {
        string ticket_detail_code
    }

    OFFERS {
        string offer_code
        string product_code
        date offer_from_date
        date offer_to_date
    }
    
    PROVINCES ||--|{ DISTRICTS: contains
    PROVINCES {
        string province_code
        string province_name
    }

    DISTRICTS ||--|{ ORDERS: contains
    DISTRICTS {
        string district_code
        string province_code
        string distrinct_name
    }
```
