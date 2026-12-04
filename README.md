# PSL Workshop: 2GP with Permission Set Licenses

This repository provides an example workflow for creating and managing a Second-Generation Managed Package (2GP) that utilizes Permission Set Licenses (PSLs).

## Package Components

This package demonstrates a tiered Permission Set License (PSL) model for a 2GP. It contains two features — **Widget** custom object management, served through the TM PSL Example Lightning application, and a standalone **Bike Card** viewer — each gated by separate PSLs.

### Widget

The [Widget](force-app/main/default/objects/Widget__c/Widget__c.object-meta.xml) custom object is the package's primary data model. It is a licensing-enabled object, meaning access is controlled by PSLs rather than standard profile/permission set object access alone.

* [Widget__c](force-app/main/default/objects/Widget__c/Widget__c.object-meta.xml) — Custom object with a single Name field
* [Widget Layout](force-app/main/default/layouts/Widget__c-Widget%20Layout.layout-meta.xml) — Page layout with Information and System Information sections
* [All List View](force-app/main/default/objects/Widget__c/listViews/All.listView-meta.xml) — Default list view showing all Widget records
* [Widget Tab](force-app/main/default/tabs/Widget__c.tab-meta.xml) — Custom object tab for accessing Widgets

### Bike Card

The Bike Card is a standalone feature that displays static bike information through a Lightning Web Component. Access is gated by the [ViewBikeCard](#custom-permissions) licensed custom permission, making it useful for QA'ing custom permission and PSL behavior.

* [bikeCard LWC](force-app/main/default/lwc/bikeCard) — Lightning Web Component that renders bike card content; exposed to App, Record, and Home pages
* [Bike Card FlexiPage](force-app/main/default/flexipages/Bike_Card.flexipage-meta.xml) — App Page that hosts the bikeCard LWC
* [Bike Card Tab](force-app/main/default/tabs/Bike_Card.tab-meta.xml) — Standalone tab linking to the Bike Card FlexiPage
* [ebikes CSP Trusted Site](force-app/main/default/cspTrustedSites/ebikes.cspTrustedSite-meta.xml) — Allows the LWC to load bike images from an external S3 bucket

### TM PSL Example Application

The [TM PSL Example](force-app/main/default/applications/TM_PSL_Example.app-meta.xml) Lightning application serves as the main entry point for the Widget feature. It includes the [Widget Tab](force-app/main/default/tabs/Widget__c.tab-meta.xml) and a [Utility Bar](force-app/main/default/flexipages/TM_PSL_Example_UtilityBar.flexipage-meta.xml).

_Note: The Bike Card tab is **not** part of this application — it exists as a standalone tab accessible independently._

### Permissioning

This package implements a tiered licensing model using Permission Set Licenses (PSLs). PSLs are defined as metadata within the package (Permission Set License Definitions) and control what features a user is *licensed* to use. Permission Sets then grant the actual *access* to those features.

#### Permission Set Licenses

**Internal User Licenses:**

* [Base](force-app/main/default/permissionSetLicenseDefinitions/Base.permissionSetLicenseDefinition-meta.xml) — **Foundational license.** Grants namespace access and read-only access to the Widget custom object. This is the baseline license required to use the package. A user **must** be assigned the foundational PSL before any supplement PSLs can be assigned.
* [Widget](force-app/main/default/permissionSetLicenseDefinitions/Widget.permissionSetLicenseDefinition-meta.xml) — **Supplement license.** Extends the Base PSL with full CRUD (Create, Read, Update, Delete) access to the Widget custom object.
* [BikeCard](force-app/main/default/permissionSetLicenseDefinitions/BikeCard.permissionSetLicenseDefinition-meta.xml) — **Supplement license.** Grants the ViewBikeCard licensed custom permission, enabling access to the Bike Card feature.

**Community User Licenses (`${communities}`):**

* [CommunityBase](force-app/main/default/permissionSetLicenseDefinitions/CommunityBase.permissionSetLicenseDefinition-meta.xml) — **Foundational license.** Grants namespace component access only. Provides minimal baseline access for Experience Cloud users.
* [CommunityWidget](force-app/main/default/permissionSetLicenseDefinitions/CommunityWidget.permissionSetLicenseDefinition-meta.xml) — **Supplement license.** Grants full CRUD access to the Widget custom object for community users.
* [CommunityBikeCard](force-app/main/default/permissionSetLicenseDefinitions/CommunityBikeCard.permissionSetLicenseDefinition-meta.xml) — **Supplement license.** Grants the ViewBikeCard licensed custom permission for community users.

#### Custom Permissions

* [ViewBikeCard](force-app/main/default/customPermissions/ViewBikeCard.customPermission-meta.xml) — Licensed custom permission that gates access to the Bike Card component. Controlled by the BikeCard PSL.

#### Permission Sets

* [Widget Access](force-app/main/default/permissionsets/Widget_Access.permissionset-meta.xml) — Grants visibility to the TM PSL Example application and Widget tab, plus read-only object access to Widget records (Read, View All Fields, View All Records).

  > **Known Bug:** This permission set cannot currently be assigned to users. Because the Widget object is licensing-enabled, assigning a permission set that references it requires the permission set to be bound to a PSL that licenses the object. However, packaging a permission set bound to a PSL fails because the license does not yet exist at package version creation time. As a workaround, users must **manually create** the following permission sets in the subscriber org:
  > 1. A permission set licensed by the **Base PSL** granting read-only access to the Widget object
  > 2. A permission set licensed by the **Widget PSL** granting full CRUD access to the Widget object

* [Bike Card Access](force-app/main/default/permissionsets/Bike_Card_Access.permissionset-meta.xml) — Grants the ViewBikeCard custom permission and Bike Card tab visibility, enabling access to the Bike Card FlexiPage.

* [Bike Card Tab Access](force-app/main/default/permissionsets/Bike_Card_Tab_Access.permissionset-meta.xml) — Grants Bike Card tab visibility only (no custom permission). Used to test tab-level access independent of the ViewBikeCard licensed custom permission.

## 1. Before You Start

You need:

* [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`), up to date (`sf update`). Node.js 22+ if you install via npm.
* A **Dev Hub** org with Dev Hub and Unlocked/Second-Generation Packages enabled (Setup → Dev Hub).
* A **namespace** linked to that Dev Hub (App Launcher → Namespace Registries → Link Namespace). See the [Salesforce DX Namespace Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_reg_namespace.htm).

Clone this repository:

```bash
git clone https://github.com/zmehra/psld-workshop.git
cd psld-workshop
```

### Set your namespace

The project ships with the namespace `psldworkshop`. To use your own, swap it in every file from the repo root (Mac/Linux):

```bash
grep -rl psldworkshop --exclude-dir=.git . | xargs perl -pi -e 's/psldworkshop/<YOUR_NAMESPACE>/g'
```

This updates three files (plus this README):

1. `sfdx-project.json`
2. `config/project-scratch-def.json`
3. `force-app/main/default/permissionsets/Bike_Card_Access.permissionset-meta.xml` (`<YOUR_NAMESPACE>__ViewBikeCard`)

---

## 2. Salesforce CLI Workflow

### Authenticate to your Dev Hub

```bash
sf org login web --alias my-dev-hub --instance-url https://login.salesforce.com
```

### Create a Scratch Org

Scratch orgs are temporary Salesforce environments used to develop and test package metadata.

```bash
sf org create scratch --target-dev-hub my-dev-hub --definition-file config/project-scratch-def.json --duration-days 3 --alias psld-scratch --wait 20
```

Confirm the scratch org has your namespace:

```bash
sf data query --target-org psld-scratch --query "SELECT NamespacePrefix FROM Organization"
```

### Deploy Package Metadata to the Scratch Org

```bash
sf project deploy start --source-dir force-app --target-org psld-scratch --wait 20
```

### Open the Scratch Org

```bash
sf org open --target-org psld-scratch --private
```

`--private` opens a private browser window, so the scratch org session doesn't mix with other orgs you are logged in to.

### (Optional) Create and Promote a Package Version

```bash
sf package create --name "PSL Workshop" --package-type Managed --path force-app --target-dev-hub my-dev-hub
sf package version create --definition-file config/project-scratch-def.json --package "PSL Workshop" --target-dev-hub my-dev-hub --installation-key-bypass --wait 60 --code-coverage
sf package version promote --package "PSL Workshop@0.1.0-1" --target-dev-hub my-dev-hub
```

Helpful commands:

* View package details: `sf package list`
* View package version details: `sf package version list`

---

## 3. Installation

Install a package version in a subscriber org with:

```bash
sf package install --package <04t package version id> --target-org <subscriber-alias> --wait 20
```

---

## 4. Testing Scenarios

The following scenarios verify that PSL enforcement works correctly in the subscriber org after package installation. Tests use both **SysAdmin** and **Standard User** profiles.

> **SysAdmin caveat:** SysAdmin users have View All Data (VAD) and Modify All Data (MAD) permissions, and their profile can grant app visibility directly. These bypass some PSL enforcement, so **Standard User provides a cleaner picture of PSL behavior**. SysAdmin-specific deviations are called out inline.

### Prerequisites

- Package installed in the subscriber org
- A **SysAdmin** user and a **Standard User** available for testing
- Review the [packaging bug](#permission-sets) in Package Components — packaged permission sets that reference licensing-enabled objects cannot be assigned, so manual permission sets must be created in the subscriber org

### Test Setup: Manual Permission Sets

Because packaged permission sets cannot be bound to PSLs (the PSL does not yet exist at package version creation time), you must manually create the following permission sets in the subscriber org:

1. **Widget Read Access**
   - Licensed by the **Base** PSL
   - Grant the following on the Widget object: Read, View All Fields
   - Grant visibility to the **TM PSL Example** application

2. **Widget Full CRUD Access**
   - Licensed by the **Widget** PSL
   - Grant the following on the Widget object: Create, Read, Update, Delete, View All Fields
   - Grant visibility to the **TM PSL Example** application

3. **Widget Tab Visibility**
   - **Not** licensed by any PSL
   - Grant visibility to the **Widget** tab (set to Visible)
   - _This is a workaround for tab visibility not being PSL-gated. Remove this permission set once that issue is resolved._

### Test Setup: Standard User SOQL Testing

Standard Users do not have access to the Developer Console, so you must use Postman to run SOQL queries on their behalf. Import the [Transactable Marketplace Postman collection](https://github.com/OneAppExchange/postman-collections/blob/main/TM/Transactable%20Marketplace.postman_collection.json) and use the **Authentication > POST SOAP Login** request to authenticate as the Standard User.

Once authenticated, send a GET request to the following URL to query Widget records:

```
GET {{sf_endpoint}}/services/data/{{api_version}}/query?q=SELECT+Id,Name+FROM+<namespace>__Widget__c
```

Set the following collection variables:
- `sf_endpoint`: your subscriber org login URL
- `api_version`: `v66.0`

> **Note:** Replace `<namespace>` with your package namespace in all SOQL queries.

Use this approach wherever scenarios reference running a SOQL query as the Standard User.

### Test Scenarios

Scenarios are organized as a progression, building up from zero access.

---

#### Scenario 1: Fresh Install — No PSLs Assigned

Verify that neither profile has access to package features without any PSLs assigned.

1. Log in as **SysAdmin**. Navigate to the App Launcher and search for "TM PSL Example."
   - **Expected:** App is not visible.
2. Search for the "Widget" tab.
   - **Expected:** Tab is not visible.
3. Run the following SOQL query: `SELECT Id, Name FROM <namespace>__Widget__c`
   - **Expected:** Query returns an error or no access.
4. Repeat steps 1–3 as **Standard User**.
   - **Expected:** Same results — no app, no tab, no Widget access.

---

#### Scenario 2: Supplement PSL Without Foundational PSL

Verify that supplement PSLs cannot be assigned without the foundational Base PSL.

> **Note:** This foundational-first rule may not be enforced in every org. If the assignment succeeds, the rule is not active in your org.

1. Navigate to the Standard User's record and attempt to assign the **Widget** supplement PSL.
   - **Expected:** Assignment fails — supplement PSLs require the foundational Base PSL to be assigned first.
2. Attempt to assign the **BikeCard** supplement PSL.
   - **Expected:** Assignment fails for the same reason.

---

#### Scenario 3: Foundational PSL Only — No Permission Sets

Verify baseline behavior when only the Base PSL is assigned, with no permission sets.

1. Assign the **Base** PSL to both users (remove any permission sets).
2. Log in as **SysAdmin**. Check for the TM PSL Example app, Widget tab, and run `SELECT Id, Name FROM <namespace>__Widget__c`.
   - **Expected (SysAdmin):** App visible, tab visible, SOQL query succeeds.

   > **Known Issues (SysAdmin):**
   > - VAD/MAD grants implicit read access to all objects, including licensing-enabled ones, bypassing PSL enforcement.
   > - Profile-level app visibility is not PSL-gated, so SysAdmin sees the app regardless of permission sets.

3. Log in as **Standard User**. Repeat the same checks.
   - **Expected (Standard User):** app visible, tab visible, no Widget CRUD access.

   > **Note:** By default profiles grant visibility to custom apps and tabs

---

#### Scenario 4: PSL-Licensed Permission Sets (Standard User)

Verify that manually created PSL-licensed permission sets grant the correct access tier.

**4a: Base PSL + Widget Read Access**

1. Ensure the Standard User has the **Base** PSL assigned.
2. Assign the **Widget Read Access** permission set (licensed by Base PSL).
3. Check for the TM PSL Example app.
   - **Expected:** App is visible.
4. Check for the Widget tab.
   - **Expected:** Tab is **not** visible.

   > **Known Issue:** there is no way to grant tab visibility to a LCO.

5. Run `SELECT Id, Name FROM <namespace>__Widget__c`.
   - **Expected:** Query succeeds — read access is granted.
6. Attempt to create a Widget record.
   - **Expected:** Create fails — Base PSL only licenses read access.

**4b: Widget Supplement PSL + Widget Full CRUD Access**

1. Assign the **Widget** supplement PSL to the Standard User (Base PSL must already be assigned).
2. Assign the **Widget Full CRUD Access** permission set (licensed by Widget PSL).
3. Check for the TM PSL Example app.
   - **Expected:** App is visible.
4. Check for the Widget tab.
   - **Expected:** Tab is **not** visible (same known issue as 4a).
5. Run `SELECT Id, Name FROM <namespace>__Widget__c`.
   - **Expected:** Query succeeds.
6. Attempt to create a Widget record.
   - **Expected:** Create succeeds — Widget PSL licenses full CRUD.

---

#### Scenario 6: Non-PSL-Restricted Permission Set with Licensed Object

Verify behavior when a non-PSL-restricted permission set grants access to a licensed custom object.

The packaged **Widget Access** permission set is non-PSL-restricted (due to the packaging bug) and grants read access to the licensing-enabled Widget object.

1. Attempt to assign the packaged **Widget Access** permission set to the Standard User (with or without PSLs assigned).
   - **Expected:** Assignment fails. A permission set that grants any access to a licensed custom object must be PSL-restricted to a PSL for that object. Since the packaging bug prevents this binding, **Widget Access** can never be assigned regardless of which PSLs the user has.

---

#### Scenario 7: Profile-Based Access

Verify PSL enforcement at the profile level.

1. Edit the Standard User's profile and look for Widget object CRUD settings.
   - **Expected:** The licensed object's CRUD permissions are not editable in the profile UI. This is expected — profiles cannot grant CRUD on licensed custom objects.
2. Check tab settings on the profile for the Widget and Bike Card tabs.
   - **Expected:** Tab settings for both tabs are editable on the profile.

   > **Note:** This is expected and Salesforce has indefinitely postponed addressing it, see [Postponement of End-of-Life of Permissions in Profiles](https://help.salesforce.com/s/articleView?id=003834041&type=1)

3. Grant **View All Data** (VAD) or **Modify All Data** (MAD) to the Standard User's profile. Attempt to access Widget records.
   - **Expected (actual):** Widget CRUD succeeds.

   > **Known Issue:** VAD/MAD bypasses PSL enforcement for licensing-enabled objects. Users with VAD/MAD can access licensed objects without the corresponding PSL.

4. Grant TM PSL Example app visibility directly through the profile (without any PSL or permission set).
   - **Expected (actual):** App is visible.

   > **Known Issue:** Application visibility is not PSL-gated at the profile level. Profiles can grant app access regardless of PSL assignment.

---

#### Scenario 8: Bike Card & Licensed Custom Permissions (Standard User)

Verify PSL enforcement for the Bike Card feature and its ViewBikeCard licensed custom permission using a Standard User.

**8a: No PSL, No Permission Set**

1. Ensure the Standard User has no PSLs or Bike Card permission sets assigned.
2. Navigate to the Bike Card tab.
   - **Expected:** Bike Card FlexiPage is not visible.

**8b: Bike Card Visiblity with Base PSL**

1. Assign the **Base** foundational PSL.
   - **Expected:** Bike Card FlexiPage is searchable and visible.

**8c: Bike Card Access Assignment Without PSL**

1. Attempt to assign the **Bike Card Access** permission set to the Standard User (no PSLs assigned).
   - **Expected:** Assignment fails with error: _"Can't assign permission set Bike Card Access to user standard user. The user license doesn't allow the permission: Custom Permission ViewBikeCard is not valid for this Permission Set."_

**8d: Bike Card Access With BikeCard PSL**

1. Assign the **Base** foundational PSL (required before any supplement PSL).
2. Assign the **BikeCard** supplement PSL.
3. Attempt to assign the **Bike Card Access** permission set.
   - **Expected:** Assignment succeeds.

   > **Note:** Salesforce does _not_ enforce the PSL licensing requirement on permission sets for custom licensed permissions i.e. the Bike Card Access permssion set does _not_ need to be licensed to the BikeCard PSL.

**8e: BikeCard PSL + Bike Card Access — Full Access**

1. Assign the **Base** foundational PSL (required before any supplement PSL).
2. Assign the **BikeCard** supplement PSL.
3. Assign the **Bike Card Access** permission set.
   > **Note:** Salesforce does _not_ enforce the PSL licensing requirement on permission sets for custom licensed permissions i.e. the Bike Card Access permssion set does _not_ need to be licensed to the BikeCard PSL.
4. Navigate to the Bike Card tab and FlexiPage.
   - **Expected:** Bike Card tab is searchable and visible, FlexiPage is fully accessible with bike card content displayed, ViewBikeCard custom permission is active.

**8f: Profile Tab Visibility Can Hide the Bike Card Tab**

1. Ensure the Standard User has the **Base** foundational PSL, the **BikeCard** supplement PSL, and the **Bike Card Access** permission set assigned (full access per scenario 8e).
2. Navigate to the **Standard User** profile and update the Bike Card Custom Tab Setting to **Tab Hidden**.
3. Log out and log back in as the Standard User (a re-login may be required for profile changes to take effect). Search for the Bike Card tab.
   - **Expected:** Bike Card tab is **not** visible — the profile-level "Tab Hidden" setting overrides the tab visibility granted by PSLs and permission sets.

   > **Note:** Profiles can only _hide_ the Bike Card tab via the "Tab Hidden" Custom Tab Setting — they cannot grant additional access beyond what PSLs and permission sets provide. However, "Tab Hidden" takes precedence over permission set tab visibility, so even with all correct PSLs and permission sets assigned, the tab will be hidden for that user.

**8g: Licensed Custom Permissions and Profiles**

1. After package installation, check if the ViewBikeCard custom permission appears in the profile editor.
   - **Expected:** Licensed custom permissions do **not** appear in the profile editor. Licensed custom permissions should not be configurable through profiles.
2. Attempt to assign the ViewBikeCard custom permission via the profile edit UI.
   - **Expected:** Not possible — licensed custom permissions cannot be granted through profiles.

---
