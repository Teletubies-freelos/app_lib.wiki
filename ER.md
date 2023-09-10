```mermaid 
erDiagram
    %% Entidades de productos
    CATEGORIES ||--|{ PRODUCTS : contains
    CATEGORIES {
        string cat_codcategorie
        string cat_nomcategorie
    }

    PRODUCTS ||--|{ ORDERS_DETAIL: contains
    PRODUCTS ||--|{ OFFERS: contains
    PRODUCTS ||--|{ INVENT_PRODUCTS: contains
    PRODUCTS {
        string pro_codproduct
        string pro_codcategorie
        string pro_nomproduct
        string pro_imgproduct
        int pro_stock
        int pro_active
        decimal pro_price
        decimal pro_desc
        string pro_offer_status
        date pro_fecha_ingreso
    }

    INVENT_PRODUCTS {
        string invpro_codinvproduct
        string invpro_codproduct
        int invpro_cantdisp
        int invpro_cantmin
        int invpro_cantmax
        datetime invpro_dateexpiration
    }

    ORDERS ||--|| ORDERS_DETAIL : contains
    ORDERS ||--|| INVOICE : contains
    ORDERS {
        string ord_codorder
        string ord_delivery_status
        string ord_payment_status
        string ord_delivery_type
        string ord_delivery_provice
        string ord_delivery_district
        string ord_delivery_domicile
        string ord_status
        date ord_date_operation
        int ord_quantity_products
    }

    ORDERS_DETAIL{
        string ord_codorder_detail
    }

    POINT_SALE ||--o{ ORDERS: places
    POINT_SALE {
        string posa_cod_point_sale
        string posa_nompointsale
    }

    ROLES ||--|{ ROLES_PERMISSIONS: contains
    ROLES ||--|{ USERS: have
    ROLES {
        int rol_codrol
        string rol_nomrol
    }

    PERMISSIONS ||--|{ ROLES_PERMISSIONS: contains
    PERMISSIONS {
        int perm_codpermission
        string perm_nompermission
    }

    ROLES_PERMISSIONS {
        int rolperm_codrolpermission
    }

    USERS ||--|{ ORDERS : do
    USERS ||--|{ SESSIONS : do
    USERS {
        string usr_numpersonnel
        string usr_firstname
        string usr_email
        string usr_password
        int usr_codrol
        date usr_datecreation
        date usr_dateupdate
    }
    
    SESSIONS {
        string sess_codsession
        string sess_token
        date sess_datestart
        date sess_dateend
    }

    INVOICE {
        string inv_codinvoice
    }

    INVOICE ||--|| INVOICE_DETAIL : have
    INVOICE_DETAIL {
        string inv_codinvoice_detail
    }

    OFFERS {
        string off_codoffer
        string off_codproduct
        date off_datefrom
        date off_dateto
    }
    
    PROVINCES ||--|{ DISTRICTS: contains
    PROVINCES {
        string prov_codprovince
        string prov_nomprovince
    }

    DISTRICTS ||--|{ ORDERS: contains
    DISTRICTS {
        string dist_coddistrict
        string dist_codprovince
        string dist_nomdistrinct
    }
```
