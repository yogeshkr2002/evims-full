# EVIMS — Enterprise Vendor Invoice Management System

CAP-based vendor invoice management system with role-based approval workflows, S/4HANA vendor sync, and Fiori Elements UIs for Admin, Vendor Manager, Approver, and Viewer roles.

## Prerequisites

- Node.js 20+
- `@sap/cds-dk` (`npm i -g @sap/cds-dk`)
- Cloud Foundry CLI + MultiApps CF CLI plugin (for deployment)
- An SAP BTP subaccount with entitlements for: HANA Cloud, XSUAA, Destination service, HTML5 Application Repository, SAP Build Work Zone

## Local development

```bash
npm install
cds watch
```

Mocked users (see `package.json` → `cds.requires.[development].auth`):

| User       | Password   | Role          |
|------------|------------|---------------|
| `admin`    | `admin`    | Admin         |
| `manager`  | `manager`  | VendorManager |
| `approver` | `approver` | Approver      |
| `viewer`   | `viewer`   | Viewer        |

Each Fiori app can be launched directly, e.g. `npm run watch-invoicemanagement`.

## S/4HANA destination setup (manual, before sync will work)

The vendor sync action (`AdminService.syncVendorsFromS4`, Admin-only) reads from a destination named **`S4HANA`** (see `package.json` → `cds.requires.API_BUSINESS_PARTNER.credentials.destination`). This destination is **not** auto-provisioned by `mta.yaml` — create it manually in the BTP cockpit (Connectivity → Destinations) before syncing, pointing to either:
- the API Business Hub sandbox for `API_BUSINESS_PARTNER`, or
- your own mock OData service exposing a compatible `A_Supplier` entity set.

## Build & deploy (Cloud Foundry)

```bash
npm install
mbt build
cf deploy mta_archives/evims_1.0.0.mtar
```

After deployment, assign users to the generated role collections (`Admin (evims ...)`, `VendorManager (evims ...)`, `Approver (evims ...)`, `Viewer (evims ...)`) in the BTP cockpit, and configure a SAP Build Work Zone site with tiles for the four apps plus the sync action, per role visibility.

## Project structure

- `db/` — CDS data model + sample CSV data
- `srv/` — service definitions, business logic (`services.js`), S/4HANA integration (`remote.cds`, `external/`)
- `app/` — four Fiori Elements apps (`invoicemanagement` = Admin, `vendorinvoices` = VendorManager, `approverapp` = Approver, `viewerapp` = Viewer)
- `mta.yaml`, `xs-security.json` — Cloud Foundry deployment and role/scope definitions
# evims-full
