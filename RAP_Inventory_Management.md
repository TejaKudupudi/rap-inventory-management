# RAP Inventory Management — Full Source Reference

Scope: Product (root) + Stock Transaction (child, composition). Managed RAP,
custom action `AdjustStock`, validation on Unit Price, determination on
Last Updated timestamp. ABAP Cloud / Clean Core syntax only (no classic BOPF,
no OData V2).

---

## 1. Database Tables (DDL Sources)

### Table: ZTPRODUCT

```abap
@EndUserText.label : 'Product / Inventory Master Table'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table ztproduct {
  key client         : abap.clnt not null;
  key product_id     : sysuuid_x16 not null;
  product_code       : abap.char(10);
  product_name       : abap.char(40);
  category           : abap.char(20);
  quantity_in_stock  : abap.int4;
  unit_price         : abap.curr(13,2);
  currency           : abap.cuky;
  reorder_level      : abap.int4;
  last_updated_at    : utclong;
  local_created_by   : abap.syuname;
  local_created_at   : utclong;
  local_last_changed_by : abap.syuname;
  local_last_changed_at : utclong;
  last_changed_at    : utclong;

}
```

### Table: ZTSTOCKTRANS

```abap
@EndUserText.label : 'Stock Transaction / Movement Log Table'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table ztstocktrans {
  key client          : abap.clnt not null;
  key transaction_id  : sysuuid_x16 not null;
  product_id          : sysuuid_x16 not null;
  transaction_type    : abap.char(1); "I = Stock In, O = Stock Out
  quantity            : abap.int4;
  transaction_date    : abap.dats;
  local_created_by    : abap.syuname;
  local_created_at    : utclong;
  local_last_changed_by : abap.syuname;
  local_last_changed_at : utclong;
  last_changed_at     : utclong;

}
```

> Note: `product_id` / `transaction_id` are UUIDs (RAP-recommended key type
> for managed scenarios). `product_code` is kept as a human-readable
> semantic key field shown on the UI, while `product_id` is the technical key.

---

## 2. CDS Interface Views (Basic / Reuse Layer)

### ZI_Product

```abap
@AbapCatalog.sqlViewName: 'ZIVPRODUCT'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Product Interface View'
define root view entity ZI_Product
  as select from ztproduct
  composition [0..*] of ZI_StockTransaction as _StockTransaction
{
  key product_id            as ProductId,
      product_code           as ProductCode,
      product_name           as ProductName,
      category               as Category,
      quantity_in_stock      as QuantityInStock,
      unit_price             as UnitPrice,
      currency               as Currency,
      reorder_level          as ReorderLevel,
      last_updated_at        as LastUpdatedAt,
      local_created_by       as CreatedBy,
      local_created_at       as CreatedAt,
      local_last_changed_by  as LastChangedBy,
      local_last_changed_at  as LastChangedAt,
      last_changed_at        as LocalLastChangedAt,

      _StockTransaction
}
```

### ZI_StockTransaction

```abap
@AbapCatalog.sqlViewName: 'ZIVSTOCKTRAN'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Stock Transaction Interface View'
define view entity ZI_StockTransaction
  as select from ztstocktrans
  association to parent ZI_Product as _Product on $projection.ProductId = _Product.ProductId
{
  key transaction_id        as TransactionId,
      product_id             as ProductId,
      transaction_type       as TransactionType,
      quantity               as Quantity,
      transaction_date       as TransactionDate,
      local_created_by       as CreatedBy,
      local_created_at       as CreatedAt,
      local_last_changed_by  as LastChangedBy,
      local_last_changed_at  as LastChangedAt,
      last_changed_at        as LocalLastChangedAt,

      _Product
}
```

---

## 3. CDS Projection Views (Consumption Layer — RAP/Fiori-ready)

### ZC_Product

