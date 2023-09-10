```typescript
import { Knex } from "knex";
import { TABLE_NAMES } from "../models/constants";

export async function up(knex: Knex): Promise<void> {
  knex.schema.createTable(TABLE_NAMES.CATEGORIES, function (table) {
    table.primary(["cat_codcategorie"]);
    table.increments("cat_codcategorie");
    table.string("cat_nomcategorie");
  });
  knex.schema.createTable(TABLE_NAMES.PRODUCTS, function (table) {
    table.primary(["pro_codproduct"]);
    table.increments("pro_codproduct");

    table.integer("pro_codcategorie");

    table
      .foreign("pro_codcategorie")
      .references("cat_codcategorie")
      .inTable("CATEGORIES");
  });
  knex.schema.createTable(TABLE_NAMES.PRODUCTS, function (table) {
    table.primary(["pro_codproduct"]);
    table.increments("pro_codproduct");

    table.integer("pro_codcategorie");
    table.string("pro_nomproduct");
    table.string("pro_imgproduct");
    table.tinyint("pro_active");
    table.decimal("pro_price", 18, 12);

    table
      .foreign("pro_codcategorie")
      .references("cat_codcategorie")
      .inTable("CATEGORIES");
  });
  knex.schema.createTable(TABLE_NAMES.INVENT_PRODUCTS, function (table) {
    table.primary(["invpro_codinvproduct"]);
    table.increments("invpro_codinvproduct");

    table.integer("invpro_codproduct");
    table.integer("invpro_cantdisp");
    table.integer("invpro_cantmin");
    table.integer("invpro_cantmax");
    table.date("invpro_dateexpiration");

    table
      .foreign("invpro_codproduct")
      .references("pro_codproduct")
      .inTable("PRODUCTS");
  });
  knex.schema.createTable(TABLE_NAMES.ORDERS, function (table) {
    table.primary(["ord_codorder"]);
    table.increments("ord_codorder");

    table.string("ord_delivery_status");
    table.string("ord_payment_status");
    table.string("ord_delivery_type");
    table.string("ord_delivery_provice");
    table.string("ord_delivery_district");
    table.string("ord_delivery_domicile");
    table.string("ord_status");
    table.date("ord_date_operation");
    table.tinyint("ord_quantity_products");
  });
  knex.schema.createTable(TABLE_NAMES.ORDERS_DETAIL, function (table) {
    table.primary(["ord_codorder_detail"]);
    table.increments("ord_codorder_detail");
  });
  knex.schema.createTable(TABLE_NAMES.POINT_SALE, function (table) {
    table.primary(["posa_cod_point_sale"]);
    table.increments("posa_cod_point_sale");
    table.string("posa_nompointsale");
  });
  knex.schema.createTable(TABLE_NAMES.ROLES, function (table) {
    table.primary(["rol_codrol"]);
    table.increments("rol_codrol");
    table.string("rol_nomrol");
  });
  knex.schema.createTable(TABLE_NAMES.PERMISSIONS, function (table) {
    table.primary(["perm_codpermission"]);
    table.increments("perm_codpermission");
    table.string("perm_nompermission");
  });
  knex.schema.createTable(TABLE_NAMES.ROLES_PERMISSIONS, function (table) {
    table.primary(["rolperm_codrolpermission"]);
    table.increments("rolperm_codrolpermission");
  });
  knex.schema.createTable(TABLE_NAMES.USERS, function (table) {
    table.primary(["usr_numpersonnel"]);
    table.increments("usr_numpersonnel");
    table.string("usr_firstname");
    table.string("usr_email");
    table.string("usr_password");
    table.tinyint("usr_codrol");
    table.datetime("usr_datecreation");
    table.datetime("usr_dateupdate");

    table.foreign("usr_codrol").references("rol_codrol").inTable("ROLES");
  });
  knex.schema.createTable(TABLE_NAMES.SESSIONS, function (table) {
    table.primary(["sess_codsession"]);
    table.increments("sess_codsession");
    table.integer("sess_numpersonnel");
    table.string("sess_token");
    table.datetime("sess_datestart");
    table.datetime("sess_dateend");

    table
      .foreign("sess_numpersonnel")
      .references("usr_numpersonnel")
      .inTable("USERS");
  });
  knex.schema.createTable(TABLE_NAMES.INVOICE, function (table) {
    table.primary(["inv_codinvoice"]);
    table.increments("inv_codinvoice");
  });
  knex.schema.createTable(TABLE_NAMES.INVOICE_DETAIL, function (table) {
    table.primary(["invd_codinvoice_detail"]);
    table.increments("invd_codinvoice_detail");
    table.integer("invd_codinvoice");
    table.integer("invd_codproduct");

    table
      .foreign("invd_codinvoice")
      .references("inv_codinvoice")
      .inTable("INVOICE");
    table
      .foreign("invd_codproduct")
      .references("pro_codproduct")
      .inTable("PRODUCTS");
  });
  knex.schema.createTable(TABLE_NAMES.TICKET, function (table) {
    table.primary(["tkt_codticket"]);
    table.increments("tkt_codticket");
  });
  knex.schema.createTable(TABLE_NAMES.TICKET_DETAIL, function (table) {
    table.primary(["tktd_codticket_detail"]);
    table.increments("tktd_codticket_detail");
    table.integer("tktd_codticket");
    table.integer("tktd_codproduct");
    table
      .foreign("tktd_codticket")
      .references("tkt_codticket")
      .inTable("TICKET");
    table
      .foreign("tktd_codproduct")
      .references("pro_codproduct")
      .inTable("PRODUCTS");
  });
  knex.schema.createTable(TABLE_NAMES.OFFERS, function (table) {
    table.primary(["off_codoffer"]);
    table.increments("off_codoffer");
    table.integer("off_codproduct");
    table.datetime("off_datefrom");
    table.datetime("off_dateto");
    table.decimal("off_pricedesc", 18, 12);

    table
      .foreign("off_codproduct")
      .references("pro_codproduct")
      .inTable("PRODUCTS");
  });
  knex.schema.createTable(TABLE_NAMES.PROVINCES, function (table) {
    table.primary(["prov_codprovince"]);
    table.increments("prov_codprovince");
    table.string("prov_nomprovince");
  });
  knex.schema.createTable(TABLE_NAMES.DISTRICTS, function (table) {
    table.primary(["dist_coddistrict"]);
    table.increments("dist_coddistrict");
    table.integer("dist_codprovince");
    table.string("dist_nomdistrinct");

    table
      .foreign("dist_codprovince")
      .references("prov_codprovince")
      .inTable("PROVINCES");
  });

  // return
}

export async function down(knex: Knex): Promise<void> {
  knex.schema.dropTable(TABLE_NAMES.CATEGORIES);
  knex.schema.dropTable(TABLE_NAMES.PRODUCTS);
  knex.schema.dropTable(TABLE_NAMES.INVENT_PRODUCTS);
  knex.schema.dropTable(TABLE_NAMES.ORDERS);
  knex.schema.dropTable(TABLE_NAMES.ORDERS_DETAIL);
  knex.schema.dropTable(TABLE_NAMES.POINT_SALE);
  knex.schema.dropTable(TABLE_NAMES.ROLES);
  knex.schema.dropTable(TABLE_NAMES.PERMISSIONS);
  knex.schema.dropTable(TABLE_NAMES.ROLES_PERMISSIONS);
  knex.schema.dropTable(TABLE_NAMES.USERS);
  knex.schema.dropTable(TABLE_NAMES.SESSIONS);
  knex.schema.dropTable(TABLE_NAMES.INVOICE);
  knex.schema.dropTable(TABLE_NAMES.INVOICE_DETAIL);
  knex.schema.dropTable(TABLE_NAMES.TICKET);
  knex.schema.dropTable(TABLE_NAMES.TICKET_DETAIL);
  knex.schema.dropTable(TABLE_NAMES.OFFERS);
  knex.schema.dropTable(TABLE_NAMES.PROVINCES);
  knex.schema.dropTable(TABLE_NAMES.DISTRICTS);
  return
}

```