```abap
@AbapCatalog.sqlViewName: 'ZCVPRODUCT'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Product Projection View'
@Metadata.allowExtensions: true
@Search.searchable: true

@UI.headerInfo: {
  typeName: 'Product',
  typeNamePlural: 'Products',
  title: { type: #STANDARD, value: 'ProductName' }
}

define root view entity ZC_Product
  provider contract transactional_query
  as projection on ZI_Product
{
      @UI.facet: [
        { id: 'ProductDetails', purpose: #STANDARD, type: #IDENTIFICATION_REFERENCE, label: 'Product Details', position: 10 },
        { id: 'StockTransactions', purpose: #STANDARD, type: #LINEITEM_REFERENCE, targetElement: '_StockTransaction', label: 'Stock Movements', position: 20 }
      ]

  key ProductId,

      @UI.lineItem: [ { position: 10, importance: #HIGH } ]
      @UI.identification: [ { position: 10 } ]
      @Search.defaultSearchElement: true
      @EndUserText.label: 'Product Code'
      ProductCode,

      @UI.lineItem: [ { position: 20, importance: #HIGH } ]
      @UI.identification: [ { position: 20 } ]
      @Search.defaultSearchElement: true
      @EndUserText.label: 'Product Name'
      ProductName,

      @UI.lineItem: [ { position: 30 } ]
      @UI.identification: [ { position: 30 } ]
      @EndUserText.label: 'Category'
      Category,

      @UI.lineItem: [ { position: 40 } ]
      @UI.identification: [ { position: 40 } ]
      @EndUserText.label: 'Quantity In Stock'
      QuantityInStock,

      @UI.lineItem: [ { position: 50 } ]
      @UI.identification: [ { position: 50 } ]
      @Semantics.amount.currencyCode: 'Currency'
      @EndUserText.label: 'Unit Price'
      UnitPrice,

      @Semantics.currencyCode: true
      Currency,

      @UI.lineItem: [ { position: 60 } ]
      @UI.identification: [ { position: 60 } ]
      @EndUserText.label: 'Reorder Level'
      ReorderLevel,

      @UI.identification: [ { position: 70 } ]
      @EndUserText.label: 'Last Updated'
      LastUpdatedAt,

      @UI.hidden: true
      CreatedBy,
      @UI.hidden: true
      CreatedAt,
      @UI.hidden: true
      LastChangedBy,
      @UI.hidden: true
      LastChangedAt,

      LocalLastChangedAt,

      /* Composition to child entity */
      _StockTransaction : redirected to composition child ZC_StockTransaction
}
```

### ZC_StockTransaction

```abap
@AbapCatalog.sqlViewName: 'ZCVSTOCKTRAN'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Stock Transaction Projection View'
@Metadata.allowExtensions: true

@UI.headerInfo: {
  typeName: 'Stock Transaction',
  typeNamePlural: 'Stock Transactions',
  title: { type: #STANDARD, value: 'TransactionId' }
}

define view entity ZC_StockTransaction
  as projection on ZI_StockTransaction
{
  key TransactionId,

      ProductId,

      @UI.lineItem: [ { position: 10 } ]
      @UI.identification: [ { position: 10 } ]
      @EndUserText.label: 'Transaction Type'
      @ObjectModel.text.element: ['TransactionTypeText']
      TransactionType,

      @UI.hidden: true
      TransactionTypeText: abap.char(20),

      @UI.lineItem: [ { position: 20 } ]
      @UI.identification: [ { position: 20 } ]
      @EndUserText.label: 'Quantity'
      Quantity,

      @UI.lineItem: [ { position: 30 } ]
      @UI.identification: [ { position: 30 } ]
      @EndUserText.label: 'Transaction Date'
      TransactionDate,

      @UI.hidden: true
      CreatedBy,
      @UI.hidden: true
      CreatedAt,
      @UI.hidden: true
      LastChangedBy,
      @UI.hidden: true
      LastChangedAt,

      LocalLastChangedAt,

      _Product : redirected to parent ZC_Product
}
```

> `TransactionTypeText` above illustrates the pattern for a text/value-help
> element; in a real build back it with a domain fixed-values CDS
> (`ZI_TransactionType`) rather than a bare literal field — left as a
> known simplification for this reference.

---

## 4. Behavior Definitions

### Behavior Definition: ZC_Product (Root, Managed)

```abap
managed implementation in class zbp_c_product unique;
strict ( 2 );

define behavior for ZC_Product alias Product
persistent table ztproduct
lock master
authorization master ( instance )
etag master LocalLastChangedAt
{
  create;
  update;
  delete;

  association _StockTransaction { create; }

  field ( readonly ) ProductId, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LastUpdatedAt;
  field ( mandatory ) ProductName, UnitPrice;

  action ( features : instance ) AdjustStock parameter ZC_AdjustStock result [1] $self;

  validation validateUnitPrice on save { field UnitPrice; create; update; }

  determination setLastUpdated on modify { field UnitPrice, QuantityInStock, Category, ProductName; }

  mapping for ztproduct
    {
      ProductId        = product_id;
      ProductCode      = product_code;
      ProductName      = product_name;
      Category         = category;
      QuantityInStock  = quantity_in_stock;
      UnitPrice        = unit_price;
      Currency         = currency;
      ReorderLevel     = reorder_level;
      LastUpdatedAt    = last_updated_at;
      CreatedBy        = local_created_by;
      CreatedAt        = local_created_at;
      LastChangedBy    = local_last_changed_by;
      LastChangedAt    = local_last_changed_at;
      LocalLastChangedAt = last_changed_at;
    }
}
```

### Action Parameter Structure (in a global type / behavior def)

```abap
"Define in a DDIC structure or local type used by the action:
define abstract entity ZC_AdjustStock
{
  AdjustmentQuantity : abap.int4;
  AdjustmentType     : abap.char(1); "I = increase, O = decrease
}
```

### Behavior Definition: ZC_StockTransaction (Child, Managed)

```abap
managed implementation in class zbp_c_stocktransaction unique;
strict ( 2 );

define behavior for ZC_StockTransaction alias StockTransaction
persistent table ztstocktrans
lock dependent by _Product
authorization dependent by _Product
etag master LocalLastChangedAt
{
  update;
  delete;

  association _Product;

  field ( readonly ) TransactionId, ProductId, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt;
  field ( mandatory ) TransactionType, Quantity, TransactionDate;

  mapping for ztstocktrans
    {
      TransactionId    = transaction_id;
      ProductId        = product_id;
      TransactionType  = transaction_type;
      Quantity         = quantity;
      TransactionDate  = transaction_date;
      CreatedBy        = local_created_by;
      CreatedAt        = local_created_at;
      LastChangedBy    = local_last_changed_by;
      LastChangedAt    = local_last_changed_at;
      LocalLastChangedAt = last_changed_at;
    }
}
```

> Design note: `create` for `ZC_StockTransaction` is exposed only through the
> `_StockTransaction { create; }` association on the Product behavior
> definition (standard "create via composition parent" pattern), which is
> why the child BDEF itself doesn't repeat `create`.

---

## 5. Behavior Implementation Class

### Class: ZBP_C_PRODUCT

```abap
CLASS zbp_c_product DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zc_product.

  PRIVATE SECTION.

    METHODS validateUnitPrice FOR VALIDATE ON SAVE
      IMPORTING keys FOR Product~validateUnitPrice.

    METHODS setLastUpdated FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Product~setLastUpdated.

    METHODS adjustStock FOR MODIFY
      IMPORTING keys FOR ACTION Product~AdjustStock RESULT result.

ENDCLASS.

CLASS zbp_c_product IMPLEMENTATION.

  METHOD validateUnitPrice.

    READ ENTITIES OF zc_product IN LOCAL MODE
      ENTITY Product
      FIELDS ( UnitPrice )
      WITH CORRESPONDING #( keys )
      RESULT DATA(products).

    LOOP AT products INTO DATA(product).
      IF product-UnitPrice <= 0.
        APPEND VALUE #( %tky = product-%tky ) TO reported-product.
        APPEND VALUE #(
          %tky        = product-%tky
          %state_area = 'VALIDATE_UNIT_PRICE'
        ) TO failed-product.

        APPEND VALUE #(
          %tky        = product-%tky
          %state_area = 'VALIDATE_UNIT_PRICE'
          %msg        = NEW zcm_product(
                          textid   = zcm_product=>unit_price_invalid
                          severity = if_abap_behv_message=>severity-error )
          %element-UnitPrice = if_abap_behv=>mk-on
        ) TO reported-product.
      ENDIF.
    ENDLOOP.

  ENDMETHOD.

  METHOD setLastUpdated.

    MODIFY ENTITIES OF zc_product IN LOCAL MODE
      ENTITY Product
      UPDATE FIELDS ( LastUpdatedAt )
      WITH VALUE #( FOR key IN keys (
                       %tky           = key-%tky
                       LastUpdatedAt  = utclong_current( ) ) )
      FAILED   DATA(local_failed)
      REPORTED DATA(local_reported).

    APPEND LINES OF local_failed-product   TO failed-product.
    APPEND LINES OF local_reported-product TO reported-product.

  ENDMETHOD.

  METHOD adjustStock.

    READ ENTITIES OF zc_product IN LOCAL MODE
      ENTITY Product
      ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(products).

    LOOP AT keys INTO DATA(key).

      DATA(product) = VALUE #( products[ %tky = key-%tky ] OPTIONAL ).

      IF product IS INITIAL.
        CONTINUE.
      ENDIF.

      DATA(new_quantity) = product-QuantityInStock.

      IF key-%param-AdjustmentType = 'I'.
        new_quantity = new_quantity + key-%param-AdjustmentQuantity.
      ELSEIF key-%param-AdjustmentType = 'O'.
        new_quantity = new_quantity - key-%param-AdjustmentQuantity.
      ENDIF.

      IF new_quantity < 0.
        APPEND VALUE #( %tky = key-%tky ) TO failed-product.
        APPEND VALUE #(
          %tky = key-%tky
          %msg = NEW zcm_product(
                   textid   = zcm_product=>stock_negative
                   severity = if_abap_behv_message=>severity-error )
        ) TO reported-product.
        CONTINUE.
      ENDIF.

      " Update stock quantity
      MODIFY ENTITIES OF zc_product IN LOCAL MODE
        ENTITY Product
        UPDATE FIELDS ( QuantityInStock )
        WITH VALUE #( ( %tky = key-%tky QuantityInStock = new_quantity ) )
        FAILED   DATA(update_failed)
        REPORTED DATA(update_reported).

      APPEND LINES OF update_failed-product   TO failed-product.
      APPEND LINES OF update_reported-product TO reported-product.

      " Create corresponding stock transaction log entry via composition
      MODIFY ENTITIES OF zc_product IN LOCAL MODE
        ENTITY Product
        CREATE BY \_StockTransaction
        FIELDS ( TransactionType Quantity TransactionDate )
        WITH VALUE #( (
          %tky                        = key-%tky
          %target = VALUE #( (
            %cid             = 'AdjustStockLog'
            TransactionType  = key-%param-AdjustmentType
            Quantity         = key-%param-AdjustmentQuantity
            TransactionDate  = cl_abap_context_info=>get_system_date( )
          ) )
        ) )
        FAILED   DATA(create_failed)
        REPORTED DATA(create_reported).

      APPEND LINES OF create_failed-product   TO failed-product.
      APPEND LINES OF create_reported-product TO reported-product.

    ENDLOOP.

    READ ENTITIES OF zc_product IN LOCAL MODE
      ENTITY Product
      ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(updated_products).

    result = VALUE #( FOR upd IN updated_products (
                          %tky   = upd-%tky
                          %param = upd ) ).

  ENDMETHOD.

ENDCLASS.
```

### Class: ZBP_C_STOCKTRANSACTION (stub — no custom logic beyond standard managed CRUD)

```abap
CLASS zbp_c_stocktransaction DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zc_stocktransaction.
ENDCLASS.

CLASS zbp_c_stocktransaction IMPLEMENTATION.
ENDCLASS.
```

### Message Class Stub: ZCM_PRODUCT

```abap
CLASS zcm_product DEFINITION PUBLIC FINAL
  CREATE PUBLIC
  INHERITING FROM cx_abap_static_check
  IMPLEMENTS if_abap_behv_message.

  PUBLIC SECTION.
    INTERFACES if_t100_dyn_msg.
    INTERFACES if_t100_message.

    CONSTANTS:
      BEGIN OF unit_price_invalid,
        msgid TYPE symsgid VALUE 'ZPRODUCT_MSG',
        msgno TYPE symsgno VALUE '001',
        attr1 TYPE scx_attrname VALUE '',
        attr2 TYPE scx_attrname VALUE '',
        attr3 TYPE scx_attrname VALUE '',
        attr4 TYPE scx_attrname VALUE '',
      END OF unit_price_invalid,

      BEGIN OF stock_negative,
        msgid TYPE symsgid VALUE 'ZPRODUCT_MSG',
        msgno TYPE symsgno VALUE '002',
        attr1 TYPE scx_attrname VALUE '',
        attr2 TYPE scx_attrname VALUE '',
        attr3 TYPE scx_attrname VALUE '',
        attr4 TYPE scx_attrname VALUE '',
      END OF stock_negative.

    METHODS constructor
      IMPORTING
        textid   LIKE if_t100_message=>t100key OPTIONAL
        previous LIKE previous OPTIONAL
        severity TYPE if_abap_behv_message=>t_severity OPTIONAL.

ENDCLASS.

CLASS zcm_product IMPLEMENTATION.
  METHOD constructor.
    super->constructor( previous = previous ).
    IF textid IS INITIAL.
      if_t100_message~t100key = if_t100_message=>default_textid.
    ELSE.
      if_t100_message~t100key = textid.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

> `ZPRODUCT_MSG` is a message class you create in SE91/ADT with texts:
> `001` = "Unit price must be greater than zero", `002` = "Stock quantity cannot go negative".

---

## 6. Service Definition

```abap
@EndUserText.label: 'Inventory Management Service Definition'
define service ZUI_INVENTORY_MGMT {
  expose ZC_Product           as Product;
  expose ZC_StockTransaction  as StockTransaction;
}
```

---

## 7. Service Binding

Create via ADT: **New → Service Binding**

| Field              | Value                              |
|--------------------|-------------------------------------|
| Name                | `ZUI_INVENTORY_MGMT_O4`            |
| Binding Type        | ODATA V4 - UI                      |
| Service Definition  | `ZUI_INVENTORY_MGMT`               |

Steps to publish and test:
1. In ADT, open the Service Binding editor for `ZUI_INVENTORY_MGMT_O4`.
2. Click **Publish** — this activates the OData V4 service and registers it in the gateway.
3. After publishing, both entity sets (`Product`, `StockTransaction`) appear with a green status.
4. Select the `Product` entity in the binding editor and click **Preview** — this launches the Fiori Elements List Report/Object Page preview app in a browser tab, backed by the default List Report Application template (no manual annotation app needed for a basic preview).
5. In the preview: the List Report shows Product rows (Code, Name, Category, Quantity, Price, Reorder Level); clicking a row opens the Object Page showing product fields plus the **Stock Movements** table facet (from the `_StockTransaction` composition) and the **AdjustStock** action button.
6. Test create/update/delete on Product directly in the preview UI, and test AdjustStock from the Object Page action bar (enter adjustment quantity/type — the app updates `QuantityInStock` and appends a new transaction row).

---

## 8. README (for GitHub repo)

```markdown
# Employee/Inventory Management App — SAP ABAP RAP

## Problem Statement
Small and mid-size warehouse operations need a lightweight way to track
product inventory levels and stock movements (stock in/out) without a
full WMS. This project implements a cloud-ready inventory management
service on SAP BTP ABAP Environment, exposing full CRUD on Products and
their associated Stock Transactions through a Fiori Elements UI.

## Architecture
- **Data Model**: Two custom database tables — `ZTPRODUCT` (root) and
  `ZTSTOCKTRANS` (child), linked by `product_id`.
- **CDS Interface Layer**: `ZI_Product`, `ZI_StockTransaction` — basic
  reuse views with a composition association exposing the parent-child
  relationship at the semantic data model level.
- **CDS Projection Layer**: `ZC_Product`, `ZC_StockTransaction` — RAP-ready
  projections with `@UI` annotations driving the Fiori Elements List
  Report and Object Page (line items, identification facets, value help,
  and a redirected composition for the Stock Movements table).
- **Behavior Layer**: Managed RAP behavior definitions with:
  - Standard create/update/delete on Product and update/delete on Stock
    Transaction (creation happens via composition, e.g. through the
    `AdjustStock` action).
  - A `Validation` enforcing Unit Price > 0.
  - A `Determination` that stamps `LastUpdatedAt` on every change.
  - A custom `Action` — `AdjustStock` — that adjusts stock quantity,
    blocks any adjustment that would drive stock negative, and logs the
    adjustment as a new Stock Transaction record.
- **Service Layer**: One Service Definition exposing both entities,
  bound via an OData V4 UI Service Binding.
- **UI**: SAP Fiori Elements List Report + Object Page, generated
  directly from the annotated CDS projections — no custom UI5
  freestyle code required.

## What the App Does
- Lists all products with stock levels, category, unit price, and
  reorder level.
- Lets users view/create/edit/delete products, with server-side
  validation preventing invalid pricing.
- Tracks every stock movement (in/out) against a product via a child
  transaction log, viewable on the product's Object Page.
- Provides a dedicated "Adjust Stock" action so warehouse staff can
  record stock movements directly, with built-in guardrails against
  overselling (negative stock).

## Tech Stack
ABAP RESTful Application Programming Model (RAP) · Core Data Services
(CDS) · OData V4 · SAP Fiori Elements · SAP BTP ABAP Environment
```

---

## 9. Manual Steps to Activate & Run (Eclipse ADT / BTP Cockpit)

- **Package & Transport**
  - Create (or reuse) a local development package in ADT, e.g. `ZINVENTORY_MGMT`, assigned to your BTP ABAP Environment project.
  - Create a transport request (Workbench request) if your system is transport-managed; assign all objects to it as you create them.

- **Create objects in this order** (dependencies matter)
  - Create database tables `ZTPRODUCT` and `ZTSTOCKTRANS`, activate each.
  - Create CDS interface views `ZI_Product` and `ZI_StockTransaction`, activate `ZI_StockTransaction` first (no dependency), then `ZI_Product` (depends on it via composition).
  - Create CDS projection views `ZC_Product` and `ZC_StockTransaction`, same activation order.
  - Create the action parameter abstract entity `ZC_AdjustStock`.
  - Create the message class `ZPRODUCT_MSG` (SE91-style, via ADT message class object) with texts 001 and 002.
  - Create behavior definitions `ZC_Product` (managed) and `ZC_StockTransaction` (managed), activate.
  - Create behavior implementation classes `ZBP_C_PRODUCT` and `ZBP_C_STOCKTRANSACTION`, paste the method logic, activate (this generates the class skeleton from the BDEF — use ADT's "New Behavior Implementation" wizard so the method signatures match exactly).
  - Create the class `ZCM_PRODUCT`, activate.

- **Service Definition & Binding**
  - Create Service Definition `ZUI_INVENTORY_MGMT`, add `expose` statements for both entities, activate.
  - Create Service Binding `ZUI_INVENTORY_MGMT_O4`, type OData V4 - UI, link to the service definition.
  - Open the binding, click **Publish**.
  - Confirm both entity sets show a green "Published" status.

- **Test via Fiori Elements Preview**
  - In the Service Binding editor, select `Product`, click **Preview**.
  - In the browser preview: verify the List Report loads sample data (create a couple of test rows first via the UI or via ADT's Data Preview on the table).
  - Open a product's Object Page, confirm the Stock Movements table facet renders and the AdjustStock action button appears in the toolbar.
  - Run AdjustStock with a valid quantity, confirm the stock quantity updates and a new transaction row appears.
  - Try AdjustStock with a decrease larger than current stock, confirm the negative-stock validation blocks it with your custom message.
  - Try saving a Product with Unit Price = 0, confirm the validation error fires.

- **BTP Cockpit side**
  - Confirm your ABAP Environment instance has the necessary service/API access enabled for Business Application Studio or ADT connectivity (whichever you used to connect).
  - If you want an external test client (Postman, etc.) instead of only the Fiori preview, generate the OData V4 metadata URL from the service binding and use it with your BTP destination's OAuth credentials.

- **Optional: push to GitHub**
  - Export each object's source (right-click → Team → mostly handled automatically if your package is under abapGit) and commit via abapGit, or manually copy each source shown above into files named after the object (e.g. `ztproduct.tabl.xml`, `zi_product.ddls.asddls`, `zc_product.ddls.asddls`, `zc_product.bdef.asbdef`, `zbp_c_product.clas.abap`) so the repo structure matches what your resume bullet describes.
