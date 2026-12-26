<div align="left">
    <a href="https://speakeasyapi.dev/"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://github.com/unified-to/unified-python-sdk/actions"><img src="https://img.shields.io/github/actions/workflow/status/unified-to/unified-python-sdk/speakeasy_sdk_generation.yml?style=for-the-badge" /></a>
    
</div>

<!-- Start Summary [summary] -->
## Summary

Unified.to  API: One API to Rule Them All

For more information about the API: [API Documentation](https://docs.unified.to)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
  * [SDK Installation](#sdk-installation)
  * [IDE Support](#ide-support)
  * [SDK Example Usage](#sdk-example-usage)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [File uploads](#file-uploads)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Authentication](#authentication)
  * [Resource Management](#resource-management)
  * [Debugging](#debugging)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add Unified-python-sdk
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install Unified-python-sdk
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add Unified-python-sdk
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from Unified-python-sdk python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "Unified-python-sdk",
# ]
# ///

from unified_python_sdk import UnifiedTo

sdk = UnifiedTo(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    })

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime

async def main():

    async with UnifiedTo(
        security=shared.Security(
            jwt="<YOUR_API_KEY_HERE>",
        ),
    ) as unified_to:

        res = await unified_to.accounting.create_accounting_account_async(request={
            "accounting_account": {
                "balance": 12092.0,
                "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
                "currency": "CAD",
                "customer_defined_code": "6170",
                "description": "Comedo vilitas harum cupiditate animus quo iste.",
                "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
                "is_payable": False,
                "metadata": [],
                "name": "Savings Account",
                "status": shared.Status.ARCHIVED,
                "taxonomy": [
                    {
                        "original_type": "peccatus",
                        "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                        "value": "vesper",
                    },
                ],
                "type": shared.Type.ACCOUNTS_RECEIVABLE,
                "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
            },
            "connection_id": "<id>",
        })

        assert res.accounting_account is not None

        # Handle response
        print(res.accounting_account)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Account](docs/sdks/account/README.md)

* [create_accounting_account](docs/sdks/account/README.md#create_accounting_account) - Create an account
* [get_accounting_account](docs/sdks/account/README.md#get_accounting_account) - Retrieve an account
* [list_accounting_accounts](docs/sdks/account/README.md#list_accounting_accounts) - List all accounts
* [patch_accounting_account](docs/sdks/account/README.md#patch_accounting_account) - Update an account
* [remove_accounting_account](docs/sdks/account/README.md#remove_accounting_account) - Remove an account
* [update_accounting_account](docs/sdks/account/README.md#update_accounting_account) - Update an account

### [Accounting](docs/sdks/accounting/README.md)

* [create_accounting_account](docs/sdks/accounting/README.md#create_accounting_account) - Create an account
* [create_accounting_bankfeedaccount](docs/sdks/accounting/README.md#create_accounting_bankfeedaccount) - Create a bankfeedaccount
* [create_accounting_bankfeedtransaction](docs/sdks/accounting/README.md#create_accounting_bankfeedtransaction) - Create a bankfeedtransaction
* [create_accounting_bill](docs/sdks/accounting/README.md#create_accounting_bill) - Create a bill
* [create_accounting_category](docs/sdks/accounting/README.md#create_accounting_category) - Create a category
* [create_accounting_contact](docs/sdks/accounting/README.md#create_accounting_contact) - Create a contact
* [create_accounting_creditmemo](docs/sdks/accounting/README.md#create_accounting_creditmemo) - Create a creditmemo
* [create_accounting_expense](docs/sdks/accounting/README.md#create_accounting_expense) - Create an expense
* [create_accounting_expensereport](docs/sdks/accounting/README.md#create_accounting_expensereport) - Create an expensereport
* [create_accounting_invoice](docs/sdks/accounting/README.md#create_accounting_invoice) - Create an invoice
* [create_accounting_journal](docs/sdks/accounting/README.md#create_accounting_journal) - Create a journal
* [~~create_accounting_order~~](docs/sdks/accounting/README.md#create_accounting_order) - Create an order :warning: **Deprecated**
* [create_accounting_paymentterm](docs/sdks/accounting/README.md#create_accounting_paymentterm) - Create a paymentterm
* [create_accounting_project](docs/sdks/accounting/README.md#create_accounting_project) - Create a project
* [create_accounting_purchaseorder](docs/sdks/accounting/README.md#create_accounting_purchaseorder) - Create a purchaseorder
* [create_accounting_quote](docs/sdks/accounting/README.md#create_accounting_quote) - Create a quote
* [create_accounting_salesorder](docs/sdks/accounting/README.md#create_accounting_salesorder) - Create a salesorder
* [create_accounting_taxrate](docs/sdks/accounting/README.md#create_accounting_taxrate) - Create a taxrate
* [create_accounting_transaction](docs/sdks/accounting/README.md#create_accounting_transaction) - Create a transaction
* [create_accounting_vendorcredit](docs/sdks/accounting/README.md#create_accounting_vendorcredit) - Create a vendorcredit
* [get_accounting_account](docs/sdks/accounting/README.md#get_accounting_account) - Retrieve an account
* [get_accounting_agedpayable](docs/sdks/accounting/README.md#get_accounting_agedpayable) - Retrieve an agedpayable
* [get_accounting_agedreceivable](docs/sdks/accounting/README.md#get_accounting_agedreceivable) - Retrieve an agedreceivable
* [get_accounting_balancesheet](docs/sdks/accounting/README.md#get_accounting_balancesheet) - Retrieve a balancesheet
* [get_accounting_bankfeedaccount](docs/sdks/accounting/README.md#get_accounting_bankfeedaccount) - Retrieve a bankfeedaccount
* [get_accounting_bankfeedtransaction](docs/sdks/accounting/README.md#get_accounting_bankfeedtransaction) - Retrieve a bankfeedtransaction
* [get_accounting_bill](docs/sdks/accounting/README.md#get_accounting_bill) - Retrieve a bill
* [get_accounting_cashflow](docs/sdks/accounting/README.md#get_accounting_cashflow) - Retrieve a cashflow
* [get_accounting_category](docs/sdks/accounting/README.md#get_accounting_category) - Retrieve a category
* [get_accounting_contact](docs/sdks/accounting/README.md#get_accounting_contact) - Retrieve a contact
* [get_accounting_creditmemo](docs/sdks/accounting/README.md#get_accounting_creditmemo) - Retrieve a creditmemo
* [get_accounting_expense](docs/sdks/accounting/README.md#get_accounting_expense) - Retrieve an expense
* [get_accounting_expensereport](docs/sdks/accounting/README.md#get_accounting_expensereport) - Retrieve an expensereport
* [get_accounting_invoice](docs/sdks/accounting/README.md#get_accounting_invoice) - Retrieve an invoice
* [get_accounting_journal](docs/sdks/accounting/README.md#get_accounting_journal) - Retrieve a journal
* [~~get_accounting_order~~](docs/sdks/accounting/README.md#get_accounting_order) - Retrieve an order :warning: **Deprecated**
* [get_accounting_organization](docs/sdks/accounting/README.md#get_accounting_organization) - Retrieve an organization
* [get_accounting_paymentterm](docs/sdks/accounting/README.md#get_accounting_paymentterm) - Retrieve a paymentterm
* [get_accounting_profitloss](docs/sdks/accounting/README.md#get_accounting_profitloss) - Retrieve a profitloss
* [get_accounting_project](docs/sdks/accounting/README.md#get_accounting_project) - Retrieve a project
* [get_accounting_purchaseorder](docs/sdks/accounting/README.md#get_accounting_purchaseorder) - Retrieve a purchaseorder
* [get_accounting_purchasereceipt](docs/sdks/accounting/README.md#get_accounting_purchasereceipt) - Retrieve a purchasereceipt
* [get_accounting_quote](docs/sdks/accounting/README.md#get_accounting_quote) - Retrieve a quote
* [get_accounting_salesorder](docs/sdks/accounting/README.md#get_accounting_salesorder) - Retrieve a salesorder
* [get_accounting_salesreceipt](docs/sdks/accounting/README.md#get_accounting_salesreceipt) - Retrieve a salesreceipt
* [get_accounting_taxrate](docs/sdks/accounting/README.md#get_accounting_taxrate) - Retrieve a taxrate
* [get_accounting_transaction](docs/sdks/accounting/README.md#get_accounting_transaction) - Retrieve a transaction
* [get_accounting_trialbalance](docs/sdks/accounting/README.md#get_accounting_trialbalance) - Retrieve a trialbalance
* [get_accounting_vendorcredit](docs/sdks/accounting/README.md#get_accounting_vendorcredit) - Retrieve a vendorcredit
* [list_accounting_accounts](docs/sdks/accounting/README.md#list_accounting_accounts) - List all accounts
* [list_accounting_agedpayables](docs/sdks/accounting/README.md#list_accounting_agedpayables) - List all agedpayables
* [list_accounting_agedreceivables](docs/sdks/accounting/README.md#list_accounting_agedreceivables) - List all agedreceivables
* [list_accounting_balancesheets](docs/sdks/accounting/README.md#list_accounting_balancesheets) - List all balancesheets
* [list_accounting_bankfeedaccounts](docs/sdks/accounting/README.md#list_accounting_bankfeedaccounts) - List all bankfeedaccounts
* [list_accounting_bankfeedtransactions](docs/sdks/accounting/README.md#list_accounting_bankfeedtransactions) - List all bankfeedtransactions
* [list_accounting_bills](docs/sdks/accounting/README.md#list_accounting_bills) - List all bills
* [list_accounting_cashflows](docs/sdks/accounting/README.md#list_accounting_cashflows) - List all cashflows
* [list_accounting_categories](docs/sdks/accounting/README.md#list_accounting_categories) - List all categories
* [list_accounting_contacts](docs/sdks/accounting/README.md#list_accounting_contacts) - List all contacts
* [list_accounting_creditmemoes](docs/sdks/accounting/README.md#list_accounting_creditmemoes) - List all creditmemoes
* [list_accounting_expensereports](docs/sdks/accounting/README.md#list_accounting_expensereports) - List all expensereports
* [list_accounting_expenses](docs/sdks/accounting/README.md#list_accounting_expenses) - List all expenses
* [list_accounting_invoices](docs/sdks/accounting/README.md#list_accounting_invoices) - List all invoices
* [list_accounting_journals](docs/sdks/accounting/README.md#list_accounting_journals) - List all journals
* [~~list_accounting_orders~~](docs/sdks/accounting/README.md#list_accounting_orders) - List all orders :warning: **Deprecated**
* [list_accounting_organizations](docs/sdks/accounting/README.md#list_accounting_organizations) - List all organizations
* [list_accounting_paymentterms](docs/sdks/accounting/README.md#list_accounting_paymentterms) - List all paymentterms
* [list_accounting_profitlosses](docs/sdks/accounting/README.md#list_accounting_profitlosses) - List all profitlosses
* [list_accounting_projects](docs/sdks/accounting/README.md#list_accounting_projects) - List all projects
* [list_accounting_purchaseorders](docs/sdks/accounting/README.md#list_accounting_purchaseorders) - List all purchaseorders
* [list_accounting_purchasereceipts](docs/sdks/accounting/README.md#list_accounting_purchasereceipts) - List all purchasereceipts
* [list_accounting_quotes](docs/sdks/accounting/README.md#list_accounting_quotes) - List all quotes
* [list_accounting_salesorders](docs/sdks/accounting/README.md#list_accounting_salesorders) - List all salesorders
* [list_accounting_salesreceipts](docs/sdks/accounting/README.md#list_accounting_salesreceipts) - List all salesreceipts
* [list_accounting_taxrates](docs/sdks/accounting/README.md#list_accounting_taxrates) - List all taxrates
* [list_accounting_transactions](docs/sdks/accounting/README.md#list_accounting_transactions) - List all transactions
* [list_accounting_trialbalances](docs/sdks/accounting/README.md#list_accounting_trialbalances) - List all trialbalances
* [list_accounting_vendorcredits](docs/sdks/accounting/README.md#list_accounting_vendorcredits) - List all vendorcredits
* [patch_accounting_account](docs/sdks/accounting/README.md#patch_accounting_account) - Update an account
* [patch_accounting_bankfeedaccount](docs/sdks/accounting/README.md#patch_accounting_bankfeedaccount) - Update a bankfeedaccount
* [patch_accounting_bankfeedtransaction](docs/sdks/accounting/README.md#patch_accounting_bankfeedtransaction) - Update a bankfeedtransaction
* [patch_accounting_bill](docs/sdks/accounting/README.md#patch_accounting_bill) - Update a bill
* [patch_accounting_category](docs/sdks/accounting/README.md#patch_accounting_category) - Update a category
* [patch_accounting_contact](docs/sdks/accounting/README.md#patch_accounting_contact) - Update a contact
* [patch_accounting_creditmemo](docs/sdks/accounting/README.md#patch_accounting_creditmemo) - Update a creditmemo
* [patch_accounting_expense](docs/sdks/accounting/README.md#patch_accounting_expense) - Update an expense
* [patch_accounting_expensereport](docs/sdks/accounting/README.md#patch_accounting_expensereport) - Update an expensereport
* [patch_accounting_invoice](docs/sdks/accounting/README.md#patch_accounting_invoice) - Update an invoice
* [patch_accounting_journal](docs/sdks/accounting/README.md#patch_accounting_journal) - Update a journal
* [~~patch_accounting_order~~](docs/sdks/accounting/README.md#patch_accounting_order) - Update an order :warning: **Deprecated**
* [patch_accounting_paymentterm](docs/sdks/accounting/README.md#patch_accounting_paymentterm) - Update a paymentterm
* [patch_accounting_project](docs/sdks/accounting/README.md#patch_accounting_project) - Update a project
* [patch_accounting_purchaseorder](docs/sdks/accounting/README.md#patch_accounting_purchaseorder) - Update a purchaseorder
* [patch_accounting_quote](docs/sdks/accounting/README.md#patch_accounting_quote) - Update a quote
* [patch_accounting_salesorder](docs/sdks/accounting/README.md#patch_accounting_salesorder) - Update a salesorder
* [patch_accounting_taxrate](docs/sdks/accounting/README.md#patch_accounting_taxrate) - Update a taxrate
* [patch_accounting_transaction](docs/sdks/accounting/README.md#patch_accounting_transaction) - Update a transaction
* [patch_accounting_vendorcredit](docs/sdks/accounting/README.md#patch_accounting_vendorcredit) - Update a vendorcredit
* [remove_accounting_account](docs/sdks/accounting/README.md#remove_accounting_account) - Remove an account
* [remove_accounting_bankfeedaccount](docs/sdks/accounting/README.md#remove_accounting_bankfeedaccount) - Remove a bankfeedaccount
* [remove_accounting_bankfeedtransaction](docs/sdks/accounting/README.md#remove_accounting_bankfeedtransaction) - Remove a bankfeedtransaction
* [remove_accounting_bill](docs/sdks/accounting/README.md#remove_accounting_bill) - Remove a bill
* [remove_accounting_category](docs/sdks/accounting/README.md#remove_accounting_category) - Remove a category
* [remove_accounting_contact](docs/sdks/accounting/README.md#remove_accounting_contact) - Remove a contact
* [remove_accounting_creditmemo](docs/sdks/accounting/README.md#remove_accounting_creditmemo) - Remove a creditmemo
* [remove_accounting_expense](docs/sdks/accounting/README.md#remove_accounting_expense) - Remove an expense
* [remove_accounting_expensereport](docs/sdks/accounting/README.md#remove_accounting_expensereport) - Remove an expensereport
* [remove_accounting_invoice](docs/sdks/accounting/README.md#remove_accounting_invoice) - Remove an invoice
* [remove_accounting_journal](docs/sdks/accounting/README.md#remove_accounting_journal) - Remove a journal
* [~~remove_accounting_order~~](docs/sdks/accounting/README.md#remove_accounting_order) - Remove an order :warning: **Deprecated**
* [remove_accounting_paymentterm](docs/sdks/accounting/README.md#remove_accounting_paymentterm) - Remove a paymentterm
* [remove_accounting_project](docs/sdks/accounting/README.md#remove_accounting_project) - Remove a project
* [remove_accounting_purchaseorder](docs/sdks/accounting/README.md#remove_accounting_purchaseorder) - Remove a purchaseorder
* [remove_accounting_quote](docs/sdks/accounting/README.md#remove_accounting_quote) - Remove a quote
* [remove_accounting_salesorder](docs/sdks/accounting/README.md#remove_accounting_salesorder) - Remove a salesorder
* [remove_accounting_taxrate](docs/sdks/accounting/README.md#remove_accounting_taxrate) - Remove a taxrate
* [remove_accounting_transaction](docs/sdks/accounting/README.md#remove_accounting_transaction) - Remove a transaction
* [remove_accounting_vendorcredit](docs/sdks/accounting/README.md#remove_accounting_vendorcredit) - Remove a vendorcredit
* [update_accounting_account](docs/sdks/accounting/README.md#update_accounting_account) - Update an account
* [update_accounting_bankfeedaccount](docs/sdks/accounting/README.md#update_accounting_bankfeedaccount) - Update a bankfeedaccount
* [update_accounting_bankfeedtransaction](docs/sdks/accounting/README.md#update_accounting_bankfeedtransaction) - Update a bankfeedtransaction
* [update_accounting_bill](docs/sdks/accounting/README.md#update_accounting_bill) - Update a bill
* [update_accounting_category](docs/sdks/accounting/README.md#update_accounting_category) - Update a category
* [update_accounting_contact](docs/sdks/accounting/README.md#update_accounting_contact) - Update a contact
* [update_accounting_creditmemo](docs/sdks/accounting/README.md#update_accounting_creditmemo) - Update a creditmemo
* [update_accounting_expense](docs/sdks/accounting/README.md#update_accounting_expense) - Update an expense
* [update_accounting_expensereport](docs/sdks/accounting/README.md#update_accounting_expensereport) - Update an expensereport
* [update_accounting_invoice](docs/sdks/accounting/README.md#update_accounting_invoice) - Update an invoice
* [update_accounting_journal](docs/sdks/accounting/README.md#update_accounting_journal) - Update a journal
* [~~update_accounting_order~~](docs/sdks/accounting/README.md#update_accounting_order) - Update an order :warning: **Deprecated**
* [update_accounting_paymentterm](docs/sdks/accounting/README.md#update_accounting_paymentterm) - Update a paymentterm
* [update_accounting_project](docs/sdks/accounting/README.md#update_accounting_project) - Update a project
* [update_accounting_purchaseorder](docs/sdks/accounting/README.md#update_accounting_purchaseorder) - Update a purchaseorder
* [update_accounting_quote](docs/sdks/accounting/README.md#update_accounting_quote) - Update a quote
* [update_accounting_salesorder](docs/sdks/accounting/README.md#update_accounting_salesorder) - Update a salesorder
* [update_accounting_taxrate](docs/sdks/accounting/README.md#update_accounting_taxrate) - Update a taxrate
* [update_accounting_transaction](docs/sdks/accounting/README.md#update_accounting_transaction) - Update a transaction
* [update_accounting_vendorcredit](docs/sdks/accounting/README.md#update_accounting_vendorcredit) - Update a vendorcredit

### [Action](docs/sdks/action/README.md)

* [create_qms_action](docs/sdks/action/README.md#create_qms_action) - Create an action
* [get_qms_action](docs/sdks/action/README.md#get_qms_action) - Retrieve an action
* [list_qms_actions](docs/sdks/action/README.md#list_qms_actions) - List all actions
* [patch_qms_action](docs/sdks/action/README.md#patch_qms_action) - Update an action
* [update_qms_action](docs/sdks/action/README.md#update_qms_action) - Update an action

### [Activation](docs/sdks/activation/README.md)

* [create_cdp_activation](docs/sdks/activation/README.md#create_cdp_activation) - Create an activation
* [get_cdp_activation](docs/sdks/activation/README.md#get_cdp_activation) - Retrieve an activation
* [list_cdp_activations](docs/sdks/activation/README.md#list_cdp_activations) - List all activations
* [patch_cdp_activation](docs/sdks/activation/README.md#patch_cdp_activation) - Update an activation
* [remove_cdp_activation](docs/sdks/activation/README.md#remove_cdp_activation) - Remove an activation
* [update_cdp_activation](docs/sdks/activation/README.md#update_cdp_activation) - Update an activation

### [Activity](docs/sdks/activity/README.md)

* [create_ats_activity](docs/sdks/activity/README.md#create_ats_activity) - Create an activity
* [create_lms_activity](docs/sdks/activity/README.md#create_lms_activity) - Create an activity
* [get_ats_activity](docs/sdks/activity/README.md#get_ats_activity) - Retrieve an activity
* [get_clubs_activity](docs/sdks/activity/README.md#get_clubs_activity) - Retrieve an activity
* [get_lms_activity](docs/sdks/activity/README.md#get_lms_activity) - Retrieve an activity
* [list_ats_activities](docs/sdks/activity/README.md#list_ats_activities) - List all activities
* [list_clubs_activities](docs/sdks/activity/README.md#list_clubs_activities) - List all activities
* [list_lms_activities](docs/sdks/activity/README.md#list_lms_activities) - List all activities
* [patch_ats_activity](docs/sdks/activity/README.md#patch_ats_activity) - Update an activity
* [patch_lms_activity](docs/sdks/activity/README.md#patch_lms_activity) - Update an activity
* [remove_ats_activity](docs/sdks/activity/README.md#remove_ats_activity) - Remove an activity
* [remove_lms_activity](docs/sdks/activity/README.md#remove_lms_activity) - Remove an activity
* [update_ats_activity](docs/sdks/activity/README.md#update_ats_activity) - Update an activity
* [update_lms_activity](docs/sdks/activity/README.md#update_lms_activity) - Update an activity

### [Ad](docs/sdks/ad/README.md)

* [create_ads_ad](docs/sdks/ad/README.md#create_ads_ad) - Create an ad
* [get_ads_ad](docs/sdks/ad/README.md#get_ads_ad) - Retrieve an ad
* [list_ads_ads](docs/sdks/ad/README.md#list_ads_ads) - List all ads
* [patch_ads_ad](docs/sdks/ad/README.md#patch_ads_ad) - Update an ad
* [remove_ads_ad](docs/sdks/ad/README.md#remove_ads_ad) - Remove an ad
* [update_ads_ad](docs/sdks/ad/README.md#update_ads_ad) - Update an ad

### [Ads](docs/sdks/ads/README.md)

* [create_ads_ad](docs/sdks/ads/README.md#create_ads_ad) - Create an ad
* [create_ads_asset](docs/sdks/ads/README.md#create_ads_asset) - Create an asset
* [create_ads_audience](docs/sdks/ads/README.md#create_ads_audience) - Create an audience
* [create_ads_audiencemember](docs/sdks/ads/README.md#create_ads_audiencemember) - Create an audiencemember
* [create_ads_campaign](docs/sdks/ads/README.md#create_ads_campaign) - Create a campaign
* [create_ads_conversion](docs/sdks/ads/README.md#create_ads_conversion) - Create a conversion
* [create_ads_conversionevent](docs/sdks/ads/README.md#create_ads_conversionevent) - Create a conversionevent
* [create_ads_creative](docs/sdks/ads/README.md#create_ads_creative) - Create a creative
* [create_ads_group](docs/sdks/ads/README.md#create_ads_group) - Create a group
* [create_ads_insertionorder](docs/sdks/ads/README.md#create_ads_insertionorder) - Create an insertionorder
* [create_ads_keyword](docs/sdks/ads/README.md#create_ads_keyword) - Create a keyword
* [create_ads_organization](docs/sdks/ads/README.md#create_ads_organization) - Create an organization
* [get_ads_ad](docs/sdks/ads/README.md#get_ads_ad) - Retrieve an ad
* [get_ads_asset](docs/sdks/ads/README.md#get_ads_asset) - Retrieve an asset
* [get_ads_audience](docs/sdks/ads/README.md#get_ads_audience) - Retrieve an audience
* [get_ads_campaign](docs/sdks/ads/README.md#get_ads_campaign) - Retrieve a campaign
* [get_ads_conversion](docs/sdks/ads/README.md#get_ads_conversion) - Retrieve a conversion
* [get_ads_creative](docs/sdks/ads/README.md#get_ads_creative) - Retrieve a creative
* [get_ads_group](docs/sdks/ads/README.md#get_ads_group) - Retrieve a group
* [get_ads_insertionorder](docs/sdks/ads/README.md#get_ads_insertionorder) - Retrieve an insertionorder
* [get_ads_inventory](docs/sdks/ads/README.md#get_ads_inventory) - Retrieve an inventory
* [get_ads_keyword](docs/sdks/ads/README.md#get_ads_keyword) - Retrieve a keyword
* [get_ads_organization](docs/sdks/ads/README.md#get_ads_organization) - Retrieve an organization
* [get_ads_promoted](docs/sdks/ads/README.md#get_ads_promoted) - Retrieve a promoted
* [get_ads_target](docs/sdks/ads/README.md#get_ads_target) - Retrieve a target
* [list_ads_ads](docs/sdks/ads/README.md#list_ads_ads) - List all ads
* [list_ads_assets](docs/sdks/ads/README.md#list_ads_assets) - List all assets
* [list_ads_audiences](docs/sdks/ads/README.md#list_ads_audiences) - List all audiences
* [list_ads_campaigns](docs/sdks/ads/README.md#list_ads_campaigns) - List all campaigns
* [list_ads_conversions](docs/sdks/ads/README.md#list_ads_conversions) - List all conversions
* [list_ads_creatives](docs/sdks/ads/README.md#list_ads_creatives) - List all creatives
* [list_ads_groups](docs/sdks/ads/README.md#list_ads_groups) - List all groups
* [list_ads_insertionorders](docs/sdks/ads/README.md#list_ads_insertionorders) - List all insertionorders
* [list_ads_inventories](docs/sdks/ads/README.md#list_ads_inventories) - List all inventories
* [list_ads_keywords](docs/sdks/ads/README.md#list_ads_keywords) - List all keywords
* [list_ads_organizations](docs/sdks/ads/README.md#list_ads_organizations) - List all organizations
* [list_ads_promoteds](docs/sdks/ads/README.md#list_ads_promoteds) - List all promoteds
* [list_ads_reports](docs/sdks/ads/README.md#list_ads_reports) - List all reports
* [list_ads_targets](docs/sdks/ads/README.md#list_ads_targets) - List all targets
* [patch_ads_ad](docs/sdks/ads/README.md#patch_ads_ad) - Update an ad
* [patch_ads_asset](docs/sdks/ads/README.md#patch_ads_asset) - Update an asset
* [patch_ads_audience](docs/sdks/ads/README.md#patch_ads_audience) - Update an audience
* [patch_ads_campaign](docs/sdks/ads/README.md#patch_ads_campaign) - Update a campaign
* [patch_ads_conversion](docs/sdks/ads/README.md#patch_ads_conversion) - Update a conversion
* [patch_ads_creative](docs/sdks/ads/README.md#patch_ads_creative) - Update a creative
* [patch_ads_group](docs/sdks/ads/README.md#patch_ads_group) - Update a group
* [patch_ads_insertionorder](docs/sdks/ads/README.md#patch_ads_insertionorder) - Update an insertionorder
* [patch_ads_keyword](docs/sdks/ads/README.md#patch_ads_keyword) - Update a keyword
* [patch_ads_organization](docs/sdks/ads/README.md#patch_ads_organization) - Update an organization
* [remove_ads_ad](docs/sdks/ads/README.md#remove_ads_ad) - Remove an ad
* [remove_ads_audience](docs/sdks/ads/README.md#remove_ads_audience) - Remove an audience
* [remove_ads_campaign](docs/sdks/ads/README.md#remove_ads_campaign) - Remove a campaign
* [remove_ads_conversion](docs/sdks/ads/README.md#remove_ads_conversion) - Remove a conversion
* [remove_ads_creative](docs/sdks/ads/README.md#remove_ads_creative) - Remove a creative
* [remove_ads_group](docs/sdks/ads/README.md#remove_ads_group) - Remove a group
* [remove_ads_insertionorder](docs/sdks/ads/README.md#remove_ads_insertionorder) - Remove an insertionorder
* [remove_ads_keyword](docs/sdks/ads/README.md#remove_ads_keyword) - Remove a keyword
* [remove_ads_organization](docs/sdks/ads/README.md#remove_ads_organization) - Remove an organization
* [update_ads_ad](docs/sdks/ads/README.md#update_ads_ad) - Update an ad
* [update_ads_asset](docs/sdks/ads/README.md#update_ads_asset) - Update an asset
* [update_ads_audience](docs/sdks/ads/README.md#update_ads_audience) - Update an audience
* [update_ads_campaign](docs/sdks/ads/README.md#update_ads_campaign) - Update a campaign
* [update_ads_conversion](docs/sdks/ads/README.md#update_ads_conversion) - Update a conversion
* [update_ads_creative](docs/sdks/ads/README.md#update_ads_creative) - Update a creative
* [update_ads_group](docs/sdks/ads/README.md#update_ads_group) - Update a group
* [update_ads_insertionorder](docs/sdks/ads/README.md#update_ads_insertionorder) - Update an insertionorder
* [update_ads_keyword](docs/sdks/ads/README.md#update_ads_keyword) - Update a keyword
* [update_ads_organization](docs/sdks/ads/README.md#update_ads_organization) - Update an organization

### [Affiliate](docs/sdks/affiliate/README.md)

* [create_affiliate_partner](docs/sdks/affiliate/README.md#create_affiliate_partner) - Create a partner
* [create_affiliate_program](docs/sdks/affiliate/README.md#create_affiliate_program) - Create a program
* [get_affiliate_conversion](docs/sdks/affiliate/README.md#get_affiliate_conversion) - Retrieve a conversion
* [get_affiliate_partner](docs/sdks/affiliate/README.md#get_affiliate_partner) - Retrieve a partner
* [get_affiliate_program](docs/sdks/affiliate/README.md#get_affiliate_program) - Retrieve a program
* [list_affiliate_conversions](docs/sdks/affiliate/README.md#list_affiliate_conversions) - List all conversions
* [list_affiliate_partners](docs/sdks/affiliate/README.md#list_affiliate_partners) - List all partners
* [list_affiliate_programs](docs/sdks/affiliate/README.md#list_affiliate_programs) - List all programs
* [list_affiliate_reports](docs/sdks/affiliate/README.md#list_affiliate_reports) - List all reports
* [patch_affiliate_partner](docs/sdks/affiliate/README.md#patch_affiliate_partner) - Update a partner
* [patch_affiliate_program](docs/sdks/affiliate/README.md#patch_affiliate_program) - Update a program
* [remove_affiliate_partner](docs/sdks/affiliate/README.md#remove_affiliate_partner) - Remove a partner
* [remove_affiliate_program](docs/sdks/affiliate/README.md#remove_affiliate_program) - Remove a program
* [update_affiliate_partner](docs/sdks/affiliate/README.md#update_affiliate_partner) - Update a partner
* [update_affiliate_program](docs/sdks/affiliate/README.md#update_affiliate_program) - Update a program

### [Agedpayable](docs/sdks/agedpayable/README.md)

* [get_accounting_agedpayable](docs/sdks/agedpayable/README.md#get_accounting_agedpayable) - Retrieve an agedpayable
* [list_accounting_agedpayables](docs/sdks/agedpayable/README.md#list_accounting_agedpayables) - List all agedpayables

### [Agedreceivable](docs/sdks/agedreceivable/README.md)

* [get_accounting_agedreceivable](docs/sdks/agedreceivable/README.md#get_accounting_agedreceivable) - Retrieve an agedreceivable
* [list_accounting_agedreceivables](docs/sdks/agedreceivable/README.md#list_accounting_agedreceivables) - List all agedreceivables

### [Agent](docs/sdks/agent/README.md)

* [create_genai_agent](docs/sdks/agent/README.md#create_genai_agent) - Create an agent
* [get_genai_agent](docs/sdks/agent/README.md#get_genai_agent) - Retrieve an agent
* [list_genai_agents](docs/sdks/agent/README.md#list_genai_agents) - List all agents
* [patch_genai_agent](docs/sdks/agent/README.md#patch_genai_agent) - Update an agent
* [remove_genai_agent](docs/sdks/agent/README.md#remove_genai_agent) - Remove an agent
* [update_genai_agent](docs/sdks/agent/README.md#update_genai_agent) - Update an agent

### [Allergy](docs/sdks/allergy/README.md)

* [get_healthcare_allergy](docs/sdks/allergy/README.md#get_healthcare_allergy) - Retrieve an allergy
* [list_healthcare_allergies](docs/sdks/allergy/README.md#list_healthcare_allergies) - List all allergies

### [Allergyintolerance](docs/sdks/allergyintolerance/README.md)

* [get_fhir_allergyintolerance](docs/sdks/allergyintolerance/README.md#get_fhir_allergyintolerance) - Read a AllergyIntolerance
* [list_fhir_allergyintolerances](docs/sdks/allergyintolerance/README.md#list_fhir_allergyintolerances) - Search AllergyIntolerance resources

### [Analytics](docs/sdks/analytics/README.md)

* [create_analytics_event](docs/sdks/analytics/README.md#create_analytics_event) - Create an event
* [create_analytics_property](docs/sdks/analytics/README.md#create_analytics_property) - Create a property
* [create_analytics_visitor](docs/sdks/analytics/README.md#create_analytics_visitor) - Create a visitor
* [get_analytics_event](docs/sdks/analytics/README.md#get_analytics_event) - Retrieve an event
* [get_analytics_property](docs/sdks/analytics/README.md#get_analytics_property) - Retrieve a property
* [get_analytics_session](docs/sdks/analytics/README.md#get_analytics_session) - Retrieve a session
* [get_analytics_visitor](docs/sdks/analytics/README.md#get_analytics_visitor) - Retrieve a visitor
* [list_analytics_events](docs/sdks/analytics/README.md#list_analytics_events) - List all events
* [list_analytics_properties](docs/sdks/analytics/README.md#list_analytics_properties) - List all properties
* [list_analytics_reports](docs/sdks/analytics/README.md#list_analytics_reports) - List all reports
* [list_analytics_sessions](docs/sdks/analytics/README.md#list_analytics_sessions) - List all sessions
* [list_analytics_visitors](docs/sdks/analytics/README.md#list_analytics_visitors) - List all visitors
* [patch_analytics_property](docs/sdks/analytics/README.md#patch_analytics_property) - Update a property
* [patch_analytics_visitor](docs/sdks/analytics/README.md#patch_analytics_visitor) - Update a visitor
* [remove_analytics_property](docs/sdks/analytics/README.md#remove_analytics_property) - Remove a property
* [remove_analytics_visitor](docs/sdks/analytics/README.md#remove_analytics_visitor) - Remove a visitor
* [update_analytics_property](docs/sdks/analytics/README.md#update_analytics_property) - Update a property
* [update_analytics_visitor](docs/sdks/analytics/README.md#update_analytics_visitor) - Update a visitor

### [Apicall](docs/sdks/apicall/README.md)

* [get_unified_apicall](docs/sdks/apicall/README.md#get_unified_apicall) - Retrieve specific API Call by its ID
* [list_unified_apicalls](docs/sdks/apicall/README.md#list_unified_apicalls) - Returns API Calls
* [list_unified_apicallusages](docs/sdks/apicall/README.md#list_unified_apicallusages) - Returns API call usage

### [Application](docs/sdks/application/README.md)

* [create_ats_application](docs/sdks/application/README.md#create_ats_application) - Create an application
* [get_ats_application](docs/sdks/application/README.md#get_ats_application) - Retrieve an application
* [list_ats_applications](docs/sdks/application/README.md#list_ats_applications) - List all applications
* [patch_ats_application](docs/sdks/application/README.md#patch_ats_application) - Update an application
* [remove_ats_application](docs/sdks/application/README.md#remove_ats_application) - Remove an application
* [update_ats_application](docs/sdks/application/README.md#update_ats_application) - Update an application

### [Applicationstatus](docs/sdks/applicationstatus/README.md)

* [get_ats_applicationstatus](docs/sdks/applicationstatus/README.md#get_ats_applicationstatus) - Retrieve an applicationstatus
* [list_ats_applicationstatuses](docs/sdks/applicationstatus/README.md#list_ats_applicationstatuses) - List all applicationstatuses

### [Appointment](docs/sdks/appointment/README.md)

* [create_dms_appointment](docs/sdks/appointment/README.md#create_dms_appointment) - Create an appointment
* [create_healthcare_appointment](docs/sdks/appointment/README.md#create_healthcare_appointment) - Create an appointment
* [get_dms_appointment](docs/sdks/appointment/README.md#get_dms_appointment) - Retrieve an appointment
* [get_fhir_appointment](docs/sdks/appointment/README.md#get_fhir_appointment) - Read a Appointment
* [get_healthcare_appointment](docs/sdks/appointment/README.md#get_healthcare_appointment) - Retrieve an appointment
* [list_dms_appointments](docs/sdks/appointment/README.md#list_dms_appointments) - List all appointments
* [list_fhir_appointments](docs/sdks/appointment/README.md#list_fhir_appointments) - Search Appointment resources
* [list_healthcare_appointments](docs/sdks/appointment/README.md#list_healthcare_appointments) - List all appointments
* [patch_dms_appointment](docs/sdks/appointment/README.md#patch_dms_appointment) - Update an appointment
* [patch_healthcare_appointment](docs/sdks/appointment/README.md#patch_healthcare_appointment) - Update an appointment
* [remove_dms_appointment](docs/sdks/appointment/README.md#remove_dms_appointment) - Remove an appointment
* [remove_healthcare_appointment](docs/sdks/appointment/README.md#remove_healthcare_appointment) - Remove an appointment
* [update_dms_appointment](docs/sdks/appointment/README.md#update_dms_appointment) - Update an appointment
* [update_healthcare_appointment](docs/sdks/appointment/README.md#update_healthcare_appointment) - Update an appointment

### [Assessment](docs/sdks/assessment/README.md)

* [create_assessment_order](docs/sdks/assessment/README.md#create_assessment_order) - Create an order
* [create_assessment_package](docs/sdks/assessment/README.md#create_assessment_package) - Create an assessment package
* [get_assessment_order](docs/sdks/assessment/README.md#get_assessment_order) - Retrieve an order
* [get_assessment_package](docs/sdks/assessment/README.md#get_assessment_package) - Get an assessment package
* [list_assessment_packages](docs/sdks/assessment/README.md#list_assessment_packages) - List assessment packages
* [patch_assessment_order](docs/sdks/assessment/README.md#patch_assessment_order) - Update an order
* [patch_assessment_package](docs/sdks/assessment/README.md#patch_assessment_package) - Update an assessment package
* [remove_assessment_package](docs/sdks/assessment/README.md#remove_assessment_package) - Delete an assessment package
* [update_assessment_order](docs/sdks/assessment/README.md#update_assessment_order) - Update an order
* [update_assessment_package](docs/sdks/assessment/README.md#update_assessment_package) - Update an assessment package

### [Asset](docs/sdks/asset/README.md)

* [create_ads_asset](docs/sdks/asset/README.md#create_ads_asset) - Create an asset
* [get_ads_asset](docs/sdks/asset/README.md#get_ads_asset) - Retrieve an asset
* [list_ads_assets](docs/sdks/asset/README.md#list_ads_assets) - List all assets
* [patch_ads_asset](docs/sdks/asset/README.md#patch_ads_asset) - Update an asset
* [update_ads_asset](docs/sdks/asset/README.md#update_ads_asset) - Update an asset

### [Ats](docs/sdks/ats/README.md)

* [create_ats_activity](docs/sdks/ats/README.md#create_ats_activity) - Create an activity
* [create_ats_application](docs/sdks/ats/README.md#create_ats_application) - Create an application
* [create_ats_candidate](docs/sdks/ats/README.md#create_ats_candidate) - Create a candidate
* [create_ats_company](docs/sdks/ats/README.md#create_ats_company) - Create a company
* [create_ats_document](docs/sdks/ats/README.md#create_ats_document) - Create a document
* [create_ats_interview](docs/sdks/ats/README.md#create_ats_interview) - Create an interview
* [create_ats_job](docs/sdks/ats/README.md#create_ats_job) - Create a job
* [create_ats_scorecard](docs/sdks/ats/README.md#create_ats_scorecard) - Create a scorecard
* [get_ats_activity](docs/sdks/ats/README.md#get_ats_activity) - Retrieve an activity
* [get_ats_application](docs/sdks/ats/README.md#get_ats_application) - Retrieve an application
* [get_ats_applicationstatus](docs/sdks/ats/README.md#get_ats_applicationstatus) - Retrieve an applicationstatus
* [get_ats_candidate](docs/sdks/ats/README.md#get_ats_candidate) - Retrieve a candidate
* [get_ats_company](docs/sdks/ats/README.md#get_ats_company) - Retrieve a company
* [get_ats_document](docs/sdks/ats/README.md#get_ats_document) - Retrieve a document
* [get_ats_interview](docs/sdks/ats/README.md#get_ats_interview) - Retrieve an interview
* [get_ats_job](docs/sdks/ats/README.md#get_ats_job) - Retrieve a job
* [get_ats_scorecard](docs/sdks/ats/README.md#get_ats_scorecard) - Retrieve a scorecard
* [list_ats_activities](docs/sdks/ats/README.md#list_ats_activities) - List all activities
* [list_ats_applications](docs/sdks/ats/README.md#list_ats_applications) - List all applications
* [list_ats_applicationstatuses](docs/sdks/ats/README.md#list_ats_applicationstatuses) - List all applicationstatuses
* [list_ats_candidates](docs/sdks/ats/README.md#list_ats_candidates) - List all candidates
* [list_ats_companies](docs/sdks/ats/README.md#list_ats_companies) - List all companies
* [list_ats_documents](docs/sdks/ats/README.md#list_ats_documents) - List all documents
* [list_ats_interviews](docs/sdks/ats/README.md#list_ats_interviews) - List all interviews
* [list_ats_jobs](docs/sdks/ats/README.md#list_ats_jobs) - List all jobs
* [list_ats_scorecards](docs/sdks/ats/README.md#list_ats_scorecards) - List all scorecards
* [patch_ats_activity](docs/sdks/ats/README.md#patch_ats_activity) - Update an activity
* [patch_ats_application](docs/sdks/ats/README.md#patch_ats_application) - Update an application
* [patch_ats_candidate](docs/sdks/ats/README.md#patch_ats_candidate) - Update a candidate
* [patch_ats_company](docs/sdks/ats/README.md#patch_ats_company) - Update a company
* [patch_ats_document](docs/sdks/ats/README.md#patch_ats_document) - Update a document
* [patch_ats_interview](docs/sdks/ats/README.md#patch_ats_interview) - Update an interview
* [patch_ats_job](docs/sdks/ats/README.md#patch_ats_job) - Update a job
* [patch_ats_scorecard](docs/sdks/ats/README.md#patch_ats_scorecard) - Update a scorecard
* [remove_ats_activity](docs/sdks/ats/README.md#remove_ats_activity) - Remove an activity
* [remove_ats_application](docs/sdks/ats/README.md#remove_ats_application) - Remove an application
* [remove_ats_candidate](docs/sdks/ats/README.md#remove_ats_candidate) - Remove a candidate
* [remove_ats_company](docs/sdks/ats/README.md#remove_ats_company) - Remove a company
* [remove_ats_document](docs/sdks/ats/README.md#remove_ats_document) - Remove a document
* [remove_ats_interview](docs/sdks/ats/README.md#remove_ats_interview) - Remove an interview
* [remove_ats_job](docs/sdks/ats/README.md#remove_ats_job) - Remove a job
* [remove_ats_scorecard](docs/sdks/ats/README.md#remove_ats_scorecard) - Remove a scorecard
* [update_ats_activity](docs/sdks/ats/README.md#update_ats_activity) - Update an activity
* [update_ats_application](docs/sdks/ats/README.md#update_ats_application) - Update an application
* [update_ats_candidate](docs/sdks/ats/README.md#update_ats_candidate) - Update a candidate
* [update_ats_company](docs/sdks/ats/README.md#update_ats_company) - Update a company
* [update_ats_document](docs/sdks/ats/README.md#update_ats_document) - Update a document
* [update_ats_interview](docs/sdks/ats/README.md#update_ats_interview) - Update an interview
* [update_ats_job](docs/sdks/ats/README.md#update_ats_job) - Update a job
* [update_ats_scorecard](docs/sdks/ats/README.md#update_ats_scorecard) - Update a scorecard

### [Attendance](docs/sdks/attendance/README.md)

* [create_hris_attendance](docs/sdks/attendance/README.md#create_hris_attendance) - Create an attendance
* [get_hris_attendance](docs/sdks/attendance/README.md#get_hris_attendance) - Retrieve an attendance
* [list_hris_attendances](docs/sdks/attendance/README.md#list_hris_attendances) - List all attendances
* [patch_hris_attendance](docs/sdks/attendance/README.md#patch_hris_attendance) - Update an attendance
* [remove_hris_attendance](docs/sdks/attendance/README.md#remove_hris_attendance) - Remove an attendance
* [update_hris_attendance](docs/sdks/attendance/README.md#update_hris_attendance) - Update an attendance

### [Audience](docs/sdks/audience/README.md)

* [create_ads_audience](docs/sdks/audience/README.md#create_ads_audience) - Create an audience
* [get_ads_audience](docs/sdks/audience/README.md#get_ads_audience) - Retrieve an audience
* [list_ads_audiences](docs/sdks/audience/README.md#list_ads_audiences) - List all audiences
* [patch_ads_audience](docs/sdks/audience/README.md#patch_ads_audience) - Update an audience
* [remove_ads_audience](docs/sdks/audience/README.md#remove_ads_audience) - Remove an audience
* [update_ads_audience](docs/sdks/audience/README.md#update_ads_audience) - Update an audience

### [Audiencemember](docs/sdks/audiencemember/README.md)

* [create_ads_audiencemember](docs/sdks/audiencemember/README.md#create_ads_audiencemember) - Create an audiencemember

### [Audit](docs/sdks/audit/README.md)

* [create_qms_audit](docs/sdks/audit/README.md#create_qms_audit) - Create an audit
* [get_qms_audit](docs/sdks/audit/README.md#get_qms_audit) - Retrieve an audit
* [list_qms_audits](docs/sdks/audit/README.md#list_qms_audits) - List all audits
* [patch_qms_audit](docs/sdks/audit/README.md#patch_qms_audit) - Update an audit
* [update_qms_audit](docs/sdks/audit/README.md#update_qms_audit) - Update an audit

### [Auth](docs/sdks/auth/README.md)

* [get_unified_integration_auth](docs/sdks/auth/README.md#get_unified_integration_auth) - Authorize or re-authorize a connection
* [get_unified_integration_login](docs/sdks/auth/README.md#get_unified_integration_login) - Sign in a user
* [get_unified_integration_saml](docs/sdks/auth/README.md#get_unified_integration_saml) - Sign in a user via SAML

### [Availability](docs/sdks/availability/README.md)

* [list_commerce_availabilities](docs/sdks/availability/README.md#list_commerce_availabilities) - List all availabilities
* [list_property_availabilities](docs/sdks/availability/README.md#list_property_availabilities) - List all availabilities

### [Balancesheet](docs/sdks/balancesheet/README.md)

* [get_accounting_balancesheet](docs/sdks/balancesheet/README.md#get_accounting_balancesheet) - Retrieve a balancesheet
* [list_accounting_balancesheets](docs/sdks/balancesheet/README.md#list_accounting_balancesheets) - List all balancesheets

### [Bankaccount](docs/sdks/bankaccount/README.md)

* [create_hris_bankaccount](docs/sdks/bankaccount/README.md#create_hris_bankaccount) - Create a bankaccount
* [get_hris_bankaccount](docs/sdks/bankaccount/README.md#get_hris_bankaccount) - Retrieve a bankaccount
* [list_hris_bankaccounts](docs/sdks/bankaccount/README.md#list_hris_bankaccounts) - List all bankaccounts
* [patch_hris_bankaccount](docs/sdks/bankaccount/README.md#patch_hris_bankaccount) - Update a bankaccount
* [remove_hris_bankaccount](docs/sdks/bankaccount/README.md#remove_hris_bankaccount) - Remove a bankaccount
* [update_hris_bankaccount](docs/sdks/bankaccount/README.md#update_hris_bankaccount) - Update a bankaccount

### [Bankfeedaccount](docs/sdks/bankfeedaccount/README.md)

* [create_accounting_bankfeedaccount](docs/sdks/bankfeedaccount/README.md#create_accounting_bankfeedaccount) - Create a bankfeedaccount
* [get_accounting_bankfeedaccount](docs/sdks/bankfeedaccount/README.md#get_accounting_bankfeedaccount) - Retrieve a bankfeedaccount
* [list_accounting_bankfeedaccounts](docs/sdks/bankfeedaccount/README.md#list_accounting_bankfeedaccounts) - List all bankfeedaccounts
* [patch_accounting_bankfeedaccount](docs/sdks/bankfeedaccount/README.md#patch_accounting_bankfeedaccount) - Update a bankfeedaccount
* [remove_accounting_bankfeedaccount](docs/sdks/bankfeedaccount/README.md#remove_accounting_bankfeedaccount) - Remove a bankfeedaccount
* [update_accounting_bankfeedaccount](docs/sdks/bankfeedaccount/README.md#update_accounting_bankfeedaccount) - Update a bankfeedaccount

### [Bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md)

* [create_accounting_bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#create_accounting_bankfeedtransaction) - Create a bankfeedtransaction
* [get_accounting_bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#get_accounting_bankfeedtransaction) - Retrieve a bankfeedtransaction
* [list_accounting_bankfeedtransactions](docs/sdks/bankfeedtransaction/README.md#list_accounting_bankfeedtransactions) - List all bankfeedtransactions
* [patch_accounting_bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#patch_accounting_bankfeedtransaction) - Update a bankfeedtransaction
* [remove_accounting_bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#remove_accounting_bankfeedtransaction) - Remove a bankfeedtransaction
* [update_accounting_bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#update_accounting_bankfeedtransaction) - Update a bankfeedtransaction

### [Benefit](docs/sdks/benefit/README.md)

* [create_hris_benefit](docs/sdks/benefit/README.md#create_hris_benefit) - Create a benefit
* [get_hris_benefit](docs/sdks/benefit/README.md#get_hris_benefit) - Retrieve a benefit
* [list_hris_benefits](docs/sdks/benefit/README.md#list_hris_benefits) - List all benefits
* [patch_hris_benefit](docs/sdks/benefit/README.md#patch_hris_benefit) - Update a benefit
* [remove_hris_benefit](docs/sdks/benefit/README.md#remove_hris_benefit) - Remove a benefit
* [update_hris_benefit](docs/sdks/benefit/README.md#update_hris_benefit) - Update a benefit

### [Bill](docs/sdks/bill/README.md)

* [create_accounting_bill](docs/sdks/bill/README.md#create_accounting_bill) - Create a bill
* [get_accounting_bill](docs/sdks/bill/README.md#get_accounting_bill) - Retrieve a bill
* [list_accounting_bills](docs/sdks/bill/README.md#list_accounting_bills) - List all bills
* [patch_accounting_bill](docs/sdks/bill/README.md#patch_accounting_bill) - Update a bill
* [remove_accounting_bill](docs/sdks/bill/README.md#remove_accounting_bill) - Remove a bill
* [update_accounting_bill](docs/sdks/bill/README.md#update_accounting_bill) - Update a bill

### [Bomline](docs/sdks/bomline/README.md)

* [create_plm_bomline](docs/sdks/bomline/README.md#create_plm_bomline) - Create a bomline
* [get_plm_bomline](docs/sdks/bomline/README.md#get_plm_bomline) - Retrieve a bomline
* [list_plm_bomlines](docs/sdks/bomline/README.md#list_plm_bomlines) - List all bomlines
* [patch_plm_bomline](docs/sdks/bomline/README.md#patch_plm_bomline) - Update a bomline
* [remove_plm_bomline](docs/sdks/bomline/README.md#remove_plm_bomline) - Remove a bomline
* [update_plm_bomline](docs/sdks/bomline/README.md#update_plm_bomline) - Update a bomline

### [Bot](docs/sdks/bot/README.md)

* [create_calendar_bot](docs/sdks/bot/README.md#create_calendar_bot) - Create a bot
* [get_calendar_bot](docs/sdks/bot/README.md#get_calendar_bot) - Retrieve a bot
* [list_calendar_bots](docs/sdks/bot/README.md#list_calendar_bots) - List all bots
* [patch_calendar_bot](docs/sdks/bot/README.md#patch_calendar_bot) - Update a bot
* [remove_calendar_bot](docs/sdks/bot/README.md#remove_calendar_bot) - Remove a bot
* [update_calendar_bot](docs/sdks/bot/README.md#update_calendar_bot) - Update a bot

### [Branch](docs/sdks/branch/README.md)

* [create_repo_branch](docs/sdks/branch/README.md#create_repo_branch) - Create a branch
* [get_repo_branch](docs/sdks/branch/README.md#get_repo_branch) - Retrieve a branch
* [list_repo_branches](docs/sdks/branch/README.md#list_repo_branches) - List all branches
* [patch_repo_branch](docs/sdks/branch/README.md#patch_repo_branch) - Update a branch
* [remove_repo_branch](docs/sdks/branch/README.md#remove_repo_branch) - Remove a branch
* [update_repo_branch](docs/sdks/branch/README.md#update_repo_branch) - Update a branch

### [Building](docs/sdks/building/README.md)

* [create_property_building](docs/sdks/building/README.md#create_property_building) - Create a building
* [get_property_building](docs/sdks/building/README.md#get_property_building) - Retrieve a building
* [list_property_buildings](docs/sdks/building/README.md#list_property_buildings) - List all buildings
* [patch_property_building](docs/sdks/building/README.md#patch_property_building) - Update a building
* [remove_property_building](docs/sdks/building/README.md#remove_property_building) - Remove a building
* [update_property_building](docs/sdks/building/README.md#update_property_building) - Update a building

### [Busy](docs/sdks/busy/README.md)

* [list_calendar_busies](docs/sdks/busy/README.md#list_calendar_busies) - List all busies

### [Calendar](docs/sdks/calendar/README.md)

* [create_calendar_bot](docs/sdks/calendar/README.md#create_calendar_bot) - Create a bot
* [create_calendar_calendar](docs/sdks/calendar/README.md#create_calendar_calendar) - Create a calendar
* [create_calendar_event](docs/sdks/calendar/README.md#create_calendar_event) - Create an event
* [create_calendar_link](docs/sdks/calendar/README.md#create_calendar_link) - Create a link
* [create_calendar_webinar](docs/sdks/calendar/README.md#create_calendar_webinar) - Create a webinar
* [get_calendar_bot](docs/sdks/calendar/README.md#get_calendar_bot) - Retrieve a bot
* [get_calendar_calendar](docs/sdks/calendar/README.md#get_calendar_calendar) - Retrieve a calendar
* [get_calendar_event](docs/sdks/calendar/README.md#get_calendar_event) - Retrieve an event
* [get_calendar_link](docs/sdks/calendar/README.md#get_calendar_link) - Retrieve a link
* [get_calendar_location](docs/sdks/calendar/README.md#get_calendar_location) - Retrieve a location
* [get_calendar_recording](docs/sdks/calendar/README.md#get_calendar_recording) - Retrieve a recording
* [get_calendar_room](docs/sdks/calendar/README.md#get_calendar_room) - Retrieve a room
* [get_calendar_webinar](docs/sdks/calendar/README.md#get_calendar_webinar) - Retrieve a webinar
* [list_calendar_bots](docs/sdks/calendar/README.md#list_calendar_bots) - List all bots
* [list_calendar_busies](docs/sdks/calendar/README.md#list_calendar_busies) - List all busies
* [list_calendar_calendars](docs/sdks/calendar/README.md#list_calendar_calendars) - List all calendars
* [list_calendar_events](docs/sdks/calendar/README.md#list_calendar_events) - List all events
* [list_calendar_links](docs/sdks/calendar/README.md#list_calendar_links) - List all links
* [list_calendar_locations](docs/sdks/calendar/README.md#list_calendar_locations) - List all locations
* [list_calendar_recordings](docs/sdks/calendar/README.md#list_calendar_recordings) - List all recordings
* [list_calendar_rooms](docs/sdks/calendar/README.md#list_calendar_rooms) - List all rooms
* [list_calendar_webinars](docs/sdks/calendar/README.md#list_calendar_webinars) - List all webinars
* [patch_calendar_bot](docs/sdks/calendar/README.md#patch_calendar_bot) - Update a bot
* [patch_calendar_calendar](docs/sdks/calendar/README.md#patch_calendar_calendar) - Update a calendar
* [patch_calendar_event](docs/sdks/calendar/README.md#patch_calendar_event) - Update an event
* [patch_calendar_link](docs/sdks/calendar/README.md#patch_calendar_link) - Update a link
* [patch_calendar_webinar](docs/sdks/calendar/README.md#patch_calendar_webinar) - Update a webinar
* [remove_calendar_bot](docs/sdks/calendar/README.md#remove_calendar_bot) - Remove a bot
* [remove_calendar_calendar](docs/sdks/calendar/README.md#remove_calendar_calendar) - Remove a calendar
* [remove_calendar_event](docs/sdks/calendar/README.md#remove_calendar_event) - Remove an event
* [remove_calendar_link](docs/sdks/calendar/README.md#remove_calendar_link) - Remove a link
* [remove_calendar_webinar](docs/sdks/calendar/README.md#remove_calendar_webinar) - Remove a webinar
* [update_calendar_bot](docs/sdks/calendar/README.md#update_calendar_bot) - Update a bot
* [update_calendar_calendar](docs/sdks/calendar/README.md#update_calendar_calendar) - Update a calendar
* [update_calendar_event](docs/sdks/calendar/README.md#update_calendar_event) - Update an event
* [update_calendar_link](docs/sdks/calendar/README.md#update_calendar_link) - Update a link
* [update_calendar_webinar](docs/sdks/calendar/README.md#update_calendar_webinar) - Update a webinar

### [Call](docs/sdks/call/README.md)

* [create_uc_call](docs/sdks/call/README.md#create_uc_call) - Create a call
* [get_uc_call](docs/sdks/call/README.md#get_uc_call) - Retrieve a call
* [list_uc_calls](docs/sdks/call/README.md#list_uc_calls) - List all calls
* [patch_uc_call](docs/sdks/call/README.md#patch_uc_call) - Update a call
* [update_uc_call](docs/sdks/call/README.md#update_uc_call) - Update a call

### [Campaign](docs/sdks/campaign/README.md)

* [create_ads_campaign](docs/sdks/campaign/README.md#create_ads_campaign) - Create a campaign
* [create_martech_campaign](docs/sdks/campaign/README.md#create_martech_campaign) - Create a campaign
* [get_ads_campaign](docs/sdks/campaign/README.md#get_ads_campaign) - Retrieve a campaign
* [get_martech_campaign](docs/sdks/campaign/README.md#get_martech_campaign) - Retrieve a campaign
* [list_ads_campaigns](docs/sdks/campaign/README.md#list_ads_campaigns) - List all campaigns
* [list_martech_campaigns](docs/sdks/campaign/README.md#list_martech_campaigns) - List all campaigns
* [patch_ads_campaign](docs/sdks/campaign/README.md#patch_ads_campaign) - Update a campaign
* [patch_martech_campaign](docs/sdks/campaign/README.md#patch_martech_campaign) - Update a campaign
* [remove_ads_campaign](docs/sdks/campaign/README.md#remove_ads_campaign) - Remove a campaign
* [remove_martech_campaign](docs/sdks/campaign/README.md#remove_martech_campaign) - Remove a campaign
* [update_ads_campaign](docs/sdks/campaign/README.md#update_ads_campaign) - Update a campaign
* [update_martech_campaign](docs/sdks/campaign/README.md#update_martech_campaign) - Update a campaign

### [Candidate](docs/sdks/candidate/README.md)

* [create_ats_candidate](docs/sdks/candidate/README.md#create_ats_candidate) - Create a candidate
* [get_ats_candidate](docs/sdks/candidate/README.md#get_ats_candidate) - Retrieve a candidate
* [list_ats_candidates](docs/sdks/candidate/README.md#list_ats_candidates) - List all candidates
* [patch_ats_candidate](docs/sdks/candidate/README.md#patch_ats_candidate) - Update a candidate
* [remove_ats_candidate](docs/sdks/candidate/README.md#remove_ats_candidate) - Remove a candidate
* [update_ats_candidate](docs/sdks/candidate/README.md#update_ats_candidate) - Update a candidate

### [Careplan](docs/sdks/careplan/README.md)

* [get_fhir_careplan](docs/sdks/careplan/README.md#get_fhir_careplan) - Read a CarePlan
* [get_healthcare_careplan](docs/sdks/careplan/README.md#get_healthcare_careplan) - Retrieve a careplan
* [list_fhir_careplans](docs/sdks/careplan/README.md#list_fhir_careplans) - Search CarePlan resources
* [list_healthcare_careplans](docs/sdks/careplan/README.md#list_healthcare_careplans) - List all careplans

### [Carrier](docs/sdks/carrier/README.md)

* [get_shipping_carrier](docs/sdks/carrier/README.md#get_shipping_carrier) - Retrieve a carrier
* [list_shipping_carriers](docs/sdks/carrier/README.md#list_shipping_carriers) - List all carriers

### [Cashflow](docs/sdks/cashflow/README.md)

* [get_accounting_cashflow](docs/sdks/cashflow/README.md#get_accounting_cashflow) - Retrieve a cashflow
* [list_accounting_cashflows](docs/sdks/cashflow/README.md#list_accounting_cashflows) - List all cashflows

### [Category](docs/sdks/category/README.md)

* [create_accounting_category](docs/sdks/category/README.md#create_accounting_category) - Create a category
* [create_ticketing_category](docs/sdks/category/README.md#create_ticketing_category) - Create a category
* [get_accounting_category](docs/sdks/category/README.md#get_accounting_category) - Retrieve a category
* [get_plm_category](docs/sdks/category/README.md#get_plm_category) - Retrieve a category
* [get_ticketing_category](docs/sdks/category/README.md#get_ticketing_category) - Retrieve a category
* [list_accounting_categories](docs/sdks/category/README.md#list_accounting_categories) - List all categories
* [list_plm_categories](docs/sdks/category/README.md#list_plm_categories) - List all categories
* [list_ticketing_categories](docs/sdks/category/README.md#list_ticketing_categories) - List all categories
* [patch_accounting_category](docs/sdks/category/README.md#patch_accounting_category) - Update a category
* [patch_ticketing_category](docs/sdks/category/README.md#patch_ticketing_category) - Update a category
* [remove_accounting_category](docs/sdks/category/README.md#remove_accounting_category) - Remove a category
* [remove_ticketing_category](docs/sdks/category/README.md#remove_ticketing_category) - Remove a category
* [update_accounting_category](docs/sdks/category/README.md#update_accounting_category) - Update a category
* [update_ticketing_category](docs/sdks/category/README.md#update_ticketing_category) - Update a category

### [Cdp](docs/sdks/cdp/README.md)

* [create_cdp_activation](docs/sdks/cdp/README.md#create_cdp_activation) - Create an activation
* [create_cdp_destination](docs/sdks/cdp/README.md#create_cdp_destination) - Create a destination
* [create_cdp_event](docs/sdks/cdp/README.md#create_cdp_event) - Create an event
* [create_cdp_profile](docs/sdks/cdp/README.md#create_cdp_profile) - Create a profile
* [create_cdp_segment](docs/sdks/cdp/README.md#create_cdp_segment) - Create a segment
* [create_cdp_source](docs/sdks/cdp/README.md#create_cdp_source) - Create a source
* [get_cdp_activation](docs/sdks/cdp/README.md#get_cdp_activation) - Retrieve an activation
* [get_cdp_destination](docs/sdks/cdp/README.md#get_cdp_destination) - Retrieve a destination
* [get_cdp_event](docs/sdks/cdp/README.md#get_cdp_event) - Retrieve an event
* [get_cdp_profile](docs/sdks/cdp/README.md#get_cdp_profile) - Retrieve a profile
* [get_cdp_segment](docs/sdks/cdp/README.md#get_cdp_segment) - Retrieve a segment
* [get_cdp_source](docs/sdks/cdp/README.md#get_cdp_source) - Retrieve a source
* [list_cdp_activations](docs/sdks/cdp/README.md#list_cdp_activations) - List all activations
* [list_cdp_destinations](docs/sdks/cdp/README.md#list_cdp_destinations) - List all destinations
* [list_cdp_events](docs/sdks/cdp/README.md#list_cdp_events) - List all events
* [list_cdp_profiles](docs/sdks/cdp/README.md#list_cdp_profiles) - List all profiles
* [list_cdp_segments](docs/sdks/cdp/README.md#list_cdp_segments) - List all segments
* [list_cdp_sources](docs/sdks/cdp/README.md#list_cdp_sources) - List all sources
* [patch_cdp_activation](docs/sdks/cdp/README.md#patch_cdp_activation) - Update an activation
* [patch_cdp_destination](docs/sdks/cdp/README.md#patch_cdp_destination) - Update a destination
* [patch_cdp_event](docs/sdks/cdp/README.md#patch_cdp_event) - Update an event
* [patch_cdp_profile](docs/sdks/cdp/README.md#patch_cdp_profile) - Update a profile
* [patch_cdp_segment](docs/sdks/cdp/README.md#patch_cdp_segment) - Update a segment
* [patch_cdp_source](docs/sdks/cdp/README.md#patch_cdp_source) - Update a source
* [remove_cdp_activation](docs/sdks/cdp/README.md#remove_cdp_activation) - Remove an activation
* [remove_cdp_destination](docs/sdks/cdp/README.md#remove_cdp_destination) - Remove a destination
* [remove_cdp_event](docs/sdks/cdp/README.md#remove_cdp_event) - Remove an event
* [remove_cdp_profile](docs/sdks/cdp/README.md#remove_cdp_profile) - Remove a profile
* [remove_cdp_segment](docs/sdks/cdp/README.md#remove_cdp_segment) - Remove a segment
* [remove_cdp_source](docs/sdks/cdp/README.md#remove_cdp_source) - Remove a source
* [update_cdp_activation](docs/sdks/cdp/README.md#update_cdp_activation) - Update an activation
* [update_cdp_destination](docs/sdks/cdp/README.md#update_cdp_destination) - Update a destination
* [update_cdp_event](docs/sdks/cdp/README.md#update_cdp_event) - Update an event
* [update_cdp_profile](docs/sdks/cdp/README.md#update_cdp_profile) - Update a profile
* [update_cdp_segment](docs/sdks/cdp/README.md#update_cdp_segment) - Update a segment
* [update_cdp_source](docs/sdks/cdp/README.md#update_cdp_source) - Update a source

### [Change](docs/sdks/change/README.md)

* [create_plm_change](docs/sdks/change/README.md#create_plm_change) - Create a change
* [get_plm_change](docs/sdks/change/README.md#get_plm_change) - Retrieve a change
* [get_task_change](docs/sdks/change/README.md#get_task_change) - Retrieve a change
* [list_plm_changes](docs/sdks/change/README.md#list_plm_changes) - List all changes
* [list_task_changes](docs/sdks/change/README.md#list_task_changes) - List all changes
* [patch_plm_change](docs/sdks/change/README.md#patch_plm_change) - Update a change
* [update_plm_change](docs/sdks/change/README.md#update_plm_change) - Update a change

### [Channel](docs/sdks/channel/README.md)

* [create_messaging_channel](docs/sdks/channel/README.md#create_messaging_channel) - Create a channel
* [get_messaging_channel](docs/sdks/channel/README.md#get_messaging_channel) - Retrieve a channel
* [list_messaging_channels](docs/sdks/channel/README.md#list_messaging_channels) - List all channels
* [patch_messaging_channel](docs/sdks/channel/README.md#patch_messaging_channel) - Update a channel
* [remove_messaging_channel](docs/sdks/channel/README.md#remove_messaging_channel) - Remove a channel
* [update_messaging_channel](docs/sdks/channel/README.md#update_messaging_channel) - Update a channel

### [Charge](docs/sdks/charge/README.md)

* [create_property_charge](docs/sdks/charge/README.md#create_property_charge) - Create a charge
* [get_property_charge](docs/sdks/charge/README.md#get_property_charge) - Retrieve a charge
* [list_property_charges](docs/sdks/charge/README.md#list_property_charges) - List all charges
* [patch_property_charge](docs/sdks/charge/README.md#patch_property_charge) - Update a charge
* [remove_property_charge](docs/sdks/charge/README.md#remove_property_charge) - Remove a charge
* [update_property_charge](docs/sdks/charge/README.md#update_property_charge) - Update a charge

### [Class](docs/sdks/class/README.md)

* [create_lms_class](docs/sdks/class/README.md#create_lms_class) - Create a class
* [get_lms_class](docs/sdks/class/README.md#get_lms_class) - Retrieve a class
* [list_lms_classes](docs/sdks/class/README.md#list_lms_classes) - List all classes
* [patch_lms_class](docs/sdks/class/README.md#patch_lms_class) - Update a class
* [remove_lms_class](docs/sdks/class/README.md#remove_lms_class) - Remove a class
* [update_lms_class](docs/sdks/class/README.md#update_lms_class) - Update a class

### [Clubs](docs/sdks/clubs/README.md)

* [get_clubs_activity](docs/sdks/clubs/README.md#get_clubs_activity) - Retrieve an activity
* [get_clubs_event](docs/sdks/clubs/README.md#get_clubs_event) - Retrieve an event
* [get_clubs_group](docs/sdks/clubs/README.md#get_clubs_group) - Retrieve a group
* [get_clubs_location](docs/sdks/clubs/README.md#get_clubs_location) - Retrieve a location
* [get_clubs_member](docs/sdks/clubs/README.md#get_clubs_member) - Retrieve a member
* [list_clubs_activities](docs/sdks/clubs/README.md#list_clubs_activities) - List all activities
* [list_clubs_events](docs/sdks/clubs/README.md#list_clubs_events) - List all events
* [list_clubs_groups](docs/sdks/clubs/README.md#list_clubs_groups) - List all groups
* [list_clubs_locations](docs/sdks/clubs/README.md#list_clubs_locations) - List all locations
* [list_clubs_members](docs/sdks/clubs/README.md#list_clubs_members) - List all members

### [Collection](docs/sdks/collection/README.md)

* [create_commerce_collection](docs/sdks/collection/README.md#create_commerce_collection) - Create a collection
* [create_lms_collection](docs/sdks/collection/README.md#create_lms_collection) - Create a collection
* [get_commerce_collection](docs/sdks/collection/README.md#get_commerce_collection) - Retrieve a collection
* [get_lms_collection](docs/sdks/collection/README.md#get_lms_collection) - Retrieve a collection
* [list_commerce_collections](docs/sdks/collection/README.md#list_commerce_collections) - List all collections
* [list_lms_collections](docs/sdks/collection/README.md#list_lms_collections) - List all collections
* [patch_commerce_collection](docs/sdks/collection/README.md#patch_commerce_collection) - Update a collection
* [patch_lms_collection](docs/sdks/collection/README.md#patch_lms_collection) - Update a collection
* [remove_commerce_collection](docs/sdks/collection/README.md#remove_commerce_collection) - Remove a collection
* [remove_lms_collection](docs/sdks/collection/README.md#remove_lms_collection) - Remove a collection
* [update_commerce_collection](docs/sdks/collection/README.md#update_commerce_collection) - Update a collection
* [update_lms_collection](docs/sdks/collection/README.md#update_lms_collection) - Update a collection

### [Comment](docs/sdks/comment/README.md)

* [create_kms_comment](docs/sdks/comment/README.md#create_kms_comment) - Create a comment
* [create_social_comment](docs/sdks/comment/README.md#create_social_comment) - Create a comment
* [create_task_comment](docs/sdks/comment/README.md#create_task_comment) - Create a comment
* [create_uc_comment](docs/sdks/comment/README.md#create_uc_comment) - Create a comment
* [get_kms_comment](docs/sdks/comment/README.md#get_kms_comment) - Retrieve a comment
* [get_social_comment](docs/sdks/comment/README.md#get_social_comment) - Retrieve a comment
* [get_task_comment](docs/sdks/comment/README.md#get_task_comment) - Retrieve a comment
* [get_uc_comment](docs/sdks/comment/README.md#get_uc_comment) - Retrieve a comment
* [list_kms_comments](docs/sdks/comment/README.md#list_kms_comments) - List all comments
* [list_social_comments](docs/sdks/comment/README.md#list_social_comments) - List all comments
* [list_task_comments](docs/sdks/comment/README.md#list_task_comments) - List all comments
* [list_uc_comments](docs/sdks/comment/README.md#list_uc_comments) - List all comments
* [patch_kms_comment](docs/sdks/comment/README.md#patch_kms_comment) - Update a comment
* [patch_social_comment](docs/sdks/comment/README.md#patch_social_comment) - Update a comment
* [patch_task_comment](docs/sdks/comment/README.md#patch_task_comment) - Update a comment
* [patch_uc_comment](docs/sdks/comment/README.md#patch_uc_comment) - Update a comment
* [remove_kms_comment](docs/sdks/comment/README.md#remove_kms_comment) - Remove a comment
* [remove_social_comment](docs/sdks/comment/README.md#remove_social_comment) - Remove a comment
* [remove_task_comment](docs/sdks/comment/README.md#remove_task_comment) - Remove a comment
* [remove_uc_comment](docs/sdks/comment/README.md#remove_uc_comment) - Remove a comment
* [update_kms_comment](docs/sdks/comment/README.md#update_kms_comment) - Update a comment
* [update_social_comment](docs/sdks/comment/README.md#update_social_comment) - Update a comment
* [update_task_comment](docs/sdks/comment/README.md#update_task_comment) - Update a comment
* [update_uc_comment](docs/sdks/comment/README.md#update_uc_comment) - Update a comment

### [Commerce](docs/sdks/commerce/README.md)

* [create_commerce_collection](docs/sdks/commerce/README.md#create_commerce_collection) - Create a collection
* [create_commerce_inventory](docs/sdks/commerce/README.md#create_commerce_inventory) - Create an inventory
* [create_commerce_item](docs/sdks/commerce/README.md#create_commerce_item) - Create an item
* [create_commerce_itemvariant](docs/sdks/commerce/README.md#create_commerce_itemvariant) - Create an itemvariant
* [create_commerce_location](docs/sdks/commerce/README.md#create_commerce_location) - Create a location
* [create_commerce_reservation](docs/sdks/commerce/README.md#create_commerce_reservation) - Create a reservation
* [create_commerce_review](docs/sdks/commerce/README.md#create_commerce_review) - Create a review
* [create_commerce_saleschannel](docs/sdks/commerce/README.md#create_commerce_saleschannel) - Create a saleschannel
* [get_commerce_collection](docs/sdks/commerce/README.md#get_commerce_collection) - Retrieve a collection
* [get_commerce_inventory](docs/sdks/commerce/README.md#get_commerce_inventory) - Retrieve an inventory
* [get_commerce_item](docs/sdks/commerce/README.md#get_commerce_item) - Retrieve an item
* [get_commerce_itemvariant](docs/sdks/commerce/README.md#get_commerce_itemvariant) - Retrieve an itemvariant
* [get_commerce_location](docs/sdks/commerce/README.md#get_commerce_location) - Retrieve a location
* [get_commerce_reservation](docs/sdks/commerce/README.md#get_commerce_reservation) - Retrieve a reservation
* [get_commerce_return](docs/sdks/commerce/README.md#get_commerce_return) - Retrieve a return
* [get_commerce_review](docs/sdks/commerce/README.md#get_commerce_review) - Retrieve a review
* [get_commerce_saleschannel](docs/sdks/commerce/README.md#get_commerce_saleschannel) - Retrieve a saleschannel
* [get_commerce_table](docs/sdks/commerce/README.md#get_commerce_table) - Retrieve a table
* [list_commerce_availabilities](docs/sdks/commerce/README.md#list_commerce_availabilities) - List all availabilities
* [list_commerce_collections](docs/sdks/commerce/README.md#list_commerce_collections) - List all collections
* [list_commerce_inventories](docs/sdks/commerce/README.md#list_commerce_inventories) - List all inventories
* [list_commerce_items](docs/sdks/commerce/README.md#list_commerce_items) - List all items
* [list_commerce_itemvariants](docs/sdks/commerce/README.md#list_commerce_itemvariants) - List all itemvariants
* [list_commerce_locations](docs/sdks/commerce/README.md#list_commerce_locations) - List all locations
* [list_commerce_reservations](docs/sdks/commerce/README.md#list_commerce_reservations) - List all reservations
* [list_commerce_returns](docs/sdks/commerce/README.md#list_commerce_returns) - List all returns
* [list_commerce_reviews](docs/sdks/commerce/README.md#list_commerce_reviews) - List all reviews
* [list_commerce_saleschannels](docs/sdks/commerce/README.md#list_commerce_saleschannels) - List all saleschannels
* [list_commerce_tables](docs/sdks/commerce/README.md#list_commerce_tables) - List all tables
* [patch_commerce_collection](docs/sdks/commerce/README.md#patch_commerce_collection) - Update a collection
* [patch_commerce_inventory](docs/sdks/commerce/README.md#patch_commerce_inventory) - Update an inventory
* [patch_commerce_item](docs/sdks/commerce/README.md#patch_commerce_item) - Update an item
* [patch_commerce_itemvariant](docs/sdks/commerce/README.md#patch_commerce_itemvariant) - Update an itemvariant
* [patch_commerce_location](docs/sdks/commerce/README.md#patch_commerce_location) - Update a location
* [patch_commerce_reservation](docs/sdks/commerce/README.md#patch_commerce_reservation) - Update a reservation
* [patch_commerce_review](docs/sdks/commerce/README.md#patch_commerce_review) - Update a review
* [patch_commerce_saleschannel](docs/sdks/commerce/README.md#patch_commerce_saleschannel) - Update a saleschannel
* [remove_commerce_collection](docs/sdks/commerce/README.md#remove_commerce_collection) - Remove a collection
* [remove_commerce_inventory](docs/sdks/commerce/README.md#remove_commerce_inventory) - Remove an inventory
* [remove_commerce_item](docs/sdks/commerce/README.md#remove_commerce_item) - Remove an item
* [remove_commerce_itemvariant](docs/sdks/commerce/README.md#remove_commerce_itemvariant) - Remove an itemvariant
* [remove_commerce_location](docs/sdks/commerce/README.md#remove_commerce_location) - Remove a location
* [remove_commerce_reservation](docs/sdks/commerce/README.md#remove_commerce_reservation) - Remove a reservation
* [remove_commerce_review](docs/sdks/commerce/README.md#remove_commerce_review) - Remove a review
* [remove_commerce_saleschannel](docs/sdks/commerce/README.md#remove_commerce_saleschannel) - Remove a saleschannel
* [update_commerce_collection](docs/sdks/commerce/README.md#update_commerce_collection) - Update a collection
* [update_commerce_inventory](docs/sdks/commerce/README.md#update_commerce_inventory) - Update an inventory
* [update_commerce_item](docs/sdks/commerce/README.md#update_commerce_item) - Update an item
* [update_commerce_itemvariant](docs/sdks/commerce/README.md#update_commerce_itemvariant) - Update an itemvariant
* [update_commerce_location](docs/sdks/commerce/README.md#update_commerce_location) - Update a location
* [update_commerce_reservation](docs/sdks/commerce/README.md#update_commerce_reservation) - Update a reservation
* [update_commerce_review](docs/sdks/commerce/README.md#update_commerce_review) - Update a review
* [update_commerce_saleschannel](docs/sdks/commerce/README.md#update_commerce_saleschannel) - Update a saleschannel

### [Commit](docs/sdks/commit/README.md)

* [create_repo_commit](docs/sdks/commit/README.md#create_repo_commit) - Create a commit
* [get_repo_commit](docs/sdks/commit/README.md#get_repo_commit) - Retrieve a commit
* [list_repo_commits](docs/sdks/commit/README.md#list_repo_commits) - List all commits
* [patch_repo_commit](docs/sdks/commit/README.md#patch_repo_commit) - Update a commit
* [remove_repo_commit](docs/sdks/commit/README.md#remove_repo_commit) - Remove a commit
* [update_repo_commit](docs/sdks/commit/README.md#update_repo_commit) - Update a commit

### [Company](docs/sdks/company/README.md)

* [create_ats_company](docs/sdks/company/README.md#create_ats_company) - Create a company
* [create_crm_company](docs/sdks/company/README.md#create_crm_company) - Create a company
* [create_hris_company](docs/sdks/company/README.md#create_hris_company) - Create a company
* [get_ats_company](docs/sdks/company/README.md#get_ats_company) - Retrieve a company
* [get_crm_company](docs/sdks/company/README.md#get_crm_company) - Retrieve a company
* [get_hris_company](docs/sdks/company/README.md#get_hris_company) - Retrieve a company
* [list_ats_companies](docs/sdks/company/README.md#list_ats_companies) - List all companies
* [list_crm_companies](docs/sdks/company/README.md#list_crm_companies) - List all companies
* [list_enrich_companies](docs/sdks/company/README.md#list_enrich_companies) - Retrieve enrichment information for a company
* [list_hris_companies](docs/sdks/company/README.md#list_hris_companies) - List all companies
* [patch_ats_company](docs/sdks/company/README.md#patch_ats_company) - Update a company
* [patch_crm_company](docs/sdks/company/README.md#patch_crm_company) - Update a company
* [patch_hris_company](docs/sdks/company/README.md#patch_hris_company) - Update a company
* [remove_ats_company](docs/sdks/company/README.md#remove_ats_company) - Remove a company
* [remove_crm_company](docs/sdks/company/README.md#remove_crm_company) - Remove a company
* [remove_hris_company](docs/sdks/company/README.md#remove_hris_company) - Remove a company
* [search_enrich_companies](docs/sdks/company/README.md#search_enrich_companies) - Search for companies
* [update_ats_company](docs/sdks/company/README.md#update_ats_company) - Update a company
* [update_crm_company](docs/sdks/company/README.md#update_crm_company) - Update a company
* [update_hris_company](docs/sdks/company/README.md#update_hris_company) - Update a company

### [Compute](docs/sdks/compute/README.md)

* [create_compute_deployment](docs/sdks/compute/README.md#create_compute_deployment) - Create a deployment
* [create_compute_domain](docs/sdks/compute/README.md#create_compute_domain) - Create a domain
* [create_compute_envvar](docs/sdks/compute/README.md#create_compute_envvar) - Create an envvar
* [create_compute_instance](docs/sdks/compute/README.md#create_compute_instance) - Create an instance
* [create_compute_key](docs/sdks/compute/README.md#create_compute_key) - Create a key
* [create_compute_service](docs/sdks/compute/README.md#create_compute_service) - Create a service
* [create_compute_snapshot](docs/sdks/compute/README.md#create_compute_snapshot) - Create a snapshot
* [create_compute_template](docs/sdks/compute/README.md#create_compute_template) - Create a template
* [create_compute_volume](docs/sdks/compute/README.md#create_compute_volume) - Create a volume
* [get_compute_deployment](docs/sdks/compute/README.md#get_compute_deployment) - Retrieve a deployment
* [get_compute_domain](docs/sdks/compute/README.md#get_compute_domain) - Retrieve a domain
* [get_compute_envvar](docs/sdks/compute/README.md#get_compute_envvar) - Retrieve an envvar
* [get_compute_gputype](docs/sdks/compute/README.md#get_compute_gputype) - Retrieve a gputype
* [get_compute_instance](docs/sdks/compute/README.md#get_compute_instance) - Retrieve an instance
* [get_compute_key](docs/sdks/compute/README.md#get_compute_key) - Retrieve a key
* [get_compute_region](docs/sdks/compute/README.md#get_compute_region) - Retrieve a region
* [get_compute_service](docs/sdks/compute/README.md#get_compute_service) - Retrieve a service
* [get_compute_snapshot](docs/sdks/compute/README.md#get_compute_snapshot) - Retrieve a snapshot
* [get_compute_template](docs/sdks/compute/README.md#get_compute_template) - Retrieve a template
* [get_compute_volume](docs/sdks/compute/README.md#get_compute_volume) - Retrieve a volume
* [list_compute_deployments](docs/sdks/compute/README.md#list_compute_deployments) - List all deployments
* [list_compute_domains](docs/sdks/compute/README.md#list_compute_domains) - List all domains
* [list_compute_envvars](docs/sdks/compute/README.md#list_compute_envvars) - List all envvars
* [list_compute_gputypes](docs/sdks/compute/README.md#list_compute_gputypes) - List all gputypes
* [list_compute_instances](docs/sdks/compute/README.md#list_compute_instances) - List all instances
* [list_compute_keys](docs/sdks/compute/README.md#list_compute_keys) - List all keys
* [list_compute_regions](docs/sdks/compute/README.md#list_compute_regions) - List all regions
* [list_compute_services](docs/sdks/compute/README.md#list_compute_services) - List all services
* [list_compute_snapshots](docs/sdks/compute/README.md#list_compute_snapshots) - List all snapshots
* [list_compute_templates](docs/sdks/compute/README.md#list_compute_templates) - List all templates
* [list_compute_usages](docs/sdks/compute/README.md#list_compute_usages) - List all usages
* [list_compute_volumes](docs/sdks/compute/README.md#list_compute_volumes) - List all volumes
* [patch_compute_deployment](docs/sdks/compute/README.md#patch_compute_deployment) - Update a deployment
* [patch_compute_domain](docs/sdks/compute/README.md#patch_compute_domain) - Update a domain
* [patch_compute_envvar](docs/sdks/compute/README.md#patch_compute_envvar) - Update an envvar
* [patch_compute_instance](docs/sdks/compute/README.md#patch_compute_instance) - Update an instance
* [patch_compute_key](docs/sdks/compute/README.md#patch_compute_key) - Update a key
* [patch_compute_service](docs/sdks/compute/README.md#patch_compute_service) - Update a service
* [patch_compute_snapshot](docs/sdks/compute/README.md#patch_compute_snapshot) - Update a snapshot
* [patch_compute_template](docs/sdks/compute/README.md#patch_compute_template) - Update a template
* [patch_compute_volume](docs/sdks/compute/README.md#patch_compute_volume) - Update a volume
* [remove_compute_deployment](docs/sdks/compute/README.md#remove_compute_deployment) - Remove a deployment
* [remove_compute_domain](docs/sdks/compute/README.md#remove_compute_domain) - Remove a domain
* [remove_compute_envvar](docs/sdks/compute/README.md#remove_compute_envvar) - Remove an envvar
* [remove_compute_instance](docs/sdks/compute/README.md#remove_compute_instance) - Remove an instance
* [remove_compute_key](docs/sdks/compute/README.md#remove_compute_key) - Remove a key
* [remove_compute_service](docs/sdks/compute/README.md#remove_compute_service) - Remove a service
* [remove_compute_snapshot](docs/sdks/compute/README.md#remove_compute_snapshot) - Remove a snapshot
* [remove_compute_template](docs/sdks/compute/README.md#remove_compute_template) - Remove a template
* [remove_compute_volume](docs/sdks/compute/README.md#remove_compute_volume) - Remove a volume
* [update_compute_deployment](docs/sdks/compute/README.md#update_compute_deployment) - Update a deployment
* [update_compute_domain](docs/sdks/compute/README.md#update_compute_domain) - Update a domain
* [update_compute_envvar](docs/sdks/compute/README.md#update_compute_envvar) - Update an envvar
* [update_compute_instance](docs/sdks/compute/README.md#update_compute_instance) - Update an instance
* [update_compute_key](docs/sdks/compute/README.md#update_compute_key) - Update a key
* [update_compute_service](docs/sdks/compute/README.md#update_compute_service) - Update a service
* [update_compute_snapshot](docs/sdks/compute/README.md#update_compute_snapshot) - Update a snapshot
* [update_compute_template](docs/sdks/compute/README.md#update_compute_template) - Update a template
* [update_compute_volume](docs/sdks/compute/README.md#update_compute_volume) - Update a volume

### [Condition](docs/sdks/condition/README.md)

* [get_fhir_condition](docs/sdks/condition/README.md#get_fhir_condition) - Read a Condition
* [get_healthcare_condition](docs/sdks/condition/README.md#get_healthcare_condition) - Retrieve a condition
* [list_fhir_conditions](docs/sdks/condition/README.md#list_fhir_conditions) - Search Condition resources
* [list_healthcare_conditions](docs/sdks/condition/README.md#list_healthcare_conditions) - List all conditions

### [Connection](docs/sdks/connection/README.md)

* [create_unified_connection](docs/sdks/connection/README.md#create_unified_connection) - Create connection
* [create_unified_connection_reauth](docs/sdks/connection/README.md#create_unified_connection_reauth) - Create a re-authorization token for a connection
* [get_unified_connection](docs/sdks/connection/README.md#get_unified_connection) - Retrieve connection
* [list_unified_connections](docs/sdks/connection/README.md#list_unified_connections) - List all connections
* [patch_unified_connection](docs/sdks/connection/README.md#patch_unified_connection) - Update connection
* [remove_unified_connection](docs/sdks/connection/README.md#remove_unified_connection) - Remove connection
* [update_unified_connection](docs/sdks/connection/README.md#update_unified_connection) - Update connection

### [Contact](docs/sdks/contact/README.md)

* [create_accounting_contact](docs/sdks/contact/README.md#create_accounting_contact) - Create a contact
* [create_crm_contact](docs/sdks/contact/README.md#create_crm_contact) - Create a contact
* [create_uc_contact](docs/sdks/contact/README.md#create_uc_contact) - Create a contact
* [get_accounting_contact](docs/sdks/contact/README.md#get_accounting_contact) - Retrieve a contact
* [get_crm_contact](docs/sdks/contact/README.md#get_crm_contact) - Retrieve a contact
* [get_uc_contact](docs/sdks/contact/README.md#get_uc_contact) - Retrieve a contact
* [list_accounting_contacts](docs/sdks/contact/README.md#list_accounting_contacts) - List all contacts
* [list_crm_contacts](docs/sdks/contact/README.md#list_crm_contacts) - List all contacts
* [list_uc_contacts](docs/sdks/contact/README.md#list_uc_contacts) - List all contacts
* [patch_accounting_contact](docs/sdks/contact/README.md#patch_accounting_contact) - Update a contact
* [patch_crm_contact](docs/sdks/contact/README.md#patch_crm_contact) - Update a contact
* [patch_uc_contact](docs/sdks/contact/README.md#patch_uc_contact) - Update a contact
* [remove_accounting_contact](docs/sdks/contact/README.md#remove_accounting_contact) - Remove a contact
* [remove_crm_contact](docs/sdks/contact/README.md#remove_crm_contact) - Remove a contact
* [remove_uc_contact](docs/sdks/contact/README.md#remove_uc_contact) - Remove a contact
* [update_accounting_contact](docs/sdks/contact/README.md#update_accounting_contact) - Update a contact
* [update_crm_contact](docs/sdks/contact/README.md#update_crm_contact) - Update a contact
* [update_uc_contact](docs/sdks/contact/README.md#update_uc_contact) - Update a contact

### [Content](docs/sdks/content/README.md)

* [create_lms_content](docs/sdks/content/README.md#create_lms_content) - Create a content
* [get_lms_content](docs/sdks/content/README.md#get_lms_content) - Retrieve a content
* [list_lms_contents](docs/sdks/content/README.md#list_lms_contents) - List all contents
* [patch_lms_content](docs/sdks/content/README.md#patch_lms_content) - Update a content
* [remove_lms_content](docs/sdks/content/README.md#remove_lms_content) - Remove a content
* [update_lms_content](docs/sdks/content/README.md#update_lms_content) - Update a content

### [Conversation](docs/sdks/conversation/README.md)

* [create_property_conversation](docs/sdks/conversation/README.md#create_property_conversation) - Create a conversation
* [get_genai_conversation](docs/sdks/conversation/README.md#get_genai_conversation) - Retrieve a conversation
* [get_property_conversation](docs/sdks/conversation/README.md#get_property_conversation) - Retrieve a conversation
* [list_genai_conversations](docs/sdks/conversation/README.md#list_genai_conversations) - List all conversations
* [list_property_conversations](docs/sdks/conversation/README.md#list_property_conversations) - List all conversations

### [Conversion](docs/sdks/conversion/README.md)

* [create_ads_conversion](docs/sdks/conversion/README.md#create_ads_conversion) - Create a conversion
* [get_ads_conversion](docs/sdks/conversion/README.md#get_ads_conversion) - Retrieve a conversion
* [get_affiliate_conversion](docs/sdks/conversion/README.md#get_affiliate_conversion) - Retrieve a conversion
* [list_ads_conversions](docs/sdks/conversion/README.md#list_ads_conversions) - List all conversions
* [list_affiliate_conversions](docs/sdks/conversion/README.md#list_affiliate_conversions) - List all conversions
* [patch_ads_conversion](docs/sdks/conversion/README.md#patch_ads_conversion) - Update a conversion
* [remove_ads_conversion](docs/sdks/conversion/README.md#remove_ads_conversion) - Remove a conversion
* [update_ads_conversion](docs/sdks/conversion/README.md#update_ads_conversion) - Update a conversion

### [Conversionevent](docs/sdks/conversionevent/README.md)

* [create_ads_conversionevent](docs/sdks/conversionevent/README.md#create_ads_conversionevent) - Create a conversionevent

### [Course](docs/sdks/course/README.md)

* [create_lms_course](docs/sdks/course/README.md#create_lms_course) - Create a course
* [get_lms_course](docs/sdks/course/README.md#get_lms_course) - Retrieve a course
* [list_lms_courses](docs/sdks/course/README.md#list_lms_courses) - List all courses
* [patch_lms_course](docs/sdks/course/README.md#patch_lms_course) - Update a course
* [remove_lms_course](docs/sdks/course/README.md#remove_lms_course) - Remove a course
* [update_lms_course](docs/sdks/course/README.md#update_lms_course) - Update a course

### [Coverage](docs/sdks/coverage/README.md)

* [get_fhir_coverage](docs/sdks/coverage/README.md#get_fhir_coverage) - Read a Coverage
* [get_healthcare_coverage](docs/sdks/coverage/README.md#get_healthcare_coverage) - Retrieve a coverage
* [list_fhir_coverages](docs/sdks/coverage/README.md#list_fhir_coverages) - Search Coverage resources
* [list_healthcare_coverages](docs/sdks/coverage/README.md#list_healthcare_coverages) - List all coverages

### [Creative](docs/sdks/creative/README.md)

* [create_ads_creative](docs/sdks/creative/README.md#create_ads_creative) - Create a creative
* [get_ads_creative](docs/sdks/creative/README.md#get_ads_creative) - Retrieve a creative
* [list_ads_creatives](docs/sdks/creative/README.md#list_ads_creatives) - List all creatives
* [patch_ads_creative](docs/sdks/creative/README.md#patch_ads_creative) - Update a creative
* [remove_ads_creative](docs/sdks/creative/README.md#remove_ads_creative) - Remove a creative
* [update_ads_creative](docs/sdks/creative/README.md#update_ads_creative) - Update a creative

### [Creditmemo](docs/sdks/creditmemo/README.md)

* [create_accounting_creditmemo](docs/sdks/creditmemo/README.md#create_accounting_creditmemo) - Create a creditmemo
* [get_accounting_creditmemo](docs/sdks/creditmemo/README.md#get_accounting_creditmemo) - Retrieve a creditmemo
* [list_accounting_creditmemoes](docs/sdks/creditmemo/README.md#list_accounting_creditmemoes) - List all creditmemoes
* [patch_accounting_creditmemo](docs/sdks/creditmemo/README.md#patch_accounting_creditmemo) - Update a creditmemo
* [remove_accounting_creditmemo](docs/sdks/creditmemo/README.md#remove_accounting_creditmemo) - Remove a creditmemo
* [update_accounting_creditmemo](docs/sdks/creditmemo/README.md#update_accounting_creditmemo) - Update a creditmemo

### [Crm](docs/sdks/crm/README.md)

* [create_crm_company](docs/sdks/crm/README.md#create_crm_company) - Create a company
* [create_crm_contact](docs/sdks/crm/README.md#create_crm_contact) - Create a contact
* [create_crm_deal](docs/sdks/crm/README.md#create_crm_deal) - Create a deal
* [create_crm_event](docs/sdks/crm/README.md#create_crm_event) - Create an event
* [create_crm_lead](docs/sdks/crm/README.md#create_crm_lead) - Create a lead
* [create_crm_pipeline](docs/sdks/crm/README.md#create_crm_pipeline) - Create a pipeline
* [get_crm_company](docs/sdks/crm/README.md#get_crm_company) - Retrieve a company
* [get_crm_contact](docs/sdks/crm/README.md#get_crm_contact) - Retrieve a contact
* [get_crm_deal](docs/sdks/crm/README.md#get_crm_deal) - Retrieve a deal
* [get_crm_event](docs/sdks/crm/README.md#get_crm_event) - Retrieve an event
* [get_crm_lead](docs/sdks/crm/README.md#get_crm_lead) - Retrieve a lead
* [get_crm_pipeline](docs/sdks/crm/README.md#get_crm_pipeline) - Retrieve a pipeline
* [list_crm_companies](docs/sdks/crm/README.md#list_crm_companies) - List all companies
* [list_crm_contacts](docs/sdks/crm/README.md#list_crm_contacts) - List all contacts
* [list_crm_deals](docs/sdks/crm/README.md#list_crm_deals) - List all deals
* [list_crm_events](docs/sdks/crm/README.md#list_crm_events) - List all events
* [list_crm_leads](docs/sdks/crm/README.md#list_crm_leads) - List all leads
* [list_crm_pipelines](docs/sdks/crm/README.md#list_crm_pipelines) - List all pipelines
* [list_crm_taxonomies](docs/sdks/crm/README.md#list_crm_taxonomies) - List all taxonomies
* [patch_crm_company](docs/sdks/crm/README.md#patch_crm_company) - Update a company
* [patch_crm_contact](docs/sdks/crm/README.md#patch_crm_contact) - Update a contact
* [patch_crm_deal](docs/sdks/crm/README.md#patch_crm_deal) - Update a deal
* [patch_crm_event](docs/sdks/crm/README.md#patch_crm_event) - Update an event
* [patch_crm_lead](docs/sdks/crm/README.md#patch_crm_lead) - Update a lead
* [patch_crm_pipeline](docs/sdks/crm/README.md#patch_crm_pipeline) - Update a pipeline
* [remove_crm_company](docs/sdks/crm/README.md#remove_crm_company) - Remove a company
* [remove_crm_contact](docs/sdks/crm/README.md#remove_crm_contact) - Remove a contact
* [remove_crm_deal](docs/sdks/crm/README.md#remove_crm_deal) - Remove a deal
* [remove_crm_event](docs/sdks/crm/README.md#remove_crm_event) - Remove an event
* [remove_crm_lead](docs/sdks/crm/README.md#remove_crm_lead) - Remove a lead
* [remove_crm_pipeline](docs/sdks/crm/README.md#remove_crm_pipeline) - Remove a pipeline
* [update_crm_company](docs/sdks/crm/README.md#update_crm_company) - Update a company
* [update_crm_contact](docs/sdks/crm/README.md#update_crm_contact) - Update a contact
* [update_crm_deal](docs/sdks/crm/README.md#update_crm_deal) - Update a deal
* [update_crm_event](docs/sdks/crm/README.md#update_crm_event) - Update an event
* [update_crm_lead](docs/sdks/crm/README.md#update_crm_lead) - Update a lead
* [update_crm_pipeline](docs/sdks/crm/README.md#update_crm_pipeline) - Update a pipeline

### [Customer](docs/sdks/customer/README.md)

* [create_ticketing_customer](docs/sdks/customer/README.md#create_ticketing_customer) - Create a customer
* [get_ticketing_customer](docs/sdks/customer/README.md#get_ticketing_customer) - Retrieve a customer
* [list_ticketing_customers](docs/sdks/customer/README.md#list_ticketing_customers) - List all customers
* [patch_ticketing_customer](docs/sdks/customer/README.md#patch_ticketing_customer) - Update a customer
* [remove_ticketing_customer](docs/sdks/customer/README.md#remove_ticketing_customer) - Remove a customer
* [update_ticketing_customer](docs/sdks/customer/README.md#update_ticketing_customer) - Update a customer

### [Cycle](docs/sdks/cycle/README.md)

* [get_performance_cycle](docs/sdks/cycle/README.md#get_performance_cycle) - Retrieve a cycle
* [list_performance_cycles](docs/sdks/cycle/README.md#list_performance_cycles) - List all cycles

### [Database](docs/sdks/database/README.md)

* [create_datastore_database](docs/sdks/database/README.md#create_datastore_database) - Create a database
* [get_datastore_database](docs/sdks/database/README.md#get_datastore_database) - Retrieve a database
* [list_datastore_databases](docs/sdks/database/README.md#list_datastore_databases) - List all databases
* [patch_datastore_database](docs/sdks/database/README.md#patch_datastore_database) - Update a database
* [remove_datastore_database](docs/sdks/database/README.md#remove_datastore_database) - Remove a database
* [update_datastore_database](docs/sdks/database/README.md#update_datastore_database) - Update a database

### [Datastore](docs/sdks/datastore/README.md)

* [create_datastore_database](docs/sdks/datastore/README.md#create_datastore_database) - Create a database
* [create_datastore_query](docs/sdks/datastore/README.md#create_datastore_query) - Create a query
* [create_datastore_record](docs/sdks/datastore/README.md#create_datastore_record) - Create a record
* [create_datastore_table](docs/sdks/datastore/README.md#create_datastore_table) - Create a table
* [get_datastore_database](docs/sdks/datastore/README.md#get_datastore_database) - Retrieve a database
* [get_datastore_record](docs/sdks/datastore/README.md#get_datastore_record) - Retrieve a record
* [get_datastore_table](docs/sdks/datastore/README.md#get_datastore_table) - Retrieve a table
* [list_datastore_databases](docs/sdks/datastore/README.md#list_datastore_databases) - List all databases
* [list_datastore_records](docs/sdks/datastore/README.md#list_datastore_records) - List all records
* [list_datastore_tables](docs/sdks/datastore/README.md#list_datastore_tables) - List all tables
* [patch_datastore_database](docs/sdks/datastore/README.md#patch_datastore_database) - Update a database
* [patch_datastore_record](docs/sdks/datastore/README.md#patch_datastore_record) - Update a record
* [patch_datastore_table](docs/sdks/datastore/README.md#patch_datastore_table) - Update a table
* [remove_datastore_database](docs/sdks/datastore/README.md#remove_datastore_database) - Remove a database
* [remove_datastore_record](docs/sdks/datastore/README.md#remove_datastore_record) - Remove a record
* [remove_datastore_table](docs/sdks/datastore/README.md#remove_datastore_table) - Remove a table
* [update_datastore_database](docs/sdks/datastore/README.md#update_datastore_database) - Update a database
* [update_datastore_record](docs/sdks/datastore/README.md#update_datastore_record) - Update a record
* [update_datastore_table](docs/sdks/datastore/README.md#update_datastore_table) - Update a table

### [Deal](docs/sdks/deal/README.md)

* [create_crm_deal](docs/sdks/deal/README.md#create_crm_deal) - Create a deal
* [get_crm_deal](docs/sdks/deal/README.md#get_crm_deal) - Retrieve a deal
* [list_crm_deals](docs/sdks/deal/README.md#list_crm_deals) - List all deals
* [patch_crm_deal](docs/sdks/deal/README.md#patch_crm_deal) - Update a deal
* [remove_crm_deal](docs/sdks/deal/README.md#remove_crm_deal) - Remove a deal
* [update_crm_deal](docs/sdks/deal/README.md#update_crm_deal) - Update a deal

### [Decision](docs/sdks/decision/README.md)

* [create_genai_decision](docs/sdks/decision/README.md#create_genai_decision) - Create a decision

### [Deduction](docs/sdks/deduction/README.md)

* [create_hris_deduction](docs/sdks/deduction/README.md#create_hris_deduction) - Create a deduction
* [get_hris_deduction](docs/sdks/deduction/README.md#get_hris_deduction) - Retrieve a deduction
* [list_hris_deductions](docs/sdks/deduction/README.md#list_hris_deductions) - List all deductions
* [patch_hris_deduction](docs/sdks/deduction/README.md#patch_hris_deduction) - Update a deduction
* [remove_hris_deduction](docs/sdks/deduction/README.md#remove_hris_deduction) - Remove a deduction
* [update_hris_deduction](docs/sdks/deduction/README.md#update_hris_deduction) - Update a deduction

### [Deployment](docs/sdks/deployment/README.md)

* [create_compute_deployment](docs/sdks/deployment/README.md#create_compute_deployment) - Create a deployment
* [get_compute_deployment](docs/sdks/deployment/README.md#get_compute_deployment) - Retrieve a deployment
* [list_compute_deployments](docs/sdks/deployment/README.md#list_compute_deployments) - List all deployments
* [patch_compute_deployment](docs/sdks/deployment/README.md#patch_compute_deployment) - Update a deployment
* [remove_compute_deployment](docs/sdks/deployment/README.md#remove_compute_deployment) - Remove a deployment
* [update_compute_deployment](docs/sdks/deployment/README.md#update_compute_deployment) - Update a deployment

### [Destination](docs/sdks/destination/README.md)

* [create_cdp_destination](docs/sdks/destination/README.md#create_cdp_destination) - Create a destination
* [get_cdp_destination](docs/sdks/destination/README.md#get_cdp_destination) - Retrieve a destination
* [list_cdp_destinations](docs/sdks/destination/README.md#list_cdp_destinations) - List all destinations
* [patch_cdp_destination](docs/sdks/destination/README.md#patch_cdp_destination) - Update a destination
* [remove_cdp_destination](docs/sdks/destination/README.md#remove_cdp_destination) - Remove a destination
* [update_cdp_destination](docs/sdks/destination/README.md#update_cdp_destination) - Update a destination

### [Device](docs/sdks/device/README.md)

* [create_hris_device](docs/sdks/device/README.md#create_hris_device) - Create a device
* [get_hris_device](docs/sdks/device/README.md#get_hris_device) - Retrieve a device
* [list_hris_devices](docs/sdks/device/README.md#list_hris_devices) - List all devices
* [patch_hris_device](docs/sdks/device/README.md#patch_hris_device) - Update a device
* [remove_hris_device](docs/sdks/device/README.md#remove_hris_device) - Remove a device
* [update_hris_device](docs/sdks/device/README.md#update_hris_device) - Update a device

### [Diagnosticreport](docs/sdks/diagnosticreport/README.md)

* [get_fhir_diagnosticreport](docs/sdks/diagnosticreport/README.md#get_fhir_diagnosticreport) - Read a DiagnosticReport
* [list_fhir_diagnosticreports](docs/sdks/diagnosticreport/README.md#list_fhir_diagnosticreports) - Search DiagnosticReport resources

### [Dms](docs/sdks/dms/README.md)

* [create_dms_appointment](docs/sdks/dms/README.md#create_dms_appointment) - Create an appointment
* [create_dms_opcode](docs/sdks/dms/README.md#create_dms_opcode) - Create an opcode
* [create_dms_part](docs/sdks/dms/README.md#create_dms_part) - Create a part
* [create_dms_partsale](docs/sdks/dms/README.md#create_dms_partsale) - Create a partsale
* [create_dms_repairorder](docs/sdks/dms/README.md#create_dms_repairorder) - Create a repairorder
* [create_dms_vehicle](docs/sdks/dms/README.md#create_dms_vehicle) - Create a vehicle
* [create_dms_vehiclesale](docs/sdks/dms/README.md#create_dms_vehiclesale) - Create a vehiclesale
* [get_dms_appointment](docs/sdks/dms/README.md#get_dms_appointment) - Retrieve an appointment
* [get_dms_opcode](docs/sdks/dms/README.md#get_dms_opcode) - Retrieve an opcode
* [get_dms_part](docs/sdks/dms/README.md#get_dms_part) - Retrieve a part
* [get_dms_partsale](docs/sdks/dms/README.md#get_dms_partsale) - Retrieve a partsale
* [get_dms_repairorder](docs/sdks/dms/README.md#get_dms_repairorder) - Retrieve a repairorder
* [get_dms_vehicle](docs/sdks/dms/README.md#get_dms_vehicle) - Retrieve a vehicle
* [get_dms_vehiclesale](docs/sdks/dms/README.md#get_dms_vehiclesale) - Retrieve a vehiclesale
* [list_dms_appointments](docs/sdks/dms/README.md#list_dms_appointments) - List all appointments
* [list_dms_opcodes](docs/sdks/dms/README.md#list_dms_opcodes) - List all opcodes
* [list_dms_parts](docs/sdks/dms/README.md#list_dms_parts) - List all parts
* [list_dms_partsales](docs/sdks/dms/README.md#list_dms_partsales) - List all partsales
* [list_dms_repairorders](docs/sdks/dms/README.md#list_dms_repairorders) - List all repairorders
* [list_dms_vehicles](docs/sdks/dms/README.md#list_dms_vehicles) - List all vehicles
* [list_dms_vehiclesales](docs/sdks/dms/README.md#list_dms_vehiclesales) - List all vehiclesales
* [patch_dms_appointment](docs/sdks/dms/README.md#patch_dms_appointment) - Update an appointment
* [patch_dms_opcode](docs/sdks/dms/README.md#patch_dms_opcode) - Update an opcode
* [patch_dms_part](docs/sdks/dms/README.md#patch_dms_part) - Update a part
* [patch_dms_partsale](docs/sdks/dms/README.md#patch_dms_partsale) - Update a partsale
* [patch_dms_repairorder](docs/sdks/dms/README.md#patch_dms_repairorder) - Update a repairorder
* [patch_dms_vehicle](docs/sdks/dms/README.md#patch_dms_vehicle) - Update a vehicle
* [patch_dms_vehiclesale](docs/sdks/dms/README.md#patch_dms_vehiclesale) - Update a vehiclesale
* [remove_dms_appointment](docs/sdks/dms/README.md#remove_dms_appointment) - Remove an appointment
* [update_dms_appointment](docs/sdks/dms/README.md#update_dms_appointment) - Update an appointment
* [update_dms_opcode](docs/sdks/dms/README.md#update_dms_opcode) - Update an opcode
* [update_dms_part](docs/sdks/dms/README.md#update_dms_part) - Update a part
* [update_dms_partsale](docs/sdks/dms/README.md#update_dms_partsale) - Update a partsale
* [update_dms_repairorder](docs/sdks/dms/README.md#update_dms_repairorder) - Update a repairorder
* [update_dms_vehicle](docs/sdks/dms/README.md#update_dms_vehicle) - Update a vehicle
* [update_dms_vehiclesale](docs/sdks/dms/README.md#update_dms_vehiclesale) - Update a vehiclesale

### [Document](docs/sdks/document/README.md)

* [create_ats_document](docs/sdks/document/README.md#create_ats_document) - Create a document
* [create_healthcare_document](docs/sdks/document/README.md#create_healthcare_document) - Create a document
* [create_hris_document](docs/sdks/document/README.md#create_hris_document) - Create a document
* [create_plm_document](docs/sdks/document/README.md#create_plm_document) - Create a document
* [create_signing_document](docs/sdks/document/README.md#create_signing_document) - Create a document
* [get_ats_document](docs/sdks/document/README.md#get_ats_document) - Retrieve a document
* [get_healthcare_document](docs/sdks/document/README.md#get_healthcare_document) - Retrieve a document
* [get_hris_document](docs/sdks/document/README.md#get_hris_document) - Retrieve a document
* [get_plm_document](docs/sdks/document/README.md#get_plm_document) - Retrieve a document
* [get_signing_document](docs/sdks/document/README.md#get_signing_document) - Retrieve a document
* [list_ats_documents](docs/sdks/document/README.md#list_ats_documents) - List all documents
* [list_healthcare_documents](docs/sdks/document/README.md#list_healthcare_documents) - List all documents
* [list_hris_documents](docs/sdks/document/README.md#list_hris_documents) - List all documents
* [list_plm_documents](docs/sdks/document/README.md#list_plm_documents) - List all documents
* [list_signing_documents](docs/sdks/document/README.md#list_signing_documents) - List all documents
* [patch_ats_document](docs/sdks/document/README.md#patch_ats_document) - Update a document
* [patch_hris_document](docs/sdks/document/README.md#patch_hris_document) - Update a document
* [patch_plm_document](docs/sdks/document/README.md#patch_plm_document) - Update a document
* [patch_signing_document](docs/sdks/document/README.md#patch_signing_document) - Update a document
* [remove_ats_document](docs/sdks/document/README.md#remove_ats_document) - Remove a document
* [remove_hris_document](docs/sdks/document/README.md#remove_hris_document) - Remove a document
* [remove_signing_document](docs/sdks/document/README.md#remove_signing_document) - Remove a document
* [update_ats_document](docs/sdks/document/README.md#update_ats_document) - Update a document
* [update_hris_document](docs/sdks/document/README.md#update_hris_document) - Update a document
* [update_plm_document](docs/sdks/document/README.md#update_plm_document) - Update a document
* [update_signing_document](docs/sdks/document/README.md#update_signing_document) - Update a document

### [Documentreference](docs/sdks/documentreference/README.md)

* [get_fhir_documentreference](docs/sdks/documentreference/README.md#get_fhir_documentreference) - Read a DocumentReference
* [list_fhir_documentreferences](docs/sdks/documentreference/README.md#list_fhir_documentreferences) - Search DocumentReference resources

### [Domain](docs/sdks/domain/README.md)

* [create_compute_domain](docs/sdks/domain/README.md#create_compute_domain) - Create a domain
* [get_compute_domain](docs/sdks/domain/README.md#get_compute_domain) - Retrieve a domain
* [list_compute_domains](docs/sdks/domain/README.md#list_compute_domains) - List all domains
* [patch_compute_domain](docs/sdks/domain/README.md#patch_compute_domain) - Update a domain
* [remove_compute_domain](docs/sdks/domain/README.md#remove_compute_domain) - Remove a domain
* [update_compute_domain](docs/sdks/domain/README.md#update_compute_domain) - Update a domain

### [Earning](docs/sdks/earning/README.md)

* [create_hris_earning](docs/sdks/earning/README.md#create_hris_earning) - Create an earning
* [get_hris_earning](docs/sdks/earning/README.md#get_hris_earning) - Retrieve an earning
* [list_hris_earnings](docs/sdks/earning/README.md#list_hris_earnings) - List all earnings
* [patch_hris_earning](docs/sdks/earning/README.md#patch_hris_earning) - Update an earning
* [remove_hris_earning](docs/sdks/earning/README.md#remove_hris_earning) - Remove an earning
* [update_hris_earning](docs/sdks/earning/README.md#update_hris_earning) - Update an earning

### [Embedding](docs/sdks/embedding/README.md)

* [create_genai_embedding](docs/sdks/embedding/README.md#create_genai_embedding) - Create an embedding

### [Employee](docs/sdks/employee/README.md)

* [create_hris_employee](docs/sdks/employee/README.md#create_hris_employee) - Create an employee
* [get_hris_employee](docs/sdks/employee/README.md#get_hris_employee) - Retrieve an employee
* [list_hris_employees](docs/sdks/employee/README.md#list_hris_employees) - List all employees
* [patch_hris_employee](docs/sdks/employee/README.md#patch_hris_employee) - Update an employee
* [remove_hris_employee](docs/sdks/employee/README.md#remove_hris_employee) - Remove an employee
* [update_hris_employee](docs/sdks/employee/README.md#update_hris_employee) - Update an employee

### [Encounter](docs/sdks/encounter/README.md)

* [get_fhir_encounter](docs/sdks/encounter/README.md#get_fhir_encounter) - Read a Encounter
* [get_healthcare_encounter](docs/sdks/encounter/README.md#get_healthcare_encounter) - Retrieve an encounter
* [list_fhir_encounters](docs/sdks/encounter/README.md#list_fhir_encounters) - Search Encounter resources
* [list_healthcare_encounters](docs/sdks/encounter/README.md#list_healthcare_encounters) - List all encounters

### [Enrich](docs/sdks/enrich/README.md)

* [list_enrich_companies](docs/sdks/enrich/README.md#list_enrich_companies) - Retrieve enrichment information for a company
* [list_enrich_locations](docs/sdks/enrich/README.md#list_enrich_locations) - Retrieve geocoding information for a location
* [list_enrich_people](docs/sdks/enrich/README.md#list_enrich_people) - Retrieve enrichment information for a person
* [search_enrich_companies](docs/sdks/enrich/README.md#search_enrich_companies) - Search for companies
* [search_enrich_people](docs/sdks/enrich/README.md#search_enrich_people) - Search for people

### [Environment](docs/sdks/environment/README.md)

* [create_unified_environment](docs/sdks/environment/README.md#create_unified_environment) - Create new environments
* [list_unified_environments](docs/sdks/environment/README.md#list_unified_environments) - Returns all environments
* [remove_unified_environment](docs/sdks/environment/README.md#remove_unified_environment) - Remove an environment

### [Envvar](docs/sdks/envvar/README.md)

* [create_compute_envvar](docs/sdks/envvar/README.md#create_compute_envvar) - Create an envvar
* [get_compute_envvar](docs/sdks/envvar/README.md#get_compute_envvar) - Retrieve an envvar
* [list_compute_envvars](docs/sdks/envvar/README.md#list_compute_envvars) - List all envvars
* [patch_compute_envvar](docs/sdks/envvar/README.md#patch_compute_envvar) - Update an envvar
* [remove_compute_envvar](docs/sdks/envvar/README.md#remove_compute_envvar) - Remove an envvar
* [update_compute_envvar](docs/sdks/envvar/README.md#update_compute_envvar) - Update an envvar

### [Event](docs/sdks/event/README.md)

* [create_analytics_event](docs/sdks/event/README.md#create_analytics_event) - Create an event
* [create_calendar_event](docs/sdks/event/README.md#create_calendar_event) - Create an event
* [create_cdp_event](docs/sdks/event/README.md#create_cdp_event) - Create an event
* [create_crm_event](docs/sdks/event/README.md#create_crm_event) - Create an event
* [get_analytics_event](docs/sdks/event/README.md#get_analytics_event) - Retrieve an event
* [get_calendar_event](docs/sdks/event/README.md#get_calendar_event) - Retrieve an event
* [get_cdp_event](docs/sdks/event/README.md#get_cdp_event) - Retrieve an event
* [get_clubs_event](docs/sdks/event/README.md#get_clubs_event) - Retrieve an event
* [get_crm_event](docs/sdks/event/README.md#get_crm_event) - Retrieve an event
* [list_analytics_events](docs/sdks/event/README.md#list_analytics_events) - List all events
* [list_calendar_events](docs/sdks/event/README.md#list_calendar_events) - List all events
* [list_cdp_events](docs/sdks/event/README.md#list_cdp_events) - List all events
* [list_clubs_events](docs/sdks/event/README.md#list_clubs_events) - List all events
* [list_crm_events](docs/sdks/event/README.md#list_crm_events) - List all events
* [patch_calendar_event](docs/sdks/event/README.md#patch_calendar_event) - Update an event
* [patch_cdp_event](docs/sdks/event/README.md#patch_cdp_event) - Update an event
* [patch_crm_event](docs/sdks/event/README.md#patch_crm_event) - Update an event
* [patch_messaging_event](docs/sdks/event/README.md#patch_messaging_event) - Update an event
* [remove_calendar_event](docs/sdks/event/README.md#remove_calendar_event) - Remove an event
* [remove_cdp_event](docs/sdks/event/README.md#remove_cdp_event) - Remove an event
* [remove_crm_event](docs/sdks/event/README.md#remove_crm_event) - Remove an event
* [update_calendar_event](docs/sdks/event/README.md#update_calendar_event) - Update an event
* [update_cdp_event](docs/sdks/event/README.md#update_cdp_event) - Update an event
* [update_crm_event](docs/sdks/event/README.md#update_crm_event) - Update an event
* [update_messaging_event](docs/sdks/event/README.md#update_messaging_event) - Update an event

### [Expense](docs/sdks/expense/README.md)

* [create_accounting_expense](docs/sdks/expense/README.md#create_accounting_expense) - Create an expense
* [create_legal_expense](docs/sdks/expense/README.md#create_legal_expense) - Create an expense
* [get_accounting_expense](docs/sdks/expense/README.md#get_accounting_expense) - Retrieve an expense
* [get_legal_expense](docs/sdks/expense/README.md#get_legal_expense) - Retrieve an expense
* [list_accounting_expenses](docs/sdks/expense/README.md#list_accounting_expenses) - List all expenses
* [list_legal_expenses](docs/sdks/expense/README.md#list_legal_expenses) - List all expenses
* [patch_accounting_expense](docs/sdks/expense/README.md#patch_accounting_expense) - Update an expense
* [patch_legal_expense](docs/sdks/expense/README.md#patch_legal_expense) - Update an expense
* [remove_accounting_expense](docs/sdks/expense/README.md#remove_accounting_expense) - Remove an expense
* [remove_legal_expense](docs/sdks/expense/README.md#remove_legal_expense) - Remove an expense
* [update_accounting_expense](docs/sdks/expense/README.md#update_accounting_expense) - Update an expense
* [update_legal_expense](docs/sdks/expense/README.md#update_legal_expense) - Update an expense

### [Expensereport](docs/sdks/expensereport/README.md)

* [create_accounting_expensereport](docs/sdks/expensereport/README.md#create_accounting_expensereport) - Create an expensereport
* [get_accounting_expensereport](docs/sdks/expensereport/README.md#get_accounting_expensereport) - Retrieve an expensereport
* [list_accounting_expensereports](docs/sdks/expensereport/README.md#list_accounting_expensereports) - List all expensereports
* [patch_accounting_expensereport](docs/sdks/expensereport/README.md#patch_accounting_expensereport) - Update an expensereport
* [remove_accounting_expensereport](docs/sdks/expensereport/README.md#remove_accounting_expensereport) - Remove an expensereport
* [update_accounting_expensereport](docs/sdks/expensereport/README.md#update_accounting_expensereport) - Update an expensereport

### [Fax](docs/sdks/fax/README.md)

* [create_uc_fax](docs/sdks/fax/README.md#create_uc_fax) - Create a fax
* [get_uc_fax](docs/sdks/fax/README.md#get_uc_fax) - Retrieve a fax
* [list_uc_faxes](docs/sdks/fax/README.md#list_uc_faxes) - List all faxes
* [remove_uc_fax](docs/sdks/fax/README.md#remove_uc_fax) - Remove a fax

### [Feedback](docs/sdks/feedback/README.md)

* [create_performance_feedback](docs/sdks/feedback/README.md#create_performance_feedback) - Create a feedback
* [get_performance_feedback](docs/sdks/feedback/README.md#get_performance_feedback) - Retrieve a feedback
* [list_performance_feedbacks](docs/sdks/feedback/README.md#list_performance_feedbacks) - List all feedbacks

### [Fhir](docs/sdks/fhir/README.md)

* [get_fhir_allergyintolerance](docs/sdks/fhir/README.md#get_fhir_allergyintolerance) - Read a AllergyIntolerance
* [get_fhir_appointment](docs/sdks/fhir/README.md#get_fhir_appointment) - Read a Appointment
* [get_fhir_careplan](docs/sdks/fhir/README.md#get_fhir_careplan) - Read a CarePlan
* [get_fhir_condition](docs/sdks/fhir/README.md#get_fhir_condition) - Read a Condition
* [get_fhir_coverage](docs/sdks/fhir/README.md#get_fhir_coverage) - Read a Coverage
* [get_fhir_diagnosticreport](docs/sdks/fhir/README.md#get_fhir_diagnosticreport) - Read a DiagnosticReport
* [get_fhir_documentreference](docs/sdks/fhir/README.md#get_fhir_documentreference) - Read a DocumentReference
* [get_fhir_encounter](docs/sdks/fhir/README.md#get_fhir_encounter) - Read a Encounter
* [get_fhir_goal](docs/sdks/fhir/README.md#get_fhir_goal) - Read a Goal
* [get_fhir_immunization](docs/sdks/fhir/README.md#get_fhir_immunization) - Read a Immunization
* [get_fhir_location](docs/sdks/fhir/README.md#get_fhir_location) - Read a Location
* [get_fhir_medicationrequest](docs/sdks/fhir/README.md#get_fhir_medicationrequest) - Read a MedicationRequest
* [get_fhir_observation](docs/sdks/fhir/README.md#get_fhir_observation) - Read a Observation
* [get_fhir_patient](docs/sdks/fhir/README.md#get_fhir_patient) - Read a Patient
* [get_fhir_patient_dollar_everything](docs/sdks/fhir/README.md#get_fhir_patient_dollar_everything) - Get patient everything
* [get_fhir_practitioner](docs/sdks/fhir/README.md#get_fhir_practitioner) - Read a Practitioner
* [get_fhir_procedure](docs/sdks/fhir/README.md#get_fhir_procedure) - Read a Procedure
* [list_fhir_allergyintolerances](docs/sdks/fhir/README.md#list_fhir_allergyintolerances) - Search AllergyIntolerance resources
* [list_fhir_appointments](docs/sdks/fhir/README.md#list_fhir_appointments) - Search Appointment resources
* [list_fhir_careplans](docs/sdks/fhir/README.md#list_fhir_careplans) - Search CarePlan resources
* [list_fhir_conditions](docs/sdks/fhir/README.md#list_fhir_conditions) - Search Condition resources
* [list_fhir_coverages](docs/sdks/fhir/README.md#list_fhir_coverages) - Search Coverage resources
* [list_fhir_diagnosticreports](docs/sdks/fhir/README.md#list_fhir_diagnosticreports) - Search DiagnosticReport resources
* [list_fhir_documentreferences](docs/sdks/fhir/README.md#list_fhir_documentreferences) - Search DocumentReference resources
* [list_fhir_encounters](docs/sdks/fhir/README.md#list_fhir_encounters) - Search Encounter resources
* [list_fhir_goals](docs/sdks/fhir/README.md#list_fhir_goals) - Search Goal resources
* [list_fhir_immunizations](docs/sdks/fhir/README.md#list_fhir_immunizations) - Search Immunization resources
* [list_fhir_locations](docs/sdks/fhir/README.md#list_fhir_locations) - Search Location resources
* [list_fhir_medicationrequests](docs/sdks/fhir/README.md#list_fhir_medicationrequests) - Search MedicationRequest resources
* [list_fhir_metadatas](docs/sdks/fhir/README.md#list_fhir_metadatas) - Get the CapabilityStatement
* [list_fhir_observations](docs/sdks/fhir/README.md#list_fhir_observations) - Search Observation resources
* [list_fhir_patients](docs/sdks/fhir/README.md#list_fhir_patients) - Search Patient resources
* [list_fhir_practitioners](docs/sdks/fhir/README.md#list_fhir_practitioners) - Search Practitioner resources
* [list_fhir_procedures](docs/sdks/fhir/README.md#list_fhir_procedures) - Search Procedure resources

### [Fieldmapping](docs/sdks/fieldmapping/README.md)

* [create_unified_fieldmapping](docs/sdks/fieldmapping/README.md#create_unified_fieldmapping) - Create field mappings for an integration and object
* [get_unified_fieldmapping](docs/sdks/fieldmapping/README.md#get_unified_fieldmapping) - Retrieve field mappings
* [list_unified_fieldmappings](docs/sdks/fieldmapping/README.md#list_unified_fieldmappings) - List field mappings
* [patch_unified_fieldmapping](docs/sdks/fieldmapping/README.md#patch_unified_fieldmapping) - Update field mappings
* [remove_unified_fieldmapping](docs/sdks/fieldmapping/README.md#remove_unified_fieldmapping) - Remove field mappings
* [update_unified_fieldmapping](docs/sdks/fieldmapping/README.md#update_unified_fieldmapping) - Update field mappings

### [File](docs/sdks/file/README.md)

* [create_printing_file](docs/sdks/file/README.md#create_printing_file) - Create a file
* [create_storage_file](docs/sdks/file/README.md#create_storage_file) - Create a file
* [get_printing_file](docs/sdks/file/README.md#get_printing_file) - Retrieve a file
* [get_storage_file](docs/sdks/file/README.md#get_storage_file) - Retrieve a file
* [list_printing_files](docs/sdks/file/README.md#list_printing_files) - List all files
* [list_storage_files](docs/sdks/file/README.md#list_storage_files) - List all files
* [patch_storage_file](docs/sdks/file/README.md#patch_storage_file) - Update a file
* [remove_storage_file](docs/sdks/file/README.md#remove_storage_file) - Remove a file
* [update_storage_file](docs/sdks/file/README.md#update_storage_file) - Update a file

### [Form](docs/sdks/form/README.md)

* [create_forms_form](docs/sdks/form/README.md#create_forms_form) - Create a form
* [get_forms_form](docs/sdks/form/README.md#get_forms_form) - Retrieve a form
* [list_forms_forms](docs/sdks/form/README.md#list_forms_forms) - List all forms
* [patch_forms_form](docs/sdks/form/README.md#patch_forms_form) - Update a form
* [remove_forms_form](docs/sdks/form/README.md#remove_forms_form) - Remove a form
* [update_forms_form](docs/sdks/form/README.md#update_forms_form) - Update a form

### [Forms](docs/sdks/forms/README.md)

* [create_forms_form](docs/sdks/forms/README.md#create_forms_form) - Create a form
* [get_forms_form](docs/sdks/forms/README.md#get_forms_form) - Retrieve a form
* [get_forms_submission](docs/sdks/forms/README.md#get_forms_submission) - Retrieve a submission
* [list_forms_forms](docs/sdks/forms/README.md#list_forms_forms) - List all forms
* [list_forms_submissions](docs/sdks/forms/README.md#list_forms_submissions) - List all submissions
* [patch_forms_form](docs/sdks/forms/README.md#patch_forms_form) - Update a form
* [remove_forms_form](docs/sdks/forms/README.md#remove_forms_form) - Remove a form
* [update_forms_form](docs/sdks/forms/README.md#update_forms_form) - Update a form

### [Genai](docs/sdks/genai/README.md)

* [create_genai_agent](docs/sdks/genai/README.md#create_genai_agent) - Create an agent
* [create_genai_decision](docs/sdks/genai/README.md#create_genai_decision) - Create a decision
* [create_genai_embedding](docs/sdks/genai/README.md#create_genai_embedding) - Create an embedding
* [create_genai_memory](docs/sdks/genai/README.md#create_genai_memory) - Create a memory
* [create_genai_organization](docs/sdks/genai/README.md#create_genai_organization) - Create an organization
* [create_genai_prompt](docs/sdks/genai/README.md#create_genai_prompt) - Create a prompt
* [create_genai_task](docs/sdks/genai/README.md#create_genai_task) - Create a task
* [get_genai_agent](docs/sdks/genai/README.md#get_genai_agent) - Retrieve an agent
* [get_genai_conversation](docs/sdks/genai/README.md#get_genai_conversation) - Retrieve a conversation
* [get_genai_memory](docs/sdks/genai/README.md#get_genai_memory) - Retrieve a memory
* [get_genai_model](docs/sdks/genai/README.md#get_genai_model) - Retrieve a model
* [get_genai_organization](docs/sdks/genai/README.md#get_genai_organization) - Retrieve an organization
* [get_genai_skill](docs/sdks/genai/README.md#get_genai_skill) - Retrieve a skill
* [get_genai_task](docs/sdks/genai/README.md#get_genai_task) - Retrieve a task
* [list_genai_agents](docs/sdks/genai/README.md#list_genai_agents) - List all agents
* [list_genai_conversations](docs/sdks/genai/README.md#list_genai_conversations) - List all conversations
* [list_genai_memories](docs/sdks/genai/README.md#list_genai_memories) - List all memories
* [list_genai_models](docs/sdks/genai/README.md#list_genai_models) - List all models
* [list_genai_organizations](docs/sdks/genai/README.md#list_genai_organizations) - List all organizations
* [list_genai_skills](docs/sdks/genai/README.md#list_genai_skills) - List all skills
* [list_genai_tasks](docs/sdks/genai/README.md#list_genai_tasks) - List all tasks
* [patch_genai_agent](docs/sdks/genai/README.md#patch_genai_agent) - Update an agent
* [patch_genai_memory](docs/sdks/genai/README.md#patch_genai_memory) - Update a memory
* [patch_genai_organization](docs/sdks/genai/README.md#patch_genai_organization) - Update an organization
* [patch_genai_task](docs/sdks/genai/README.md#patch_genai_task) - Update a task
* [remove_genai_agent](docs/sdks/genai/README.md#remove_genai_agent) - Remove an agent
* [remove_genai_memory](docs/sdks/genai/README.md#remove_genai_memory) - Remove a memory
* [remove_genai_organization](docs/sdks/genai/README.md#remove_genai_organization) - Remove an organization
* [remove_genai_skill](docs/sdks/genai/README.md#remove_genai_skill) - Remove a skill
* [remove_genai_task](docs/sdks/genai/README.md#remove_genai_task) - Remove a task
* [update_genai_agent](docs/sdks/genai/README.md#update_genai_agent) - Update an agent
* [update_genai_memory](docs/sdks/genai/README.md#update_genai_memory) - Update a memory
* [update_genai_organization](docs/sdks/genai/README.md#update_genai_organization) - Update an organization
* [update_genai_task](docs/sdks/genai/README.md#update_genai_task) - Update a task

### [Goal](docs/sdks/goal/README.md)

* [create_performance_goal](docs/sdks/goal/README.md#create_performance_goal) - Create a goal
* [get_fhir_goal](docs/sdks/goal/README.md#get_fhir_goal) - Read a Goal
* [get_healthcare_goal](docs/sdks/goal/README.md#get_healthcare_goal) - Retrieve a goal
* [get_performance_goal](docs/sdks/goal/README.md#get_performance_goal) - Retrieve a goal
* [list_fhir_goals](docs/sdks/goal/README.md#list_fhir_goals) - Search Goal resources
* [list_healthcare_goals](docs/sdks/goal/README.md#list_healthcare_goals) - List all goals
* [list_performance_goals](docs/sdks/goal/README.md#list_performance_goals) - List all goals
* [patch_performance_goal](docs/sdks/goal/README.md#patch_performance_goal) - Update a goal
* [remove_performance_goal](docs/sdks/goal/README.md#remove_performance_goal) - Remove a goal
* [update_performance_goal](docs/sdks/goal/README.md#update_performance_goal) - Update a goal

### [Gputype](docs/sdks/gputype/README.md)

* [get_compute_gputype](docs/sdks/gputype/README.md#get_compute_gputype) - Retrieve a gputype
* [list_compute_gputypes](docs/sdks/gputype/README.md#list_compute_gputypes) - List all gputypes

### [Group](docs/sdks/group/README.md)

* [create_ads_group](docs/sdks/group/README.md#create_ads_group) - Create a group
* [create_hris_group](docs/sdks/group/README.md#create_hris_group) - Create a group
* [create_scim_groups](docs/sdks/group/README.md#create_scim_groups) - Create group
* [get_ads_group](docs/sdks/group/README.md#get_ads_group) - Retrieve a group
* [get_clubs_group](docs/sdks/group/README.md#get_clubs_group) - Retrieve a group
* [get_hris_group](docs/sdks/group/README.md#get_hris_group) - Retrieve a group
* [get_scim_groups](docs/sdks/group/README.md#get_scim_groups) - Get group
* [list_ads_groups](docs/sdks/group/README.md#list_ads_groups) - List all groups
* [list_clubs_groups](docs/sdks/group/README.md#list_clubs_groups) - List all groups
* [list_hris_groups](docs/sdks/group/README.md#list_hris_groups) - List all groups
* [list_scim_groups](docs/sdks/group/README.md#list_scim_groups) - List groups
* [patch_ads_group](docs/sdks/group/README.md#patch_ads_group) - Update a group
* [patch_hris_group](docs/sdks/group/README.md#patch_hris_group) - Update a group
* [patch_scim_groups](docs/sdks/group/README.md#patch_scim_groups) - Update group
* [remove_ads_group](docs/sdks/group/README.md#remove_ads_group) - Remove a group
* [remove_hris_group](docs/sdks/group/README.md#remove_hris_group) - Remove a group
* [remove_scim_groups](docs/sdks/group/README.md#remove_scim_groups) - Delete group
* [update_ads_group](docs/sdks/group/README.md#update_ads_group) - Update a group
* [update_hris_group](docs/sdks/group/README.md#update_hris_group) - Update a group
* [update_scim_groups](docs/sdks/group/README.md#update_scim_groups) - Update group

### [Guest](docs/sdks/guest/README.md)

* [create_property_guest](docs/sdks/guest/README.md#create_property_guest) - Create a guest
* [get_property_guest](docs/sdks/guest/README.md#get_property_guest) - Retrieve a guest
* [list_property_guests](docs/sdks/guest/README.md#list_property_guests) - List all guests
* [patch_property_guest](docs/sdks/guest/README.md#patch_property_guest) - Update a guest
* [remove_property_guest](docs/sdks/guest/README.md#remove_property_guest) - Remove a guest
* [update_property_guest](docs/sdks/guest/README.md#update_property_guest) - Update a guest

### [Healthcare](docs/sdks/healthcare/README.md)

* [create_healthcare_appointment](docs/sdks/healthcare/README.md#create_healthcare_appointment) - Create an appointment
* [create_healthcare_document](docs/sdks/healthcare/README.md#create_healthcare_document) - Create a document
* [create_healthcare_observation](docs/sdks/healthcare/README.md#create_healthcare_observation) - Create an observation
* [create_healthcare_patient](docs/sdks/healthcare/README.md#create_healthcare_patient) - Create a patient
* [get_healthcare_allergy](docs/sdks/healthcare/README.md#get_healthcare_allergy) - Retrieve an allergy
* [get_healthcare_appointment](docs/sdks/healthcare/README.md#get_healthcare_appointment) - Retrieve an appointment
* [get_healthcare_careplan](docs/sdks/healthcare/README.md#get_healthcare_careplan) - Retrieve a careplan
* [get_healthcare_condition](docs/sdks/healthcare/README.md#get_healthcare_condition) - Retrieve a condition
* [get_healthcare_coverage](docs/sdks/healthcare/README.md#get_healthcare_coverage) - Retrieve a coverage
* [get_healthcare_document](docs/sdks/healthcare/README.md#get_healthcare_document) - Retrieve a document
* [get_healthcare_encounter](docs/sdks/healthcare/README.md#get_healthcare_encounter) - Retrieve an encounter
* [get_healthcare_goal](docs/sdks/healthcare/README.md#get_healthcare_goal) - Retrieve a goal
* [get_healthcare_immunization](docs/sdks/healthcare/README.md#get_healthcare_immunization) - Retrieve an immunization
* [get_healthcare_location](docs/sdks/healthcare/README.md#get_healthcare_location) - Retrieve a location
* [get_healthcare_medication](docs/sdks/healthcare/README.md#get_healthcare_medication) - Retrieve a medication
* [get_healthcare_observation](docs/sdks/healthcare/README.md#get_healthcare_observation) - Retrieve an observation
* [get_healthcare_patient](docs/sdks/healthcare/README.md#get_healthcare_patient) - Retrieve a patient
* [get_healthcare_patient_record](docs/sdks/healthcare/README.md#get_healthcare_patient_record) - Retrieve a patient record
* [get_healthcare_practitioner](docs/sdks/healthcare/README.md#get_healthcare_practitioner) - Retrieve a practitioner
* [get_healthcare_procedure](docs/sdks/healthcare/README.md#get_healthcare_procedure) - Retrieve a procedure
* [get_healthcare_report](docs/sdks/healthcare/README.md#get_healthcare_report) - Retrieve a report
* [get_healthcare_slot](docs/sdks/healthcare/README.md#get_healthcare_slot) - Retrieve a slot
* [list_healthcare_allergies](docs/sdks/healthcare/README.md#list_healthcare_allergies) - List all allergies
* [list_healthcare_appointments](docs/sdks/healthcare/README.md#list_healthcare_appointments) - List all appointments
* [list_healthcare_careplans](docs/sdks/healthcare/README.md#list_healthcare_careplans) - List all careplans
* [list_healthcare_conditions](docs/sdks/healthcare/README.md#list_healthcare_conditions) - List all conditions
* [list_healthcare_coverages](docs/sdks/healthcare/README.md#list_healthcare_coverages) - List all coverages
* [list_healthcare_documents](docs/sdks/healthcare/README.md#list_healthcare_documents) - List all documents
* [list_healthcare_encounters](docs/sdks/healthcare/README.md#list_healthcare_encounters) - List all encounters
* [list_healthcare_goals](docs/sdks/healthcare/README.md#list_healthcare_goals) - List all goals
* [list_healthcare_immunizations](docs/sdks/healthcare/README.md#list_healthcare_immunizations) - List all immunizations
* [list_healthcare_locations](docs/sdks/healthcare/README.md#list_healthcare_locations) - List all locations
* [list_healthcare_medications](docs/sdks/healthcare/README.md#list_healthcare_medications) - List all medications
* [list_healthcare_observations](docs/sdks/healthcare/README.md#list_healthcare_observations) - List all observations
* [list_healthcare_patients](docs/sdks/healthcare/README.md#list_healthcare_patients) - List all patients
* [list_healthcare_practitioners](docs/sdks/healthcare/README.md#list_healthcare_practitioners) - List all practitioners
* [list_healthcare_procedures](docs/sdks/healthcare/README.md#list_healthcare_procedures) - List all procedures
* [list_healthcare_reports](docs/sdks/healthcare/README.md#list_healthcare_reports) - List all reports
* [list_healthcare_slots](docs/sdks/healthcare/README.md#list_healthcare_slots) - List all slots
* [patch_healthcare_appointment](docs/sdks/healthcare/README.md#patch_healthcare_appointment) - Update an appointment
* [patch_healthcare_patient](docs/sdks/healthcare/README.md#patch_healthcare_patient) - Update a patient
* [remove_healthcare_appointment](docs/sdks/healthcare/README.md#remove_healthcare_appointment) - Remove an appointment
* [update_healthcare_appointment](docs/sdks/healthcare/README.md#update_healthcare_appointment) - Update an appointment
* [update_healthcare_patient](docs/sdks/healthcare/README.md#update_healthcare_patient) - Update a patient

### [Hris](docs/sdks/hris/README.md)

* [create_hris_attendance](docs/sdks/hris/README.md#create_hris_attendance) - Create an attendance
* [create_hris_bankaccount](docs/sdks/hris/README.md#create_hris_bankaccount) - Create a bankaccount
* [create_hris_benefit](docs/sdks/hris/README.md#create_hris_benefit) - Create a benefit
* [create_hris_company](docs/sdks/hris/README.md#create_hris_company) - Create a company
* [create_hris_deduction](docs/sdks/hris/README.md#create_hris_deduction) - Create a deduction
* [create_hris_device](docs/sdks/hris/README.md#create_hris_device) - Create a device
* [create_hris_document](docs/sdks/hris/README.md#create_hris_document) - Create a document
* [create_hris_earning](docs/sdks/hris/README.md#create_hris_earning) - Create an earning
* [create_hris_employee](docs/sdks/hris/README.md#create_hris_employee) - Create an employee
* [create_hris_group](docs/sdks/hris/README.md#create_hris_group) - Create a group
* [create_hris_job](docs/sdks/hris/README.md#create_hris_job) - Create a job
* [create_hris_location](docs/sdks/hris/README.md#create_hris_location) - Create a location
* [create_hris_taxonomy](docs/sdks/hris/README.md#create_hris_taxonomy) - Create a taxonomy
* [create_hris_taxwithholding](docs/sdks/hris/README.md#create_hris_taxwithholding) - Create a taxwithholding
* [create_hris_timeoff](docs/sdks/hris/README.md#create_hris_timeoff) - Create a timeoff
* [create_hris_timeshift](docs/sdks/hris/README.md#create_hris_timeshift) - Create a timeshift
* [get_hris_attendance](docs/sdks/hris/README.md#get_hris_attendance) - Retrieve an attendance
* [get_hris_bankaccount](docs/sdks/hris/README.md#get_hris_bankaccount) - Retrieve a bankaccount
* [get_hris_benefit](docs/sdks/hris/README.md#get_hris_benefit) - Retrieve a benefit
* [get_hris_company](docs/sdks/hris/README.md#get_hris_company) - Retrieve a company
* [get_hris_deduction](docs/sdks/hris/README.md#get_hris_deduction) - Retrieve a deduction
* [get_hris_device](docs/sdks/hris/README.md#get_hris_device) - Retrieve a device
* [get_hris_document](docs/sdks/hris/README.md#get_hris_document) - Retrieve a document
* [get_hris_earning](docs/sdks/hris/README.md#get_hris_earning) - Retrieve an earning
* [get_hris_employee](docs/sdks/hris/README.md#get_hris_employee) - Retrieve an employee
* [get_hris_group](docs/sdks/hris/README.md#get_hris_group) - Retrieve a group
* [get_hris_job](docs/sdks/hris/README.md#get_hris_job) - Retrieve a job
* [get_hris_location](docs/sdks/hris/README.md#get_hris_location) - Retrieve a location
* [get_hris_paycode](docs/sdks/hris/README.md#get_hris_paycode) - Retrieve a paycode
* [get_hris_payroll](docs/sdks/hris/README.md#get_hris_payroll) - Retrieve a payroll
* [get_hris_payslip](docs/sdks/hris/README.md#get_hris_payslip) - Retrieve a payslip
* [get_hris_taxonomy](docs/sdks/hris/README.md#get_hris_taxonomy) - Retrieve a taxonomy
* [get_hris_taxwithholding](docs/sdks/hris/README.md#get_hris_taxwithholding) - Retrieve a taxwithholding
* [get_hris_timeoff](docs/sdks/hris/README.md#get_hris_timeoff) - Retrieve a timeoff
* [get_hris_timeshift](docs/sdks/hris/README.md#get_hris_timeshift) - Retrieve a timeshift
* [list_hris_attendances](docs/sdks/hris/README.md#list_hris_attendances) - List all attendances
* [list_hris_bankaccounts](docs/sdks/hris/README.md#list_hris_bankaccounts) - List all bankaccounts
* [list_hris_benefits](docs/sdks/hris/README.md#list_hris_benefits) - List all benefits
* [list_hris_companies](docs/sdks/hris/README.md#list_hris_companies) - List all companies
* [list_hris_deductions](docs/sdks/hris/README.md#list_hris_deductions) - List all deductions
* [list_hris_devices](docs/sdks/hris/README.md#list_hris_devices) - List all devices
* [list_hris_documents](docs/sdks/hris/README.md#list_hris_documents) - List all documents
* [list_hris_earnings](docs/sdks/hris/README.md#list_hris_earnings) - List all earnings
* [list_hris_employees](docs/sdks/hris/README.md#list_hris_employees) - List all employees
* [list_hris_groups](docs/sdks/hris/README.md#list_hris_groups) - List all groups
* [list_hris_jobs](docs/sdks/hris/README.md#list_hris_jobs) - List all jobs
* [list_hris_locations](docs/sdks/hris/README.md#list_hris_locations) - List all locations
* [list_hris_paycodes](docs/sdks/hris/README.md#list_hris_paycodes) - List all paycodes
* [list_hris_payrolls](docs/sdks/hris/README.md#list_hris_payrolls) - List all payrolls
* [list_hris_payslips](docs/sdks/hris/README.md#list_hris_payslips) - List all payslips
* [list_hris_taxonomies](docs/sdks/hris/README.md#list_hris_taxonomies) - List all taxonomies
* [list_hris_taxwithholdings](docs/sdks/hris/README.md#list_hris_taxwithholdings) - List all taxwithholdings
* [list_hris_timeoffs](docs/sdks/hris/README.md#list_hris_timeoffs) - List all timeoffs
* [list_hris_timeshifts](docs/sdks/hris/README.md#list_hris_timeshifts) - List all timeshifts
* [patch_hris_attendance](docs/sdks/hris/README.md#patch_hris_attendance) - Update an attendance
* [patch_hris_bankaccount](docs/sdks/hris/README.md#patch_hris_bankaccount) - Update a bankaccount
* [patch_hris_benefit](docs/sdks/hris/README.md#patch_hris_benefit) - Update a benefit
* [patch_hris_company](docs/sdks/hris/README.md#patch_hris_company) - Update a company
* [patch_hris_deduction](docs/sdks/hris/README.md#patch_hris_deduction) - Update a deduction
* [patch_hris_device](docs/sdks/hris/README.md#patch_hris_device) - Update a device
* [patch_hris_document](docs/sdks/hris/README.md#patch_hris_document) - Update a document
* [patch_hris_earning](docs/sdks/hris/README.md#patch_hris_earning) - Update an earning
* [patch_hris_employee](docs/sdks/hris/README.md#patch_hris_employee) - Update an employee
* [patch_hris_group](docs/sdks/hris/README.md#patch_hris_group) - Update a group
* [patch_hris_job](docs/sdks/hris/README.md#patch_hris_job) - Update a job
* [patch_hris_location](docs/sdks/hris/README.md#patch_hris_location) - Update a location
* [patch_hris_taxonomy](docs/sdks/hris/README.md#patch_hris_taxonomy) - Update a taxonomy
* [patch_hris_taxwithholding](docs/sdks/hris/README.md#patch_hris_taxwithholding) - Update a taxwithholding
* [patch_hris_timeoff](docs/sdks/hris/README.md#patch_hris_timeoff) - Update a timeoff
* [patch_hris_timeshift](docs/sdks/hris/README.md#patch_hris_timeshift) - Update a timeshift
* [remove_hris_attendance](docs/sdks/hris/README.md#remove_hris_attendance) - Remove an attendance
* [remove_hris_bankaccount](docs/sdks/hris/README.md#remove_hris_bankaccount) - Remove a bankaccount
* [remove_hris_benefit](docs/sdks/hris/README.md#remove_hris_benefit) - Remove a benefit
* [remove_hris_company](docs/sdks/hris/README.md#remove_hris_company) - Remove a company
* [remove_hris_deduction](docs/sdks/hris/README.md#remove_hris_deduction) - Remove a deduction
* [remove_hris_device](docs/sdks/hris/README.md#remove_hris_device) - Remove a device
* [remove_hris_document](docs/sdks/hris/README.md#remove_hris_document) - Remove a document
* [remove_hris_earning](docs/sdks/hris/README.md#remove_hris_earning) - Remove an earning
* [remove_hris_employee](docs/sdks/hris/README.md#remove_hris_employee) - Remove an employee
* [remove_hris_group](docs/sdks/hris/README.md#remove_hris_group) - Remove a group
* [remove_hris_job](docs/sdks/hris/README.md#remove_hris_job) - Remove a job
* [remove_hris_location](docs/sdks/hris/README.md#remove_hris_location) - Remove a location
* [remove_hris_taxonomy](docs/sdks/hris/README.md#remove_hris_taxonomy) - Remove a taxonomy
* [remove_hris_taxwithholding](docs/sdks/hris/README.md#remove_hris_taxwithholding) - Remove a taxwithholding
* [remove_hris_timeoff](docs/sdks/hris/README.md#remove_hris_timeoff) - Remove a timeoff
* [remove_hris_timeshift](docs/sdks/hris/README.md#remove_hris_timeshift) - Remove a timeshift
* [update_hris_attendance](docs/sdks/hris/README.md#update_hris_attendance) - Update an attendance
* [update_hris_bankaccount](docs/sdks/hris/README.md#update_hris_bankaccount) - Update a bankaccount
* [update_hris_benefit](docs/sdks/hris/README.md#update_hris_benefit) - Update a benefit
* [update_hris_company](docs/sdks/hris/README.md#update_hris_company) - Update a company
* [update_hris_deduction](docs/sdks/hris/README.md#update_hris_deduction) - Update a deduction
* [update_hris_device](docs/sdks/hris/README.md#update_hris_device) - Update a device
* [update_hris_document](docs/sdks/hris/README.md#update_hris_document) - Update a document
* [update_hris_earning](docs/sdks/hris/README.md#update_hris_earning) - Update an earning
* [update_hris_employee](docs/sdks/hris/README.md#update_hris_employee) - Update an employee
* [update_hris_group](docs/sdks/hris/README.md#update_hris_group) - Update a group
* [update_hris_job](docs/sdks/hris/README.md#update_hris_job) - Update a job
* [update_hris_location](docs/sdks/hris/README.md#update_hris_location) - Update a location
* [update_hris_taxonomy](docs/sdks/hris/README.md#update_hris_taxonomy) - Update a taxonomy
* [update_hris_taxwithholding](docs/sdks/hris/README.md#update_hris_taxwithholding) - Update a taxwithholding
* [update_hris_timeoff](docs/sdks/hris/README.md#update_hris_timeoff) - Update a timeoff
* [update_hris_timeshift](docs/sdks/hris/README.md#update_hris_timeshift) - Update a timeshift

### [Immunization](docs/sdks/immunization/README.md)

* [get_fhir_immunization](docs/sdks/immunization/README.md#get_fhir_immunization) - Read a Immunization
* [get_healthcare_immunization](docs/sdks/immunization/README.md#get_healthcare_immunization) - Retrieve an immunization
* [list_fhir_immunizations](docs/sdks/immunization/README.md#list_fhir_immunizations) - Search Immunization resources
* [list_healthcare_immunizations](docs/sdks/immunization/README.md#list_healthcare_immunizations) - List all immunizations

### [Insertionorder](docs/sdks/insertionorder/README.md)

* [create_ads_insertionorder](docs/sdks/insertionorder/README.md#create_ads_insertionorder) - Create an insertionorder
* [get_ads_insertionorder](docs/sdks/insertionorder/README.md#get_ads_insertionorder) - Retrieve an insertionorder
* [list_ads_insertionorders](docs/sdks/insertionorder/README.md#list_ads_insertionorders) - List all insertionorders
* [patch_ads_insertionorder](docs/sdks/insertionorder/README.md#patch_ads_insertionorder) - Update an insertionorder
* [remove_ads_insertionorder](docs/sdks/insertionorder/README.md#remove_ads_insertionorder) - Remove an insertionorder
* [update_ads_insertionorder](docs/sdks/insertionorder/README.md#update_ads_insertionorder) - Update an insertionorder

### [Insight](docs/sdks/insight/README.md)

* [get_social_insight](docs/sdks/insight/README.md#get_social_insight) - Retrieve an insight
* [list_social_insights](docs/sdks/insight/README.md#list_social_insights) - List all insights

### [Inspection](docs/sdks/inspection/README.md)

* [create_qms_inspection](docs/sdks/inspection/README.md#create_qms_inspection) - Create an inspection
* [get_qms_inspection](docs/sdks/inspection/README.md#get_qms_inspection) - Retrieve an inspection
* [list_qms_inspections](docs/sdks/inspection/README.md#list_qms_inspections) - List all inspections
* [patch_qms_inspection](docs/sdks/inspection/README.md#patch_qms_inspection) - Update an inspection
* [update_qms_inspection](docs/sdks/inspection/README.md#update_qms_inspection) - Update an inspection

### [Instance](docs/sdks/instance/README.md)

* [create_compute_instance](docs/sdks/instance/README.md#create_compute_instance) - Create an instance
* [get_compute_instance](docs/sdks/instance/README.md#get_compute_instance) - Retrieve an instance
* [list_compute_instances](docs/sdks/instance/README.md#list_compute_instances) - List all instances
* [patch_compute_instance](docs/sdks/instance/README.md#patch_compute_instance) - Update an instance
* [remove_compute_instance](docs/sdks/instance/README.md#remove_compute_instance) - Remove an instance
* [update_compute_instance](docs/sdks/instance/README.md#update_compute_instance) - Update an instance

### [Instructor](docs/sdks/instructor/README.md)

* [create_lms_instructor](docs/sdks/instructor/README.md#create_lms_instructor) - Create an instructor
* [get_lms_instructor](docs/sdks/instructor/README.md#get_lms_instructor) - Retrieve an instructor
* [list_lms_instructors](docs/sdks/instructor/README.md#list_lms_instructors) - List all instructors
* [patch_lms_instructor](docs/sdks/instructor/README.md#patch_lms_instructor) - Update an instructor
* [remove_lms_instructor](docs/sdks/instructor/README.md#remove_lms_instructor) - Remove an instructor
* [update_lms_instructor](docs/sdks/instructor/README.md#update_lms_instructor) - Update an instructor

### [Integration](docs/sdks/integration/README.md)

* [get_unified_integration_auth](docs/sdks/integration/README.md#get_unified_integration_auth) - Authorize or re-authorize a connection
* [list_unified_integration_workspaces](docs/sdks/integration/README.md#list_unified_integration_workspaces) - Returns all activated integrations in a workspace
* [list_unified_integrations](docs/sdks/integration/README.md#list_unified_integrations) - Returns all integrations

### [Interview](docs/sdks/interview/README.md)

* [create_ats_interview](docs/sdks/interview/README.md#create_ats_interview) - Create an interview
* [get_ats_interview](docs/sdks/interview/README.md#get_ats_interview) - Retrieve an interview
* [list_ats_interviews](docs/sdks/interview/README.md#list_ats_interviews) - List all interviews
* [patch_ats_interview](docs/sdks/interview/README.md#patch_ats_interview) - Update an interview
* [remove_ats_interview](docs/sdks/interview/README.md#remove_ats_interview) - Remove an interview
* [update_ats_interview](docs/sdks/interview/README.md#update_ats_interview) - Update an interview

### [Inventory](docs/sdks/inventory/README.md)

* [create_commerce_inventory](docs/sdks/inventory/README.md#create_commerce_inventory) - Create an inventory
* [get_ads_inventory](docs/sdks/inventory/README.md#get_ads_inventory) - Retrieve an inventory
* [get_commerce_inventory](docs/sdks/inventory/README.md#get_commerce_inventory) - Retrieve an inventory
* [list_ads_inventories](docs/sdks/inventory/README.md#list_ads_inventories) - List all inventories
* [list_commerce_inventories](docs/sdks/inventory/README.md#list_commerce_inventories) - List all inventories
* [patch_commerce_inventory](docs/sdks/inventory/README.md#patch_commerce_inventory) - Update an inventory
* [remove_commerce_inventory](docs/sdks/inventory/README.md#remove_commerce_inventory) - Remove an inventory
* [update_commerce_inventory](docs/sdks/inventory/README.md#update_commerce_inventory) - Update an inventory

### [Invoice](docs/sdks/invoice/README.md)

* [create_accounting_invoice](docs/sdks/invoice/README.md#create_accounting_invoice) - Create an invoice
* [get_accounting_invoice](docs/sdks/invoice/README.md#get_accounting_invoice) - Retrieve an invoice
* [list_accounting_invoices](docs/sdks/invoice/README.md#list_accounting_invoices) - List all invoices
* [patch_accounting_invoice](docs/sdks/invoice/README.md#patch_accounting_invoice) - Update an invoice
* [remove_accounting_invoice](docs/sdks/invoice/README.md#remove_accounting_invoice) - Remove an invoice
* [update_accounting_invoice](docs/sdks/invoice/README.md#update_accounting_invoice) - Update an invoice

### [Issue](docs/sdks/issue/README.md)

* [create_qms_issue](docs/sdks/issue/README.md#create_qms_issue) - Create an issue
* [get_qms_issue](docs/sdks/issue/README.md#get_qms_issue) - Retrieve an issue
* [get_unified_issue](docs/sdks/issue/README.md#get_unified_issue) - Retrieve support issue
* [list_qms_issues](docs/sdks/issue/README.md#list_qms_issues) - List all issues
* [list_unified_issues](docs/sdks/issue/README.md#list_unified_issues) - List support issues
* [patch_qms_issue](docs/sdks/issue/README.md#patch_qms_issue) - Update an issue
* [update_qms_issue](docs/sdks/issue/README.md#update_qms_issue) - Update an issue

### [Item](docs/sdks/item/README.md)

* [create_commerce_item](docs/sdks/item/README.md#create_commerce_item) - Create an item
* [get_commerce_item](docs/sdks/item/README.md#get_commerce_item) - Retrieve an item
* [list_commerce_items](docs/sdks/item/README.md#list_commerce_items) - List all items
* [patch_commerce_item](docs/sdks/item/README.md#patch_commerce_item) - Update an item
* [remove_commerce_item](docs/sdks/item/README.md#remove_commerce_item) - Remove an item
* [update_commerce_item](docs/sdks/item/README.md#update_commerce_item) - Update an item

### [Itemvariant](docs/sdks/itemvariant/README.md)

* [create_commerce_itemvariant](docs/sdks/itemvariant/README.md#create_commerce_itemvariant) - Create an itemvariant
* [get_commerce_itemvariant](docs/sdks/itemvariant/README.md#get_commerce_itemvariant) - Retrieve an itemvariant
* [list_commerce_itemvariants](docs/sdks/itemvariant/README.md#list_commerce_itemvariants) - List all itemvariants
* [patch_commerce_itemvariant](docs/sdks/itemvariant/README.md#patch_commerce_itemvariant) - Update an itemvariant
* [remove_commerce_itemvariant](docs/sdks/itemvariant/README.md#remove_commerce_itemvariant) - Remove an itemvariant
* [update_commerce_itemvariant](docs/sdks/itemvariant/README.md#update_commerce_itemvariant) - Update an itemvariant

### [Job](docs/sdks/job/README.md)

* [create_ats_job](docs/sdks/job/README.md#create_ats_job) - Create a job
* [create_hris_job](docs/sdks/job/README.md#create_hris_job) - Create a job
* [get_ats_job](docs/sdks/job/README.md#get_ats_job) - Retrieve a job
* [get_hris_job](docs/sdks/job/README.md#get_hris_job) - Retrieve a job
* [list_ats_jobs](docs/sdks/job/README.md#list_ats_jobs) - List all jobs
* [list_hris_jobs](docs/sdks/job/README.md#list_hris_jobs) - List all jobs
* [patch_ats_job](docs/sdks/job/README.md#patch_ats_job) - Update a job
* [patch_hris_job](docs/sdks/job/README.md#patch_hris_job) - Update a job
* [remove_ats_job](docs/sdks/job/README.md#remove_ats_job) - Remove a job
* [remove_hris_job](docs/sdks/job/README.md#remove_hris_job) - Remove a job
* [update_ats_job](docs/sdks/job/README.md#update_ats_job) - Update a job
* [update_hris_job](docs/sdks/job/README.md#update_hris_job) - Update a job

### [Journal](docs/sdks/journal/README.md)

* [create_accounting_journal](docs/sdks/journal/README.md#create_accounting_journal) - Create a journal
* [get_accounting_journal](docs/sdks/journal/README.md#get_accounting_journal) - Retrieve a journal
* [list_accounting_journals](docs/sdks/journal/README.md#list_accounting_journals) - List all journals
* [patch_accounting_journal](docs/sdks/journal/README.md#patch_accounting_journal) - Update a journal
* [remove_accounting_journal](docs/sdks/journal/README.md#remove_accounting_journal) - Remove a journal
* [update_accounting_journal](docs/sdks/journal/README.md#update_accounting_journal) - Update a journal

### [Key](docs/sdks/key/README.md)

* [create_compute_key](docs/sdks/key/README.md#create_compute_key) - Create a key
* [get_compute_key](docs/sdks/key/README.md#get_compute_key) - Retrieve a key
* [list_compute_keys](docs/sdks/key/README.md#list_compute_keys) - List all keys
* [patch_compute_key](docs/sdks/key/README.md#patch_compute_key) - Update a key
* [remove_compute_key](docs/sdks/key/README.md#remove_compute_key) - Remove a key
* [update_compute_key](docs/sdks/key/README.md#update_compute_key) - Update a key

### [Keyword](docs/sdks/keyword/README.md)

* [create_ads_keyword](docs/sdks/keyword/README.md#create_ads_keyword) - Create a keyword
* [get_ads_keyword](docs/sdks/keyword/README.md#get_ads_keyword) - Retrieve a keyword
* [list_ads_keywords](docs/sdks/keyword/README.md#list_ads_keywords) - List all keywords
* [patch_ads_keyword](docs/sdks/keyword/README.md#patch_ads_keyword) - Update a keyword
* [remove_ads_keyword](docs/sdks/keyword/README.md#remove_ads_keyword) - Remove a keyword
* [update_ads_keyword](docs/sdks/keyword/README.md#update_ads_keyword) - Update a keyword

### [Kms](docs/sdks/kms/README.md)

* [create_kms_comment](docs/sdks/kms/README.md#create_kms_comment) - Create a comment
* [create_kms_page](docs/sdks/kms/README.md#create_kms_page) - Create a page
* [create_kms_space](docs/sdks/kms/README.md#create_kms_space) - Create a space
* [get_kms_comment](docs/sdks/kms/README.md#get_kms_comment) - Retrieve a comment
* [get_kms_page](docs/sdks/kms/README.md#get_kms_page) - Retrieve a page
* [get_kms_space](docs/sdks/kms/README.md#get_kms_space) - Retrieve a space
* [list_kms_comments](docs/sdks/kms/README.md#list_kms_comments) - List all comments
* [list_kms_pages](docs/sdks/kms/README.md#list_kms_pages) - List all pages
* [list_kms_spaces](docs/sdks/kms/README.md#list_kms_spaces) - List all spaces
* [patch_kms_comment](docs/sdks/kms/README.md#patch_kms_comment) - Update a comment
* [patch_kms_page](docs/sdks/kms/README.md#patch_kms_page) - Update a page
* [patch_kms_space](docs/sdks/kms/README.md#patch_kms_space) - Update a space
* [remove_kms_comment](docs/sdks/kms/README.md#remove_kms_comment) - Remove a comment
* [remove_kms_page](docs/sdks/kms/README.md#remove_kms_page) - Remove a page
* [remove_kms_space](docs/sdks/kms/README.md#remove_kms_space) - Remove a space
* [update_kms_comment](docs/sdks/kms/README.md#update_kms_comment) - Update a comment
* [update_kms_page](docs/sdks/kms/README.md#update_kms_page) - Update a page
* [update_kms_space](docs/sdks/kms/README.md#update_kms_space) - Update a space

### [Label](docs/sdks/label/README.md)

* [create_shipping_label](docs/sdks/label/README.md#create_shipping_label) - Create a label
* [get_shipping_label](docs/sdks/label/README.md#get_shipping_label) - Retrieve a label
* [list_shipping_labels](docs/sdks/label/README.md#list_shipping_labels) - List all labels
* [patch_shipping_label](docs/sdks/label/README.md#patch_shipping_label) - Update a label
* [remove_shipping_label](docs/sdks/label/README.md#remove_shipping_label) - Remove a label
* [update_shipping_label](docs/sdks/label/README.md#update_shipping_label) - Update a label

### [Lead](docs/sdks/lead/README.md)

* [create_crm_lead](docs/sdks/lead/README.md#create_crm_lead) - Create a lead
* [get_crm_lead](docs/sdks/lead/README.md#get_crm_lead) - Retrieve a lead
* [list_crm_leads](docs/sdks/lead/README.md#list_crm_leads) - List all leads
* [patch_crm_lead](docs/sdks/lead/README.md#patch_crm_lead) - Update a lead
* [remove_crm_lead](docs/sdks/lead/README.md#remove_crm_lead) - Remove a lead
* [update_crm_lead](docs/sdks/lead/README.md#update_crm_lead) - Update a lead

### [Lease](docs/sdks/lease/README.md)

* [create_property_lease](docs/sdks/lease/README.md#create_property_lease) - Create a lease
* [get_property_lease](docs/sdks/lease/README.md#get_property_lease) - Retrieve a lease
* [list_property_leases](docs/sdks/lease/README.md#list_property_leases) - List all leases
* [patch_property_lease](docs/sdks/lease/README.md#patch_property_lease) - Update a lease
* [remove_property_lease](docs/sdks/lease/README.md#remove_property_lease) - Remove a lease
* [update_property_lease](docs/sdks/lease/README.md#update_property_lease) - Update a lease

### [Legal](docs/sdks/legal/README.md)

* [create_legal_expense](docs/sdks/legal/README.md#create_legal_expense) - Create an expense
* [create_legal_matter](docs/sdks/legal/README.md#create_legal_matter) - Create a matter
* [create_legal_practicearea](docs/sdks/legal/README.md#create_legal_practicearea) - Create a practicearea
* [create_legal_timeentry](docs/sdks/legal/README.md#create_legal_timeentry) - Create a timeentry
* [get_legal_expense](docs/sdks/legal/README.md#get_legal_expense) - Retrieve an expense
* [get_legal_matter](docs/sdks/legal/README.md#get_legal_matter) - Retrieve a matter
* [get_legal_practicearea](docs/sdks/legal/README.md#get_legal_practicearea) - Retrieve a practicearea
* [get_legal_timeentry](docs/sdks/legal/README.md#get_legal_timeentry) - Retrieve a timeentry
* [list_legal_expenses](docs/sdks/legal/README.md#list_legal_expenses) - List all expenses
* [list_legal_matters](docs/sdks/legal/README.md#list_legal_matters) - List all matters
* [list_legal_practiceareas](docs/sdks/legal/README.md#list_legal_practiceareas) - List all practiceareas
* [list_legal_timeentries](docs/sdks/legal/README.md#list_legal_timeentries) - List all timeentries
* [patch_legal_expense](docs/sdks/legal/README.md#patch_legal_expense) - Update an expense
* [patch_legal_matter](docs/sdks/legal/README.md#patch_legal_matter) - Update a matter
* [patch_legal_practicearea](docs/sdks/legal/README.md#patch_legal_practicearea) - Update a practicearea
* [patch_legal_timeentry](docs/sdks/legal/README.md#patch_legal_timeentry) - Update a timeentry
* [remove_legal_expense](docs/sdks/legal/README.md#remove_legal_expense) - Remove an expense
* [remove_legal_matter](docs/sdks/legal/README.md#remove_legal_matter) - Remove a matter
* [remove_legal_practicearea](docs/sdks/legal/README.md#remove_legal_practicearea) - Remove a practicearea
* [remove_legal_timeentry](docs/sdks/legal/README.md#remove_legal_timeentry) - Remove a timeentry
* [update_legal_expense](docs/sdks/legal/README.md#update_legal_expense) - Update an expense
* [update_legal_matter](docs/sdks/legal/README.md#update_legal_matter) - Update a matter
* [update_legal_practicearea](docs/sdks/legal/README.md#update_legal_practicearea) - Update a practicearea
* [update_legal_timeentry](docs/sdks/legal/README.md#update_legal_timeentry) - Update a timeentry

### [Link](docs/sdks/link/README.md)

* [create_calendar_link](docs/sdks/link/README.md#create_calendar_link) - Create a link
* [create_payment_link](docs/sdks/link/README.md#create_payment_link) - Create a link
* [get_calendar_link](docs/sdks/link/README.md#get_calendar_link) - Retrieve a link
* [get_payment_link](docs/sdks/link/README.md#get_payment_link) - Retrieve a link
* [list_calendar_links](docs/sdks/link/README.md#list_calendar_links) - List all links
* [list_payment_links](docs/sdks/link/README.md#list_payment_links) - List all links
* [patch_calendar_link](docs/sdks/link/README.md#patch_calendar_link) - Update a link
* [patch_payment_link](docs/sdks/link/README.md#patch_payment_link) - Update a link
* [remove_calendar_link](docs/sdks/link/README.md#remove_calendar_link) - Remove a link
* [remove_payment_link](docs/sdks/link/README.md#remove_payment_link) - Remove a link
* [update_calendar_link](docs/sdks/link/README.md#update_calendar_link) - Update a link
* [update_payment_link](docs/sdks/link/README.md#update_payment_link) - Update a link

### [List](docs/sdks/list/README.md)

* [create_martech_list](docs/sdks/list/README.md#create_martech_list) - Create a list
* [get_martech_list](docs/sdks/list/README.md#get_martech_list) - Retrieve a list
* [list_martech_lists](docs/sdks/list/README.md#list_martech_lists) - List all lists
* [patch_martech_list](docs/sdks/list/README.md#patch_martech_list) - Update a list
* [remove_martech_list](docs/sdks/list/README.md#remove_martech_list) - Remove a list
* [update_martech_list](docs/sdks/list/README.md#update_martech_list) - Update a list

### [Listing](docs/sdks/listing/README.md)

* [create_property_listing](docs/sdks/listing/README.md#create_property_listing) - Create a listing
* [get_property_listing](docs/sdks/listing/README.md#get_property_listing) - Retrieve a listing
* [list_property_listings](docs/sdks/listing/README.md#list_property_listings) - List all listings
* [patch_property_listing](docs/sdks/listing/README.md#patch_property_listing) - Update a listing
* [remove_property_listing](docs/sdks/listing/README.md#remove_property_listing) - Remove a listing
* [update_property_listing](docs/sdks/listing/README.md#update_property_listing) - Update a listing

### [Lms](docs/sdks/lms/README.md)

* [create_lms_activity](docs/sdks/lms/README.md#create_lms_activity) - Create an activity
* [create_lms_class](docs/sdks/lms/README.md#create_lms_class) - Create a class
* [create_lms_collection](docs/sdks/lms/README.md#create_lms_collection) - Create a collection
* [create_lms_content](docs/sdks/lms/README.md#create_lms_content) - Create a content
* [create_lms_course](docs/sdks/lms/README.md#create_lms_course) - Create a course
* [create_lms_instructor](docs/sdks/lms/README.md#create_lms_instructor) - Create an instructor
* [create_lms_student](docs/sdks/lms/README.md#create_lms_student) - Create a student
* [get_lms_activity](docs/sdks/lms/README.md#get_lms_activity) - Retrieve an activity
* [get_lms_class](docs/sdks/lms/README.md#get_lms_class) - Retrieve a class
* [get_lms_collection](docs/sdks/lms/README.md#get_lms_collection) - Retrieve a collection
* [get_lms_content](docs/sdks/lms/README.md#get_lms_content) - Retrieve a content
* [get_lms_course](docs/sdks/lms/README.md#get_lms_course) - Retrieve a course
* [get_lms_instructor](docs/sdks/lms/README.md#get_lms_instructor) - Retrieve an instructor
* [get_lms_student](docs/sdks/lms/README.md#get_lms_student) - Retrieve a student
* [list_lms_activities](docs/sdks/lms/README.md#list_lms_activities) - List all activities
* [list_lms_classes](docs/sdks/lms/README.md#list_lms_classes) - List all classes
* [list_lms_collections](docs/sdks/lms/README.md#list_lms_collections) - List all collections
* [list_lms_contents](docs/sdks/lms/README.md#list_lms_contents) - List all contents
* [list_lms_courses](docs/sdks/lms/README.md#list_lms_courses) - List all courses
* [list_lms_instructors](docs/sdks/lms/README.md#list_lms_instructors) - List all instructors
* [list_lms_students](docs/sdks/lms/README.md#list_lms_students) - List all students
* [patch_lms_activity](docs/sdks/lms/README.md#patch_lms_activity) - Update an activity
* [patch_lms_class](docs/sdks/lms/README.md#patch_lms_class) - Update a class
* [patch_lms_collection](docs/sdks/lms/README.md#patch_lms_collection) - Update a collection
* [patch_lms_content](docs/sdks/lms/README.md#patch_lms_content) - Update a content
* [patch_lms_course](docs/sdks/lms/README.md#patch_lms_course) - Update a course
* [patch_lms_instructor](docs/sdks/lms/README.md#patch_lms_instructor) - Update an instructor
* [patch_lms_student](docs/sdks/lms/README.md#patch_lms_student) - Update a student
* [remove_lms_activity](docs/sdks/lms/README.md#remove_lms_activity) - Remove an activity
* [remove_lms_class](docs/sdks/lms/README.md#remove_lms_class) - Remove a class
* [remove_lms_collection](docs/sdks/lms/README.md#remove_lms_collection) - Remove a collection
* [remove_lms_content](docs/sdks/lms/README.md#remove_lms_content) - Remove a content
* [remove_lms_course](docs/sdks/lms/README.md#remove_lms_course) - Remove a course
* [remove_lms_instructor](docs/sdks/lms/README.md#remove_lms_instructor) - Remove an instructor
* [remove_lms_student](docs/sdks/lms/README.md#remove_lms_student) - Remove a student
* [update_lms_activity](docs/sdks/lms/README.md#update_lms_activity) - Update an activity
* [update_lms_class](docs/sdks/lms/README.md#update_lms_class) - Update a class
* [update_lms_collection](docs/sdks/lms/README.md#update_lms_collection) - Update a collection
* [update_lms_content](docs/sdks/lms/README.md#update_lms_content) - Update a content
* [update_lms_course](docs/sdks/lms/README.md#update_lms_course) - Update a course
* [update_lms_instructor](docs/sdks/lms/README.md#update_lms_instructor) - Update an instructor
* [update_lms_student](docs/sdks/lms/README.md#update_lms_student) - Update a student

### [Location](docs/sdks/location/README.md)

* [create_commerce_location](docs/sdks/location/README.md#create_commerce_location) - Create a location
* [create_hris_location](docs/sdks/location/README.md#create_hris_location) - Create a location
* [get_calendar_location](docs/sdks/location/README.md#get_calendar_location) - Retrieve a location
* [get_clubs_location](docs/sdks/location/README.md#get_clubs_location) - Retrieve a location
* [get_commerce_location](docs/sdks/location/README.md#get_commerce_location) - Retrieve a location
* [get_fhir_location](docs/sdks/location/README.md#get_fhir_location) - Read a Location
* [get_healthcare_location](docs/sdks/location/README.md#get_healthcare_location) - Retrieve a location
* [get_hris_location](docs/sdks/location/README.md#get_hris_location) - Retrieve a location
* [list_calendar_locations](docs/sdks/location/README.md#list_calendar_locations) - List all locations
* [list_clubs_locations](docs/sdks/location/README.md#list_clubs_locations) - List all locations
* [list_commerce_locations](docs/sdks/location/README.md#list_commerce_locations) - List all locations
* [list_enrich_locations](docs/sdks/location/README.md#list_enrich_locations) - Retrieve geocoding information for a location
* [list_fhir_locations](docs/sdks/location/README.md#list_fhir_locations) - Search Location resources
* [list_healthcare_locations](docs/sdks/location/README.md#list_healthcare_locations) - List all locations
* [list_hris_locations](docs/sdks/location/README.md#list_hris_locations) - List all locations
* [patch_commerce_location](docs/sdks/location/README.md#patch_commerce_location) - Update a location
* [patch_hris_location](docs/sdks/location/README.md#patch_hris_location) - Update a location
* [remove_commerce_location](docs/sdks/location/README.md#remove_commerce_location) - Remove a location
* [remove_hris_location](docs/sdks/location/README.md#remove_hris_location) - Remove a location
* [update_commerce_location](docs/sdks/location/README.md#update_commerce_location) - Update a location
* [update_hris_location](docs/sdks/location/README.md#update_hris_location) - Update a location

### [Login](docs/sdks/login/README.md)

* [get_unified_integration_login](docs/sdks/login/README.md#get_unified_integration_login) - Sign in a user

### [Martech](docs/sdks/martech/README.md)

* [create_martech_campaign](docs/sdks/martech/README.md#create_martech_campaign) - Create a campaign
* [create_martech_list](docs/sdks/martech/README.md#create_martech_list) - Create a list
* [create_martech_member](docs/sdks/martech/README.md#create_martech_member) - Create a member
* [get_martech_campaign](docs/sdks/martech/README.md#get_martech_campaign) - Retrieve a campaign
* [get_martech_list](docs/sdks/martech/README.md#get_martech_list) - Retrieve a list
* [get_martech_member](docs/sdks/martech/README.md#get_martech_member) - Retrieve a member
* [list_martech_campaigns](docs/sdks/martech/README.md#list_martech_campaigns) - List all campaigns
* [list_martech_lists](docs/sdks/martech/README.md#list_martech_lists) - List all lists
* [list_martech_members](docs/sdks/martech/README.md#list_martech_members) - List all members
* [list_martech_reports](docs/sdks/martech/README.md#list_martech_reports) - List all reports
* [patch_martech_campaign](docs/sdks/martech/README.md#patch_martech_campaign) - Update a campaign
* [patch_martech_list](docs/sdks/martech/README.md#patch_martech_list) - Update a list
* [patch_martech_member](docs/sdks/martech/README.md#patch_martech_member) - Update a member
* [remove_martech_campaign](docs/sdks/martech/README.md#remove_martech_campaign) - Remove a campaign
* [remove_martech_list](docs/sdks/martech/README.md#remove_martech_list) - Remove a list
* [remove_martech_member](docs/sdks/martech/README.md#remove_martech_member) - Remove a member
* [update_martech_campaign](docs/sdks/martech/README.md#update_martech_campaign) - Update a campaign
* [update_martech_list](docs/sdks/martech/README.md#update_martech_list) - Update a list
* [update_martech_member](docs/sdks/martech/README.md#update_martech_member) - Update a member

### [Matter](docs/sdks/matter/README.md)

* [create_legal_matter](docs/sdks/matter/README.md#create_legal_matter) - Create a matter
* [get_legal_matter](docs/sdks/matter/README.md#get_legal_matter) - Retrieve a matter
* [list_legal_matters](docs/sdks/matter/README.md#list_legal_matters) - List all matters
* [patch_legal_matter](docs/sdks/matter/README.md#patch_legal_matter) - Update a matter
* [remove_legal_matter](docs/sdks/matter/README.md#remove_legal_matter) - Remove a matter
* [update_legal_matter](docs/sdks/matter/README.md#update_legal_matter) - Update a matter

### [Medication](docs/sdks/medication/README.md)

* [get_healthcare_medication](docs/sdks/medication/README.md#get_healthcare_medication) - Retrieve a medication
* [list_healthcare_medications](docs/sdks/medication/README.md#list_healthcare_medications) - List all medications

### [Medicationrequest](docs/sdks/medicationrequest/README.md)

* [get_fhir_medicationrequest](docs/sdks/medicationrequest/README.md#get_fhir_medicationrequest) - Read a MedicationRequest
* [list_fhir_medicationrequests](docs/sdks/medicationrequest/README.md#list_fhir_medicationrequests) - Search MedicationRequest resources

### [Member](docs/sdks/member/README.md)

* [create_martech_member](docs/sdks/member/README.md#create_martech_member) - Create a member
* [get_clubs_member](docs/sdks/member/README.md#get_clubs_member) - Retrieve a member
* [get_martech_member](docs/sdks/member/README.md#get_martech_member) - Retrieve a member
* [list_clubs_members](docs/sdks/member/README.md#list_clubs_members) - List all members
* [list_martech_members](docs/sdks/member/README.md#list_martech_members) - List all members
* [patch_martech_member](docs/sdks/member/README.md#patch_martech_member) - Update a member
* [remove_martech_member](docs/sdks/member/README.md#remove_martech_member) - Remove a member
* [update_martech_member](docs/sdks/member/README.md#update_martech_member) - Update a member

### [Memory](docs/sdks/memory/README.md)

* [create_genai_memory](docs/sdks/memory/README.md#create_genai_memory) - Create a memory
* [get_genai_memory](docs/sdks/memory/README.md#get_genai_memory) - Retrieve a memory
* [list_genai_memories](docs/sdks/memory/README.md#list_genai_memories) - List all memories
* [patch_genai_memory](docs/sdks/memory/README.md#patch_genai_memory) - Update a memory
* [remove_genai_memory](docs/sdks/memory/README.md#remove_genai_memory) - Remove a memory
* [update_genai_memory](docs/sdks/memory/README.md#update_genai_memory) - Update a memory

### [Message](docs/sdks/message/README.md)

* [create_messaging_message](docs/sdks/message/README.md#create_messaging_message) - Create a message
* [get_messaging_message](docs/sdks/message/README.md#get_messaging_message) - Retrieve a message
* [list_messaging_messages](docs/sdks/message/README.md#list_messaging_messages) - List all messages
* [patch_messaging_message](docs/sdks/message/README.md#patch_messaging_message) - Update a message
* [remove_messaging_message](docs/sdks/message/README.md#remove_messaging_message) - Remove a message
* [update_messaging_message](docs/sdks/message/README.md#update_messaging_message) - Update a message

### [Messaging](docs/sdks/messaging/README.md)

* [create_messaging_channel](docs/sdks/messaging/README.md#create_messaging_channel) - Create a channel
* [create_messaging_message](docs/sdks/messaging/README.md#create_messaging_message) - Create a message
* [get_messaging_channel](docs/sdks/messaging/README.md#get_messaging_channel) - Retrieve a channel
* [get_messaging_message](docs/sdks/messaging/README.md#get_messaging_message) - Retrieve a message
* [list_messaging_channels](docs/sdks/messaging/README.md#list_messaging_channels) - List all channels
* [list_messaging_messages](docs/sdks/messaging/README.md#list_messaging_messages) - List all messages
* [patch_messaging_channel](docs/sdks/messaging/README.md#patch_messaging_channel) - Update a channel
* [patch_messaging_event](docs/sdks/messaging/README.md#patch_messaging_event) - Update an event
* [patch_messaging_message](docs/sdks/messaging/README.md#patch_messaging_message) - Update a message
* [remove_messaging_channel](docs/sdks/messaging/README.md#remove_messaging_channel) - Remove a channel
* [remove_messaging_message](docs/sdks/messaging/README.md#remove_messaging_message) - Remove a message
* [update_messaging_channel](docs/sdks/messaging/README.md#update_messaging_channel) - Update a channel
* [update_messaging_event](docs/sdks/messaging/README.md#update_messaging_event) - Update an event
* [update_messaging_message](docs/sdks/messaging/README.md#update_messaging_message) - Update a message

### [Metadata](docs/sdks/metadata/README.md)

* [create_metadata_metadata](docs/sdks/metadata/README.md#create_metadata_metadata) - Create a metadata
* [get_metadata_metadata](docs/sdks/metadata/README.md#get_metadata_metadata) - Retrieve a metadata
* [list_fhir_metadatas](docs/sdks/metadata/README.md#list_fhir_metadatas) - Get the CapabilityStatement
* [list_metadata_metadatas](docs/sdks/metadata/README.md#list_metadata_metadatas) - List all metadatas
* [patch_metadata_metadata](docs/sdks/metadata/README.md#patch_metadata_metadata) - Update a metadata
* [remove_metadata_metadata](docs/sdks/metadata/README.md#remove_metadata_metadata) - Remove a metadata
* [update_metadata_metadata](docs/sdks/metadata/README.md#update_metadata_metadata) - Update a metadata

### [Model](docs/sdks/model/README.md)

* [get_genai_model](docs/sdks/model/README.md#get_genai_model) - Retrieve a model
* [list_genai_models](docs/sdks/model/README.md#list_genai_models) - List all models

### [Note](docs/sdks/note/README.md)

* [create_ticketing_note](docs/sdks/note/README.md#create_ticketing_note) - Create a note
* [get_ticketing_note](docs/sdks/note/README.md#get_ticketing_note) - Retrieve a note
* [list_ticketing_notes](docs/sdks/note/README.md#list_ticketing_notes) - List all notes
* [patch_ticketing_note](docs/sdks/note/README.md#patch_ticketing_note) - Update a note
* [remove_ticketing_note](docs/sdks/note/README.md#remove_ticketing_note) - Remove a note
* [update_ticketing_note](docs/sdks/note/README.md#update_ticketing_note) - Update a note

### [Notification](docs/sdks/notification/README.md)

* [list_unified_notifications](docs/sdks/notification/README.md#list_unified_notifications) - List event notifications

### [Observation](docs/sdks/observation/README.md)

* [create_healthcare_observation](docs/sdks/observation/README.md#create_healthcare_observation) - Create an observation
* [get_fhir_observation](docs/sdks/observation/README.md#get_fhir_observation) - Read a Observation
* [get_healthcare_observation](docs/sdks/observation/README.md#get_healthcare_observation) - Retrieve an observation
* [list_fhir_observations](docs/sdks/observation/README.md#list_fhir_observations) - Search Observation resources
* [list_healthcare_observations](docs/sdks/observation/README.md#list_healthcare_observations) - List all observations

### [Opcode](docs/sdks/opcode/README.md)

* [create_dms_opcode](docs/sdks/opcode/README.md#create_dms_opcode) - Create an opcode
* [get_dms_opcode](docs/sdks/opcode/README.md#get_dms_opcode) - Retrieve an opcode
* [list_dms_opcodes](docs/sdks/opcode/README.md#list_dms_opcodes) - List all opcodes
* [patch_dms_opcode](docs/sdks/opcode/README.md#patch_dms_opcode) - Update an opcode
* [update_dms_opcode](docs/sdks/opcode/README.md#update_dms_opcode) - Update an opcode

### [Order](docs/sdks/order/README.md)

* [~~create_accounting_order~~](docs/sdks/order/README.md#create_accounting_order) - Create an order :warning: **Deprecated**
* [create_assessment_order](docs/sdks/order/README.md#create_assessment_order) - Create an order
* [create_printing_order](docs/sdks/order/README.md#create_printing_order) - Create an order
* [~~get_accounting_order~~](docs/sdks/order/README.md#get_accounting_order) - Retrieve an order :warning: **Deprecated**
* [get_assessment_order](docs/sdks/order/README.md#get_assessment_order) - Retrieve an order
* [get_printing_order](docs/sdks/order/README.md#get_printing_order) - Retrieve an order
* [~~list_accounting_orders~~](docs/sdks/order/README.md#list_accounting_orders) - List all orders :warning: **Deprecated**
* [list_printing_orders](docs/sdks/order/README.md#list_printing_orders) - List all orders
* [~~patch_accounting_order~~](docs/sdks/order/README.md#patch_accounting_order) - Update an order :warning: **Deprecated**
* [patch_assessment_order](docs/sdks/order/README.md#patch_assessment_order) - Update an order
* [patch_printing_order](docs/sdks/order/README.md#patch_printing_order) - Update an order
* [~~remove_accounting_order~~](docs/sdks/order/README.md#remove_accounting_order) - Remove an order :warning: **Deprecated**
* [remove_printing_order](docs/sdks/order/README.md#remove_printing_order) - Remove an order
* [~~update_accounting_order~~](docs/sdks/order/README.md#update_accounting_order) - Update an order :warning: **Deprecated**
* [update_assessment_order](docs/sdks/order/README.md#update_assessment_order) - Update an order
* [update_printing_order](docs/sdks/order/README.md#update_printing_order) - Update an order

### [Organization](docs/sdks/organization/README.md)

* [create_ads_organization](docs/sdks/organization/README.md#create_ads_organization) - Create an organization
* [create_genai_organization](docs/sdks/organization/README.md#create_genai_organization) - Create an organization
* [create_repo_organization](docs/sdks/organization/README.md#create_repo_organization) - Create an organization
* [get_accounting_organization](docs/sdks/organization/README.md#get_accounting_organization) - Retrieve an organization
* [get_ads_organization](docs/sdks/organization/README.md#get_ads_organization) - Retrieve an organization
* [get_genai_organization](docs/sdks/organization/README.md#get_genai_organization) - Retrieve an organization
* [get_repo_organization](docs/sdks/organization/README.md#get_repo_organization) - Retrieve an organization
* [list_accounting_organizations](docs/sdks/organization/README.md#list_accounting_organizations) - List all organizations
* [list_ads_organizations](docs/sdks/organization/README.md#list_ads_organizations) - List all organizations
* [list_genai_organizations](docs/sdks/organization/README.md#list_genai_organizations) - List all organizations
* [list_repo_organizations](docs/sdks/organization/README.md#list_repo_organizations) - List all organizations
* [patch_ads_organization](docs/sdks/organization/README.md#patch_ads_organization) - Update an organization
* [patch_genai_organization](docs/sdks/organization/README.md#patch_genai_organization) - Update an organization
* [patch_repo_organization](docs/sdks/organization/README.md#patch_repo_organization) - Update an organization
* [remove_ads_organization](docs/sdks/organization/README.md#remove_ads_organization) - Remove an organization
* [remove_genai_organization](docs/sdks/organization/README.md#remove_genai_organization) - Remove an organization
* [remove_repo_organization](docs/sdks/organization/README.md#remove_repo_organization) - Remove an organization
* [update_ads_organization](docs/sdks/organization/README.md#update_ads_organization) - Update an organization
* [update_genai_organization](docs/sdks/organization/README.md#update_genai_organization) - Update an organization
* [update_repo_organization](docs/sdks/organization/README.md#update_repo_organization) - Update an organization

### [Package](docs/sdks/package/README.md)

* [create_assessment_package](docs/sdks/package/README.md#create_assessment_package) - Create an assessment package
* [get_assessment_package](docs/sdks/package/README.md#get_assessment_package) - Get an assessment package
* [get_verification_package](docs/sdks/package/README.md#get_verification_package) - Retrieve a package
* [list_assessment_packages](docs/sdks/package/README.md#list_assessment_packages) - List assessment packages
* [list_verification_packages](docs/sdks/package/README.md#list_verification_packages) - List all packages
* [patch_assessment_package](docs/sdks/package/README.md#patch_assessment_package) - Update an assessment package
* [remove_assessment_package](docs/sdks/package/README.md#remove_assessment_package) - Delete an assessment package
* [update_assessment_package](docs/sdks/package/README.md#update_assessment_package) - Update an assessment package

### [Page](docs/sdks/page/README.md)

* [create_kms_page](docs/sdks/page/README.md#create_kms_page) - Create a page
* [get_kms_page](docs/sdks/page/README.md#get_kms_page) - Retrieve a page
* [list_kms_pages](docs/sdks/page/README.md#list_kms_pages) - List all pages
* [patch_kms_page](docs/sdks/page/README.md#patch_kms_page) - Update a page
* [remove_kms_page](docs/sdks/page/README.md#remove_kms_page) - Remove a page
* [update_kms_page](docs/sdks/page/README.md#update_kms_page) - Update a page

### [Part](docs/sdks/part/README.md)

* [create_dms_part](docs/sdks/part/README.md#create_dms_part) - Create a part
* [create_plm_part](docs/sdks/part/README.md#create_plm_part) - Create a part
* [get_dms_part](docs/sdks/part/README.md#get_dms_part) - Retrieve a part
* [get_plm_part](docs/sdks/part/README.md#get_plm_part) - Retrieve a part
* [list_dms_parts](docs/sdks/part/README.md#list_dms_parts) - List all parts
* [list_plm_parts](docs/sdks/part/README.md#list_plm_parts) - List all parts
* [patch_dms_part](docs/sdks/part/README.md#patch_dms_part) - Update a part
* [patch_plm_part](docs/sdks/part/README.md#patch_plm_part) - Update a part
* [remove_plm_part](docs/sdks/part/README.md#remove_plm_part) - Remove a part
* [update_dms_part](docs/sdks/part/README.md#update_dms_part) - Update a part
* [update_plm_part](docs/sdks/part/README.md#update_plm_part) - Update a part

### [Partner](docs/sdks/partner/README.md)

* [create_affiliate_partner](docs/sdks/partner/README.md#create_affiliate_partner) - Create a partner
* [get_affiliate_partner](docs/sdks/partner/README.md#get_affiliate_partner) - Retrieve a partner
* [list_affiliate_partners](docs/sdks/partner/README.md#list_affiliate_partners) - List all partners
* [patch_affiliate_partner](docs/sdks/partner/README.md#patch_affiliate_partner) - Update a partner
* [remove_affiliate_partner](docs/sdks/partner/README.md#remove_affiliate_partner) - Remove a partner
* [update_affiliate_partner](docs/sdks/partner/README.md#update_affiliate_partner) - Update a partner

### [Partsale](docs/sdks/partsale/README.md)

* [create_dms_partsale](docs/sdks/partsale/README.md#create_dms_partsale) - Create a partsale
* [get_dms_partsale](docs/sdks/partsale/README.md#get_dms_partsale) - Retrieve a partsale
* [list_dms_partsales](docs/sdks/partsale/README.md#list_dms_partsales) - List all partsales
* [patch_dms_partsale](docs/sdks/partsale/README.md#patch_dms_partsale) - Update a partsale
* [update_dms_partsale](docs/sdks/partsale/README.md#update_dms_partsale) - Update a partsale

### [Passthrough](docs/sdks/passthrough/README.md)

* [create_passthrough_json](docs/sdks/passthrough/README.md#create_passthrough_json) - Passthrough POST
* [create_passthrough_raw](docs/sdks/passthrough/README.md#create_passthrough_raw) - Passthrough POST
* [list_passthroughs](docs/sdks/passthrough/README.md#list_passthroughs) - Passthrough GET
* [patch_passthrough_json](docs/sdks/passthrough/README.md#patch_passthrough_json) - Passthrough PUT
* [patch_passthrough_raw](docs/sdks/passthrough/README.md#patch_passthrough_raw) - Passthrough PUT
* [remove_passthrough](docs/sdks/passthrough/README.md#remove_passthrough) - Passthrough DELETE
* [update_passthrough_json](docs/sdks/passthrough/README.md#update_passthrough_json) - Passthrough PUT
* [update_passthrough_raw](docs/sdks/passthrough/README.md#update_passthrough_raw) - Passthrough PUT

### [Patient](docs/sdks/patient/README.md)

* [create_healthcare_patient](docs/sdks/patient/README.md#create_healthcare_patient) - Create a patient
* [get_fhir_patient](docs/sdks/patient/README.md#get_fhir_patient) - Read a Patient
* [get_fhir_patient_dollar_everything](docs/sdks/patient/README.md#get_fhir_patient_dollar_everything) - Get patient everything
* [get_healthcare_patient](docs/sdks/patient/README.md#get_healthcare_patient) - Retrieve a patient
* [get_healthcare_patient_record](docs/sdks/patient/README.md#get_healthcare_patient_record) - Retrieve a patient record
* [list_fhir_patients](docs/sdks/patient/README.md#list_fhir_patients) - Search Patient resources
* [list_healthcare_patients](docs/sdks/patient/README.md#list_healthcare_patients) - List all patients
* [patch_healthcare_patient](docs/sdks/patient/README.md#patch_healthcare_patient) - Update a patient
* [update_healthcare_patient](docs/sdks/patient/README.md#update_healthcare_patient) - Update a patient

### [Paycode](docs/sdks/paycode/README.md)

* [get_hris_paycode](docs/sdks/paycode/README.md#get_hris_paycode) - Retrieve a paycode
* [list_hris_paycodes](docs/sdks/paycode/README.md#list_hris_paycodes) - List all paycodes

### [Payment](docs/sdks/payment/README.md)

* [create_payment_link](docs/sdks/payment/README.md#create_payment_link) - Create a link
* [create_payment_payment](docs/sdks/payment/README.md#create_payment_payment) - Create a payment
* [create_payment_subscription](docs/sdks/payment/README.md#create_payment_subscription) - Create a subscription
* [create_property_payment](docs/sdks/payment/README.md#create_property_payment) - Create a payment
* [get_payment_link](docs/sdks/payment/README.md#get_payment_link) - Retrieve a link
* [get_payment_payment](docs/sdks/payment/README.md#get_payment_payment) - Retrieve a payment
* [get_payment_payout](docs/sdks/payment/README.md#get_payment_payout) - Retrieve a payout
* [get_payment_refund](docs/sdks/payment/README.md#get_payment_refund) - Retrieve a refund
* [get_payment_subscription](docs/sdks/payment/README.md#get_payment_subscription) - Retrieve a subscription
* [get_property_payment](docs/sdks/payment/README.md#get_property_payment) - Retrieve a payment
* [list_payment_links](docs/sdks/payment/README.md#list_payment_links) - List all links
* [list_payment_payments](docs/sdks/payment/README.md#list_payment_payments) - List all payments
* [list_payment_payouts](docs/sdks/payment/README.md#list_payment_payouts) - List all payouts
* [list_payment_refunds](docs/sdks/payment/README.md#list_payment_refunds) - List all refunds
* [list_payment_subscriptions](docs/sdks/payment/README.md#list_payment_subscriptions) - List all subscriptions
* [list_property_payments](docs/sdks/payment/README.md#list_property_payments) - List all payments
* [patch_payment_link](docs/sdks/payment/README.md#patch_payment_link) - Update a link
* [patch_payment_payment](docs/sdks/payment/README.md#patch_payment_payment) - Update a payment
* [patch_payment_subscription](docs/sdks/payment/README.md#patch_payment_subscription) - Update a subscription
* [patch_property_payment](docs/sdks/payment/README.md#patch_property_payment) - Update a payment
* [remove_payment_link](docs/sdks/payment/README.md#remove_payment_link) - Remove a link
* [remove_payment_payment](docs/sdks/payment/README.md#remove_payment_payment) - Remove a payment
* [remove_payment_subscription](docs/sdks/payment/README.md#remove_payment_subscription) - Remove a subscription
* [remove_property_payment](docs/sdks/payment/README.md#remove_property_payment) - Remove a payment
* [update_payment_link](docs/sdks/payment/README.md#update_payment_link) - Update a link
* [update_payment_payment](docs/sdks/payment/README.md#update_payment_payment) - Update a payment
* [update_payment_subscription](docs/sdks/payment/README.md#update_payment_subscription) - Update a subscription
* [update_property_payment](docs/sdks/payment/README.md#update_property_payment) - Update a payment

### [Paymentterm](docs/sdks/paymentterm/README.md)

* [create_accounting_paymentterm](docs/sdks/paymentterm/README.md#create_accounting_paymentterm) - Create a paymentterm
* [get_accounting_paymentterm](docs/sdks/paymentterm/README.md#get_accounting_paymentterm) - Retrieve a paymentterm
* [list_accounting_paymentterms](docs/sdks/paymentterm/README.md#list_accounting_paymentterms) - List all paymentterms
* [patch_accounting_paymentterm](docs/sdks/paymentterm/README.md#patch_accounting_paymentterm) - Update a paymentterm
* [remove_accounting_paymentterm](docs/sdks/paymentterm/README.md#remove_accounting_paymentterm) - Remove a paymentterm
* [update_accounting_paymentterm](docs/sdks/paymentterm/README.md#update_accounting_paymentterm) - Update a paymentterm

### [Payout](docs/sdks/payout/README.md)

* [get_payment_payout](docs/sdks/payout/README.md#get_payment_payout) - Retrieve a payout
* [list_payment_payouts](docs/sdks/payout/README.md#list_payment_payouts) - List all payouts

### [Payroll](docs/sdks/payroll/README.md)

* [get_hris_payroll](docs/sdks/payroll/README.md#get_hris_payroll) - Retrieve a payroll
* [list_hris_payrolls](docs/sdks/payroll/README.md#list_hris_payrolls) - List all payrolls

### [Payslip](docs/sdks/payslip/README.md)

* [get_hris_payslip](docs/sdks/payslip/README.md#get_hris_payslip) - Retrieve a payslip
* [list_hris_payslips](docs/sdks/payslip/README.md#list_hris_payslips) - List all payslips

### [Performance](docs/sdks/performance/README.md)

* [create_performance_feedback](docs/sdks/performance/README.md#create_performance_feedback) - Create a feedback
* [create_performance_goal](docs/sdks/performance/README.md#create_performance_goal) - Create a goal
* [get_performance_cycle](docs/sdks/performance/README.md#get_performance_cycle) - Retrieve a cycle
* [get_performance_feedback](docs/sdks/performance/README.md#get_performance_feedback) - Retrieve a feedback
* [get_performance_goal](docs/sdks/performance/README.md#get_performance_goal) - Retrieve a goal
* [get_performance_review](docs/sdks/performance/README.md#get_performance_review) - Retrieve a review
* [list_performance_cycles](docs/sdks/performance/README.md#list_performance_cycles) - List all cycles
* [list_performance_feedbacks](docs/sdks/performance/README.md#list_performance_feedbacks) - List all feedbacks
* [list_performance_goals](docs/sdks/performance/README.md#list_performance_goals) - List all goals
* [list_performance_reviews](docs/sdks/performance/README.md#list_performance_reviews) - List all reviews
* [patch_performance_goal](docs/sdks/performance/README.md#patch_performance_goal) - Update a goal
* [remove_performance_goal](docs/sdks/performance/README.md#remove_performance_goal) - Remove a goal
* [update_performance_goal](docs/sdks/performance/README.md#update_performance_goal) - Update a goal

### [Person](docs/sdks/person/README.md)

* [get_unified_person](docs/sdks/person/README.md#get_unified_person) - Retrieve a person by ID
* [list_enrich_people](docs/sdks/person/README.md#list_enrich_people) - Retrieve enrichment information for a person
* [list_unified_people](docs/sdks/person/README.md#list_unified_people) - Search for persons by email addresses
* [remove_unified_person](docs/sdks/person/README.md#remove_unified_person) - Erase email addresses from the unified persons
* [search_enrich_people](docs/sdks/person/README.md#search_enrich_people) - Search for people

### [Pipeline](docs/sdks/pipeline/README.md)

* [create_crm_pipeline](docs/sdks/pipeline/README.md#create_crm_pipeline) - Create a pipeline
* [get_crm_pipeline](docs/sdks/pipeline/README.md#get_crm_pipeline) - Retrieve a pipeline
* [list_crm_pipelines](docs/sdks/pipeline/README.md#list_crm_pipelines) - List all pipelines
* [patch_crm_pipeline](docs/sdks/pipeline/README.md#patch_crm_pipeline) - Update a pipeline
* [remove_crm_pipeline](docs/sdks/pipeline/README.md#remove_crm_pipeline) - Remove a pipeline
* [update_crm_pipeline](docs/sdks/pipeline/README.md#update_crm_pipeline) - Update a pipeline

### [Plm](docs/sdks/plm/README.md)

* [create_plm_bomline](docs/sdks/plm/README.md#create_plm_bomline) - Create a bomline
* [create_plm_change](docs/sdks/plm/README.md#create_plm_change) - Create a change
* [create_plm_document](docs/sdks/plm/README.md#create_plm_document) - Create a document
* [create_plm_part](docs/sdks/plm/README.md#create_plm_part) - Create a part
* [get_plm_bomline](docs/sdks/plm/README.md#get_plm_bomline) - Retrieve a bomline
* [get_plm_category](docs/sdks/plm/README.md#get_plm_category) - Retrieve a category
* [get_plm_change](docs/sdks/plm/README.md#get_plm_change) - Retrieve a change
* [get_plm_document](docs/sdks/plm/README.md#get_plm_document) - Retrieve a document
* [get_plm_part](docs/sdks/plm/README.md#get_plm_part) - Retrieve a part
* [list_plm_bomlines](docs/sdks/plm/README.md#list_plm_bomlines) - List all bomlines
* [list_plm_categories](docs/sdks/plm/README.md#list_plm_categories) - List all categories
* [list_plm_changes](docs/sdks/plm/README.md#list_plm_changes) - List all changes
* [list_plm_documents](docs/sdks/plm/README.md#list_plm_documents) - List all documents
* [list_plm_parts](docs/sdks/plm/README.md#list_plm_parts) - List all parts
* [patch_plm_bomline](docs/sdks/plm/README.md#patch_plm_bomline) - Update a bomline
* [patch_plm_change](docs/sdks/plm/README.md#patch_plm_change) - Update a change
* [patch_plm_document](docs/sdks/plm/README.md#patch_plm_document) - Update a document
* [patch_plm_part](docs/sdks/plm/README.md#patch_plm_part) - Update a part
* [remove_plm_bomline](docs/sdks/plm/README.md#remove_plm_bomline) - Remove a bomline
* [remove_plm_part](docs/sdks/plm/README.md#remove_plm_part) - Remove a part
* [update_plm_bomline](docs/sdks/plm/README.md#update_plm_bomline) - Update a bomline
* [update_plm_change](docs/sdks/plm/README.md#update_plm_change) - Update a change
* [update_plm_document](docs/sdks/plm/README.md#update_plm_document) - Update a document
* [update_plm_part](docs/sdks/plm/README.md#update_plm_part) - Update a part

### [Post](docs/sdks/post/README.md)

* [create_social_post](docs/sdks/post/README.md#create_social_post) - Create a post
* [get_social_post](docs/sdks/post/README.md#get_social_post) - Retrieve a post
* [list_social_posts](docs/sdks/post/README.md#list_social_posts) - List all posts
* [patch_social_post](docs/sdks/post/README.md#patch_social_post) - Update a post
* [remove_social_post](docs/sdks/post/README.md#remove_social_post) - Remove a post
* [update_social_post](docs/sdks/post/README.md#update_social_post) - Update a post

### [Practicearea](docs/sdks/practicearea/README.md)

* [create_legal_practicearea](docs/sdks/practicearea/README.md#create_legal_practicearea) - Create a practicearea
* [get_legal_practicearea](docs/sdks/practicearea/README.md#get_legal_practicearea) - Retrieve a practicearea
* [list_legal_practiceareas](docs/sdks/practicearea/README.md#list_legal_practiceareas) - List all practiceareas
* [patch_legal_practicearea](docs/sdks/practicearea/README.md#patch_legal_practicearea) - Update a practicearea
* [remove_legal_practicearea](docs/sdks/practicearea/README.md#remove_legal_practicearea) - Remove a practicearea
* [update_legal_practicearea](docs/sdks/practicearea/README.md#update_legal_practicearea) - Update a practicearea

### [Practitioner](docs/sdks/practitioner/README.md)

* [get_fhir_practitioner](docs/sdks/practitioner/README.md#get_fhir_practitioner) - Read a Practitioner
* [get_healthcare_practitioner](docs/sdks/practitioner/README.md#get_healthcare_practitioner) - Retrieve a practitioner
* [list_fhir_practitioners](docs/sdks/practitioner/README.md#list_fhir_practitioners) - Search Practitioner resources
* [list_healthcare_practitioners](docs/sdks/practitioner/README.md#list_healthcare_practitioners) - List all practitioners

### [Printing](docs/sdks/printing/README.md)

* [create_printing_file](docs/sdks/printing/README.md#create_printing_file) - Create a file
* [create_printing_order](docs/sdks/printing/README.md#create_printing_order) - Create an order
* [create_printing_quote](docs/sdks/printing/README.md#create_printing_quote) - Create a quote
* [get_printing_file](docs/sdks/printing/README.md#get_printing_file) - Retrieve a file
* [get_printing_order](docs/sdks/printing/README.md#get_printing_order) - Retrieve an order
* [get_printing_product](docs/sdks/printing/README.md#get_printing_product) - Retrieve a product
* [get_printing_template](docs/sdks/printing/README.md#get_printing_template) - Retrieve a template
* [list_printing_files](docs/sdks/printing/README.md#list_printing_files) - List all files
* [list_printing_orders](docs/sdks/printing/README.md#list_printing_orders) - List all orders
* [list_printing_products](docs/sdks/printing/README.md#list_printing_products) - List all products
* [list_printing_templates](docs/sdks/printing/README.md#list_printing_templates) - List all templates
* [patch_printing_order](docs/sdks/printing/README.md#patch_printing_order) - Update an order
* [remove_printing_order](docs/sdks/printing/README.md#remove_printing_order) - Remove an order
* [update_printing_order](docs/sdks/printing/README.md#update_printing_order) - Update an order

### [Procedure](docs/sdks/procedure/README.md)

* [get_fhir_procedure](docs/sdks/procedure/README.md#get_fhir_procedure) - Read a Procedure
* [get_healthcare_procedure](docs/sdks/procedure/README.md#get_healthcare_procedure) - Retrieve a procedure
* [list_fhir_procedures](docs/sdks/procedure/README.md#list_fhir_procedures) - Search Procedure resources
* [list_healthcare_procedures](docs/sdks/procedure/README.md#list_healthcare_procedures) - List all procedures

### [Product](docs/sdks/product/README.md)

* [get_printing_product](docs/sdks/product/README.md#get_printing_product) - Retrieve a product
* [list_printing_products](docs/sdks/product/README.md#list_printing_products) - List all products

### [Profile](docs/sdks/profile/README.md)

* [create_cdp_profile](docs/sdks/profile/README.md#create_cdp_profile) - Create a profile
* [get_cdp_profile](docs/sdks/profile/README.md#get_cdp_profile) - Retrieve a profile
* [get_social_profile](docs/sdks/profile/README.md#get_social_profile) - Retrieve a profile
* [list_cdp_profiles](docs/sdks/profile/README.md#list_cdp_profiles) - List all profiles
* [list_social_profiles](docs/sdks/profile/README.md#list_social_profiles) - List all profiles
* [patch_cdp_profile](docs/sdks/profile/README.md#patch_cdp_profile) - Update a profile
* [remove_cdp_profile](docs/sdks/profile/README.md#remove_cdp_profile) - Remove a profile
* [update_cdp_profile](docs/sdks/profile/README.md#update_cdp_profile) - Update a profile

### [Profitloss](docs/sdks/profitloss/README.md)

* [get_accounting_profitloss](docs/sdks/profitloss/README.md#get_accounting_profitloss) - Retrieve a profitloss
* [list_accounting_profitlosses](docs/sdks/profitloss/README.md#list_accounting_profitlosses) - List all profitlosses

### [Program](docs/sdks/program/README.md)

* [create_affiliate_program](docs/sdks/program/README.md#create_affiliate_program) - Create a program
* [get_affiliate_program](docs/sdks/program/README.md#get_affiliate_program) - Retrieve a program
* [list_affiliate_programs](docs/sdks/program/README.md#list_affiliate_programs) - List all programs
* [patch_affiliate_program](docs/sdks/program/README.md#patch_affiliate_program) - Update a program
* [remove_affiliate_program](docs/sdks/program/README.md#remove_affiliate_program) - Remove a program
* [update_affiliate_program](docs/sdks/program/README.md#update_affiliate_program) - Update a program

### [Project](docs/sdks/project/README.md)

* [create_accounting_project](docs/sdks/project/README.md#create_accounting_project) - Create a project
* [create_task_project](docs/sdks/project/README.md#create_task_project) - Create a project
* [get_accounting_project](docs/sdks/project/README.md#get_accounting_project) - Retrieve a project
* [get_task_project](docs/sdks/project/README.md#get_task_project) - Retrieve a project
* [list_accounting_projects](docs/sdks/project/README.md#list_accounting_projects) - List all projects
* [list_task_projects](docs/sdks/project/README.md#list_task_projects) - List all projects
* [patch_accounting_project](docs/sdks/project/README.md#patch_accounting_project) - Update a project
* [patch_task_project](docs/sdks/project/README.md#patch_task_project) - Update a project
* [remove_accounting_project](docs/sdks/project/README.md#remove_accounting_project) - Remove a project
* [remove_task_project](docs/sdks/project/README.md#remove_task_project) - Remove a project
* [update_accounting_project](docs/sdks/project/README.md#update_accounting_project) - Update a project
* [update_task_project](docs/sdks/project/README.md#update_task_project) - Update a project

### [Promoted](docs/sdks/promoted/README.md)

* [get_ads_promoted](docs/sdks/promoted/README.md#get_ads_promoted) - Retrieve a promoted
* [list_ads_promoteds](docs/sdks/promoted/README.md#list_ads_promoteds) - List all promoteds

### [Prompt](docs/sdks/prompt/README.md)

* [create_genai_prompt](docs/sdks/prompt/README.md#create_genai_prompt) - Create a prompt

### [Property](docs/sdks/property/README.md)

* [create_analytics_property](docs/sdks/property/README.md#create_analytics_property) - Create a property
* [create_property_building](docs/sdks/property/README.md#create_property_building) - Create a building
* [create_property_charge](docs/sdks/property/README.md#create_property_charge) - Create a charge
* [create_property_conversation](docs/sdks/property/README.md#create_property_conversation) - Create a conversation
* [create_property_guest](docs/sdks/property/README.md#create_property_guest) - Create a guest
* [create_property_lease](docs/sdks/property/README.md#create_property_lease) - Create a lease
* [create_property_listing](docs/sdks/property/README.md#create_property_listing) - Create a listing
* [create_property_payment](docs/sdks/property/README.md#create_property_payment) - Create a payment
* [create_property_prospect](docs/sdks/property/README.md#create_property_prospect) - Create a prospect
* [create_property_quote](docs/sdks/property/README.md#create_property_quote) - Create a quote
* [create_property_reservation](docs/sdks/property/README.md#create_property_reservation) - Create a reservation
* [create_property_resident](docs/sdks/property/README.md#create_property_resident) - Create a resident
* [create_property_unit](docs/sdks/property/README.md#create_property_unit) - Create an unit
* [create_property_workorder](docs/sdks/property/README.md#create_property_workorder) - Create a workorder
* [get_analytics_property](docs/sdks/property/README.md#get_analytics_property) - Retrieve a property
* [get_property_building](docs/sdks/property/README.md#get_property_building) - Retrieve a building
* [get_property_charge](docs/sdks/property/README.md#get_property_charge) - Retrieve a charge
* [get_property_conversation](docs/sdks/property/README.md#get_property_conversation) - Retrieve a conversation
* [get_property_guest](docs/sdks/property/README.md#get_property_guest) - Retrieve a guest
* [get_property_lease](docs/sdks/property/README.md#get_property_lease) - Retrieve a lease
* [get_property_listing](docs/sdks/property/README.md#get_property_listing) - Retrieve a listing
* [get_property_payment](docs/sdks/property/README.md#get_property_payment) - Retrieve a payment
* [get_property_prospect](docs/sdks/property/README.md#get_property_prospect) - Retrieve a prospect
* [get_property_rateplan](docs/sdks/property/README.md#get_property_rateplan) - Retrieve a rateplan
* [get_property_reservation](docs/sdks/property/README.md#get_property_reservation) - Retrieve a reservation
* [get_property_resident](docs/sdks/property/README.md#get_property_resident) - Retrieve a resident
* [get_property_review](docs/sdks/property/README.md#get_property_review) - Retrieve a review
* [get_property_unit](docs/sdks/property/README.md#get_property_unit) - Retrieve an unit
* [get_property_unittype](docs/sdks/property/README.md#get_property_unittype) - Retrieve an unittype
* [get_property_workorder](docs/sdks/property/README.md#get_property_workorder) - Retrieve a workorder
* [list_analytics_properties](docs/sdks/property/README.md#list_analytics_properties) - List all properties
* [list_property_availabilities](docs/sdks/property/README.md#list_property_availabilities) - List all availabilities
* [list_property_buildings](docs/sdks/property/README.md#list_property_buildings) - List all buildings
* [list_property_charges](docs/sdks/property/README.md#list_property_charges) - List all charges
* [list_property_conversations](docs/sdks/property/README.md#list_property_conversations) - List all conversations
* [list_property_guests](docs/sdks/property/README.md#list_property_guests) - List all guests
* [list_property_leases](docs/sdks/property/README.md#list_property_leases) - List all leases
* [list_property_listings](docs/sdks/property/README.md#list_property_listings) - List all listings
* [list_property_payments](docs/sdks/property/README.md#list_property_payments) - List all payments
* [list_property_prospects](docs/sdks/property/README.md#list_property_prospects) - List all prospects
* [list_property_rateplans](docs/sdks/property/README.md#list_property_rateplans) - List all rateplans
* [list_property_reservations](docs/sdks/property/README.md#list_property_reservations) - List all reservations
* [list_property_residents](docs/sdks/property/README.md#list_property_residents) - List all residents
* [list_property_reviews](docs/sdks/property/README.md#list_property_reviews) - List all reviews
* [list_property_units](docs/sdks/property/README.md#list_property_units) - List all units
* [list_property_unittypes](docs/sdks/property/README.md#list_property_unittypes) - List all unittypes
* [list_property_workorders](docs/sdks/property/README.md#list_property_workorders) - List all workorders
* [patch_analytics_property](docs/sdks/property/README.md#patch_analytics_property) - Update a property
* [patch_property_building](docs/sdks/property/README.md#patch_property_building) - Update a building
* [patch_property_charge](docs/sdks/property/README.md#patch_property_charge) - Update a charge
* [patch_property_guest](docs/sdks/property/README.md#patch_property_guest) - Update a guest
* [patch_property_lease](docs/sdks/property/README.md#patch_property_lease) - Update a lease
* [patch_property_listing](docs/sdks/property/README.md#patch_property_listing) - Update a listing
* [patch_property_payment](docs/sdks/property/README.md#patch_property_payment) - Update a payment
* [patch_property_prospect](docs/sdks/property/README.md#patch_property_prospect) - Update a prospect
* [patch_property_reservation](docs/sdks/property/README.md#patch_property_reservation) - Update a reservation
* [patch_property_resident](docs/sdks/property/README.md#patch_property_resident) - Update a resident
* [patch_property_review](docs/sdks/property/README.md#patch_property_review) - Update a review
* [patch_property_unit](docs/sdks/property/README.md#patch_property_unit) - Update an unit
* [patch_property_workorder](docs/sdks/property/README.md#patch_property_workorder) - Update a workorder
* [remove_analytics_property](docs/sdks/property/README.md#remove_analytics_property) - Remove a property
* [remove_property_building](docs/sdks/property/README.md#remove_property_building) - Remove a building
* [remove_property_charge](docs/sdks/property/README.md#remove_property_charge) - Remove a charge
* [remove_property_guest](docs/sdks/property/README.md#remove_property_guest) - Remove a guest
* [remove_property_lease](docs/sdks/property/README.md#remove_property_lease) - Remove a lease
* [remove_property_listing](docs/sdks/property/README.md#remove_property_listing) - Remove a listing
* [remove_property_payment](docs/sdks/property/README.md#remove_property_payment) - Remove a payment
* [remove_property_prospect](docs/sdks/property/README.md#remove_property_prospect) - Remove a prospect
* [remove_property_reservation](docs/sdks/property/README.md#remove_property_reservation) - Remove a reservation
* [remove_property_resident](docs/sdks/property/README.md#remove_property_resident) - Remove a resident
* [remove_property_unit](docs/sdks/property/README.md#remove_property_unit) - Remove an unit
* [remove_property_workorder](docs/sdks/property/README.md#remove_property_workorder) - Remove a workorder
* [update_analytics_property](docs/sdks/property/README.md#update_analytics_property) - Update a property
* [update_property_building](docs/sdks/property/README.md#update_property_building) - Update a building
* [update_property_charge](docs/sdks/property/README.md#update_property_charge) - Update a charge
* [update_property_guest](docs/sdks/property/README.md#update_property_guest) - Update a guest
* [update_property_lease](docs/sdks/property/README.md#update_property_lease) - Update a lease
* [update_property_listing](docs/sdks/property/README.md#update_property_listing) - Update a listing
* [update_property_payment](docs/sdks/property/README.md#update_property_payment) - Update a payment
* [update_property_prospect](docs/sdks/property/README.md#update_property_prospect) - Update a prospect
* [update_property_reservation](docs/sdks/property/README.md#update_property_reservation) - Update a reservation
* [update_property_resident](docs/sdks/property/README.md#update_property_resident) - Update a resident
* [update_property_review](docs/sdks/property/README.md#update_property_review) - Update a review
* [update_property_unit](docs/sdks/property/README.md#update_property_unit) - Update an unit
* [update_property_workorder](docs/sdks/property/README.md#update_property_workorder) - Update a workorder

### [Prospect](docs/sdks/prospect/README.md)

* [create_property_prospect](docs/sdks/prospect/README.md#create_property_prospect) - Create a prospect
* [get_property_prospect](docs/sdks/prospect/README.md#get_property_prospect) - Retrieve a prospect
* [list_property_prospects](docs/sdks/prospect/README.md#list_property_prospects) - List all prospects
* [patch_property_prospect](docs/sdks/prospect/README.md#patch_property_prospect) - Update a prospect
* [remove_property_prospect](docs/sdks/prospect/README.md#remove_property_prospect) - Remove a prospect
* [update_property_prospect](docs/sdks/prospect/README.md#update_property_prospect) - Update a prospect

### [Pullrequest](docs/sdks/pullrequest/README.md)

* [create_repo_pullrequest](docs/sdks/pullrequest/README.md#create_repo_pullrequest) - Create a pullrequest
* [get_repo_pullrequest](docs/sdks/pullrequest/README.md#get_repo_pullrequest) - Retrieve a pullrequest
* [list_repo_pullrequests](docs/sdks/pullrequest/README.md#list_repo_pullrequests) - List all pullrequests
* [patch_repo_pullrequest](docs/sdks/pullrequest/README.md#patch_repo_pullrequest) - Update a pullrequest
* [remove_repo_pullrequest](docs/sdks/pullrequest/README.md#remove_repo_pullrequest) - Remove a pullrequest
* [update_repo_pullrequest](docs/sdks/pullrequest/README.md#update_repo_pullrequest) - Update a pullrequest

### [Purchaseorder](docs/sdks/purchaseorder/README.md)

* [create_accounting_purchaseorder](docs/sdks/purchaseorder/README.md#create_accounting_purchaseorder) - Create a purchaseorder
* [get_accounting_purchaseorder](docs/sdks/purchaseorder/README.md#get_accounting_purchaseorder) - Retrieve a purchaseorder
* [list_accounting_purchaseorders](docs/sdks/purchaseorder/README.md#list_accounting_purchaseorders) - List all purchaseorders
* [patch_accounting_purchaseorder](docs/sdks/purchaseorder/README.md#patch_accounting_purchaseorder) - Update a purchaseorder
* [remove_accounting_purchaseorder](docs/sdks/purchaseorder/README.md#remove_accounting_purchaseorder) - Remove a purchaseorder
* [update_accounting_purchaseorder](docs/sdks/purchaseorder/README.md#update_accounting_purchaseorder) - Update a purchaseorder

### [Purchasereceipt](docs/sdks/purchasereceipt/README.md)

* [get_accounting_purchasereceipt](docs/sdks/purchasereceipt/README.md#get_accounting_purchasereceipt) - Retrieve a purchasereceipt
* [list_accounting_purchasereceipts](docs/sdks/purchasereceipt/README.md#list_accounting_purchasereceipts) - List all purchasereceipts

### [Qms](docs/sdks/qms/README.md)

* [create_qms_action](docs/sdks/qms/README.md#create_qms_action) - Create an action
* [create_qms_audit](docs/sdks/qms/README.md#create_qms_audit) - Create an audit
* [create_qms_inspection](docs/sdks/qms/README.md#create_qms_inspection) - Create an inspection
* [create_qms_issue](docs/sdks/qms/README.md#create_qms_issue) - Create an issue
* [get_qms_action](docs/sdks/qms/README.md#get_qms_action) - Retrieve an action
* [get_qms_audit](docs/sdks/qms/README.md#get_qms_audit) - Retrieve an audit
* [get_qms_inspection](docs/sdks/qms/README.md#get_qms_inspection) - Retrieve an inspection
* [get_qms_issue](docs/sdks/qms/README.md#get_qms_issue) - Retrieve an issue
* [list_qms_actions](docs/sdks/qms/README.md#list_qms_actions) - List all actions
* [list_qms_audits](docs/sdks/qms/README.md#list_qms_audits) - List all audits
* [list_qms_inspections](docs/sdks/qms/README.md#list_qms_inspections) - List all inspections
* [list_qms_issues](docs/sdks/qms/README.md#list_qms_issues) - List all issues
* [patch_qms_action](docs/sdks/qms/README.md#patch_qms_action) - Update an action
* [patch_qms_audit](docs/sdks/qms/README.md#patch_qms_audit) - Update an audit
* [patch_qms_inspection](docs/sdks/qms/README.md#patch_qms_inspection) - Update an inspection
* [patch_qms_issue](docs/sdks/qms/README.md#patch_qms_issue) - Update an issue
* [update_qms_action](docs/sdks/qms/README.md#update_qms_action) - Update an action
* [update_qms_audit](docs/sdks/qms/README.md#update_qms_audit) - Update an audit
* [update_qms_inspection](docs/sdks/qms/README.md#update_qms_inspection) - Update an inspection
* [update_qms_issue](docs/sdks/qms/README.md#update_qms_issue) - Update an issue

### [Query](docs/sdks/query/README.md)

* [create_datastore_query](docs/sdks/query/README.md#create_datastore_query) - Create a query

### [Quote](docs/sdks/quote/README.md)

* [create_accounting_quote](docs/sdks/quote/README.md#create_accounting_quote) - Create a quote
* [create_printing_quote](docs/sdks/quote/README.md#create_printing_quote) - Create a quote
* [create_property_quote](docs/sdks/quote/README.md#create_property_quote) - Create a quote
* [get_accounting_quote](docs/sdks/quote/README.md#get_accounting_quote) - Retrieve a quote
* [list_accounting_quotes](docs/sdks/quote/README.md#list_accounting_quotes) - List all quotes
* [patch_accounting_quote](docs/sdks/quote/README.md#patch_accounting_quote) - Update a quote
* [remove_accounting_quote](docs/sdks/quote/README.md#remove_accounting_quote) - Remove a quote
* [update_accounting_quote](docs/sdks/quote/README.md#update_accounting_quote) - Update a quote

### [Rate](docs/sdks/rate/README.md)

* [create_shipping_rate](docs/sdks/rate/README.md#create_shipping_rate) - Create a rate

### [Rateplan](docs/sdks/rateplan/README.md)

* [get_property_rateplan](docs/sdks/rateplan/README.md#get_property_rateplan) - Retrieve a rateplan
* [list_property_rateplans](docs/sdks/rateplan/README.md#list_property_rateplans) - List all rateplans

### [Record](docs/sdks/record/README.md)

* [create_datastore_record](docs/sdks/record/README.md#create_datastore_record) - Create a record
* [get_datastore_record](docs/sdks/record/README.md#get_datastore_record) - Retrieve a record
* [list_datastore_records](docs/sdks/record/README.md#list_datastore_records) - List all records
* [patch_datastore_record](docs/sdks/record/README.md#patch_datastore_record) - Update a record
* [remove_datastore_record](docs/sdks/record/README.md#remove_datastore_record) - Remove a record
* [update_datastore_record](docs/sdks/record/README.md#update_datastore_record) - Update a record

### [Recording](docs/sdks/recording/README.md)

* [create_uc_recording](docs/sdks/recording/README.md#create_uc_recording) - Create a recording
* [get_calendar_recording](docs/sdks/recording/README.md#get_calendar_recording) - Retrieve a recording
* [get_uc_recording](docs/sdks/recording/README.md#get_uc_recording) - Retrieve a recording
* [list_calendar_recordings](docs/sdks/recording/README.md#list_calendar_recordings) - List all recordings
* [list_uc_recordings](docs/sdks/recording/README.md#list_uc_recordings) - List all recordings
* [patch_uc_recording](docs/sdks/recording/README.md#patch_uc_recording) - Update a recording
* [remove_uc_recording](docs/sdks/recording/README.md#remove_uc_recording) - Remove a recording
* [update_uc_recording](docs/sdks/recording/README.md#update_uc_recording) - Update a recording

### [Refund](docs/sdks/refund/README.md)

* [get_payment_refund](docs/sdks/refund/README.md#get_payment_refund) - Retrieve a refund
* [list_payment_refunds](docs/sdks/refund/README.md#list_payment_refunds) - List all refunds

### [Region](docs/sdks/region/README.md)

* [get_compute_region](docs/sdks/region/README.md#get_compute_region) - Retrieve a region
* [list_compute_regions](docs/sdks/region/README.md#list_compute_regions) - List all regions

### [Repairorder](docs/sdks/repairorder/README.md)

* [create_dms_repairorder](docs/sdks/repairorder/README.md#create_dms_repairorder) - Create a repairorder
* [get_dms_repairorder](docs/sdks/repairorder/README.md#get_dms_repairorder) - Retrieve a repairorder
* [list_dms_repairorders](docs/sdks/repairorder/README.md#list_dms_repairorders) - List all repairorders
* [patch_dms_repairorder](docs/sdks/repairorder/README.md#patch_dms_repairorder) - Update a repairorder
* [update_dms_repairorder](docs/sdks/repairorder/README.md#update_dms_repairorder) - Update a repairorder

### [Repo](docs/sdks/repo/README.md)

* [create_repo_branch](docs/sdks/repo/README.md#create_repo_branch) - Create a branch
* [create_repo_commit](docs/sdks/repo/README.md#create_repo_commit) - Create a commit
* [create_repo_organization](docs/sdks/repo/README.md#create_repo_organization) - Create an organization
* [create_repo_pullrequest](docs/sdks/repo/README.md#create_repo_pullrequest) - Create a pullrequest
* [create_repo_repository](docs/sdks/repo/README.md#create_repo_repository) - Create a repository
* [get_repo_branch](docs/sdks/repo/README.md#get_repo_branch) - Retrieve a branch
* [get_repo_commit](docs/sdks/repo/README.md#get_repo_commit) - Retrieve a commit
* [get_repo_organization](docs/sdks/repo/README.md#get_repo_organization) - Retrieve an organization
* [get_repo_pullrequest](docs/sdks/repo/README.md#get_repo_pullrequest) - Retrieve a pullrequest
* [get_repo_repository](docs/sdks/repo/README.md#get_repo_repository) - Retrieve a repository
* [list_repo_branches](docs/sdks/repo/README.md#list_repo_branches) - List all branches
* [list_repo_commits](docs/sdks/repo/README.md#list_repo_commits) - List all commits
* [list_repo_organizations](docs/sdks/repo/README.md#list_repo_organizations) - List all organizations
* [list_repo_pullrequests](docs/sdks/repo/README.md#list_repo_pullrequests) - List all pullrequests
* [list_repo_repositories](docs/sdks/repo/README.md#list_repo_repositories) - List all repositories
* [patch_repo_branch](docs/sdks/repo/README.md#patch_repo_branch) - Update a branch
* [patch_repo_commit](docs/sdks/repo/README.md#patch_repo_commit) - Update a commit
* [patch_repo_organization](docs/sdks/repo/README.md#patch_repo_organization) - Update an organization
* [patch_repo_pullrequest](docs/sdks/repo/README.md#patch_repo_pullrequest) - Update a pullrequest
* [patch_repo_repository](docs/sdks/repo/README.md#patch_repo_repository) - Update a repository
* [remove_repo_branch](docs/sdks/repo/README.md#remove_repo_branch) - Remove a branch
* [remove_repo_commit](docs/sdks/repo/README.md#remove_repo_commit) - Remove a commit
* [remove_repo_organization](docs/sdks/repo/README.md#remove_repo_organization) - Remove an organization
* [remove_repo_pullrequest](docs/sdks/repo/README.md#remove_repo_pullrequest) - Remove a pullrequest
* [remove_repo_repository](docs/sdks/repo/README.md#remove_repo_repository) - Remove a repository
* [update_repo_branch](docs/sdks/repo/README.md#update_repo_branch) - Update a branch
* [update_repo_commit](docs/sdks/repo/README.md#update_repo_commit) - Update a commit
* [update_repo_organization](docs/sdks/repo/README.md#update_repo_organization) - Update an organization
* [update_repo_pullrequest](docs/sdks/repo/README.md#update_repo_pullrequest) - Update a pullrequest
* [update_repo_repository](docs/sdks/repo/README.md#update_repo_repository) - Update a repository

### [Report](docs/sdks/report/README.md)

* [get_healthcare_report](docs/sdks/report/README.md#get_healthcare_report) - Retrieve a report
* [list_ads_reports](docs/sdks/report/README.md#list_ads_reports) - List all reports
* [list_affiliate_reports](docs/sdks/report/README.md#list_affiliate_reports) - List all reports
* [list_analytics_reports](docs/sdks/report/README.md#list_analytics_reports) - List all reports
* [list_healthcare_reports](docs/sdks/report/README.md#list_healthcare_reports) - List all reports
* [list_martech_reports](docs/sdks/report/README.md#list_martech_reports) - List all reports

### [Repository](docs/sdks/repository/README.md)

* [create_repo_repository](docs/sdks/repository/README.md#create_repo_repository) - Create a repository
* [get_repo_repository](docs/sdks/repository/README.md#get_repo_repository) - Retrieve a repository
* [list_repo_repositories](docs/sdks/repository/README.md#list_repo_repositories) - List all repositories
* [patch_repo_repository](docs/sdks/repository/README.md#patch_repo_repository) - Update a repository
* [remove_repo_repository](docs/sdks/repository/README.md#remove_repo_repository) - Remove a repository
* [update_repo_repository](docs/sdks/repository/README.md#update_repo_repository) - Update a repository

### [Request](docs/sdks/request/README.md)

* [create_verification_request](docs/sdks/request/README.md#create_verification_request) - Create a request
* [get_verification_request](docs/sdks/request/README.md#get_verification_request) - Retrieve a request
* [list_verification_requests](docs/sdks/request/README.md#list_verification_requests) - List all requests
* [patch_verification_request](docs/sdks/request/README.md#patch_verification_request) - Update a request
* [remove_verification_request](docs/sdks/request/README.md#remove_verification_request) - Remove a request
* [update_verification_request](docs/sdks/request/README.md#update_verification_request) - Update a request

### [Reservation](docs/sdks/reservation/README.md)

* [create_commerce_reservation](docs/sdks/reservation/README.md#create_commerce_reservation) - Create a reservation
* [create_property_reservation](docs/sdks/reservation/README.md#create_property_reservation) - Create a reservation
* [get_commerce_reservation](docs/sdks/reservation/README.md#get_commerce_reservation) - Retrieve a reservation
* [get_property_reservation](docs/sdks/reservation/README.md#get_property_reservation) - Retrieve a reservation
* [list_commerce_reservations](docs/sdks/reservation/README.md#list_commerce_reservations) - List all reservations
* [list_property_reservations](docs/sdks/reservation/README.md#list_property_reservations) - List all reservations
* [patch_commerce_reservation](docs/sdks/reservation/README.md#patch_commerce_reservation) - Update a reservation
* [patch_property_reservation](docs/sdks/reservation/README.md#patch_property_reservation) - Update a reservation
* [remove_commerce_reservation](docs/sdks/reservation/README.md#remove_commerce_reservation) - Remove a reservation
* [remove_property_reservation](docs/sdks/reservation/README.md#remove_property_reservation) - Remove a reservation
* [update_commerce_reservation](docs/sdks/reservation/README.md#update_commerce_reservation) - Update a reservation
* [update_property_reservation](docs/sdks/reservation/README.md#update_property_reservation) - Update a reservation

### [Resident](docs/sdks/resident/README.md)

* [create_property_resident](docs/sdks/resident/README.md#create_property_resident) - Create a resident
* [get_property_resident](docs/sdks/resident/README.md#get_property_resident) - Retrieve a resident
* [list_property_residents](docs/sdks/resident/README.md#list_property_residents) - List all residents
* [patch_property_resident](docs/sdks/resident/README.md#patch_property_resident) - Update a resident
* [remove_property_resident](docs/sdks/resident/README.md#remove_property_resident) - Remove a resident
* [update_property_resident](docs/sdks/resident/README.md#update_property_resident) - Update a resident

### [Return](docs/sdks/return/README.md)

* [get_commerce_return](docs/sdks/return/README.md#get_commerce_return) - Retrieve a return
* [list_commerce_returns](docs/sdks/return/README.md#list_commerce_returns) - List all returns

### [Review](docs/sdks/review/README.md)

* [create_commerce_review](docs/sdks/review/README.md#create_commerce_review) - Create a review
* [get_commerce_review](docs/sdks/review/README.md#get_commerce_review) - Retrieve a review
* [get_performance_review](docs/sdks/review/README.md#get_performance_review) - Retrieve a review
* [get_property_review](docs/sdks/review/README.md#get_property_review) - Retrieve a review
* [get_social_review](docs/sdks/review/README.md#get_social_review) - Retrieve a review
* [list_commerce_reviews](docs/sdks/review/README.md#list_commerce_reviews) - List all reviews
* [list_performance_reviews](docs/sdks/review/README.md#list_performance_reviews) - List all reviews
* [list_property_reviews](docs/sdks/review/README.md#list_property_reviews) - List all reviews
* [list_social_reviews](docs/sdks/review/README.md#list_social_reviews) - List all reviews
* [patch_commerce_review](docs/sdks/review/README.md#patch_commerce_review) - Update a review
* [patch_property_review](docs/sdks/review/README.md#patch_property_review) - Update a review
* [patch_social_review](docs/sdks/review/README.md#patch_social_review) - Update a review
* [remove_commerce_review](docs/sdks/review/README.md#remove_commerce_review) - Remove a review
* [update_commerce_review](docs/sdks/review/README.md#update_commerce_review) - Update a review
* [update_property_review](docs/sdks/review/README.md#update_property_review) - Update a review
* [update_social_review](docs/sdks/review/README.md#update_social_review) - Update a review

### [Room](docs/sdks/room/README.md)

* [get_calendar_room](docs/sdks/room/README.md#get_calendar_room) - Retrieve a room
* [list_calendar_rooms](docs/sdks/room/README.md#list_calendar_rooms) - List all rooms

### [Saleschannel](docs/sdks/saleschannel/README.md)

* [create_commerce_saleschannel](docs/sdks/saleschannel/README.md#create_commerce_saleschannel) - Create a saleschannel
* [get_commerce_saleschannel](docs/sdks/saleschannel/README.md#get_commerce_saleschannel) - Retrieve a saleschannel
* [list_commerce_saleschannels](docs/sdks/saleschannel/README.md#list_commerce_saleschannels) - List all saleschannels
* [patch_commerce_saleschannel](docs/sdks/saleschannel/README.md#patch_commerce_saleschannel) - Update a saleschannel
* [remove_commerce_saleschannel](docs/sdks/saleschannel/README.md#remove_commerce_saleschannel) - Remove a saleschannel
* [update_commerce_saleschannel](docs/sdks/saleschannel/README.md#update_commerce_saleschannel) - Update a saleschannel

### [Salesorder](docs/sdks/salesorder/README.md)

* [create_accounting_salesorder](docs/sdks/salesorder/README.md#create_accounting_salesorder) - Create a salesorder
* [get_accounting_salesorder](docs/sdks/salesorder/README.md#get_accounting_salesorder) - Retrieve a salesorder
* [list_accounting_salesorders](docs/sdks/salesorder/README.md#list_accounting_salesorders) - List all salesorders
* [patch_accounting_salesorder](docs/sdks/salesorder/README.md#patch_accounting_salesorder) - Update a salesorder
* [remove_accounting_salesorder](docs/sdks/salesorder/README.md#remove_accounting_salesorder) - Remove a salesorder
* [update_accounting_salesorder](docs/sdks/salesorder/README.md#update_accounting_salesorder) - Update a salesorder

### [Salesreceipt](docs/sdks/salesreceipt/README.md)

* [get_accounting_salesreceipt](docs/sdks/salesreceipt/README.md#get_accounting_salesreceipt) - Retrieve a salesreceipt
* [list_accounting_salesreceipts](docs/sdks/salesreceipt/README.md#list_accounting_salesreceipts) - List all salesreceipts

### [Saml](docs/sdks/saml/README.md)

* [get_unified_integration_saml](docs/sdks/saml/README.md#get_unified_integration_saml) - Sign in a user via SAML

### [Scim](docs/sdks/scim/README.md)

* [create_scim_groups](docs/sdks/scim/README.md#create_scim_groups) - Create group
* [create_scim_users](docs/sdks/scim/README.md#create_scim_users) - Create user
* [get_scim_groups](docs/sdks/scim/README.md#get_scim_groups) - Get group
* [get_scim_users](docs/sdks/scim/README.md#get_scim_users) - Get user
* [list_scim_groups](docs/sdks/scim/README.md#list_scim_groups) - List groups
* [list_scim_users](docs/sdks/scim/README.md#list_scim_users) - List users
* [patch_scim_groups](docs/sdks/scim/README.md#patch_scim_groups) - Update group
* [patch_scim_users](docs/sdks/scim/README.md#patch_scim_users) - Update user
* [remove_scim_groups](docs/sdks/scim/README.md#remove_scim_groups) - Delete group
* [remove_scim_users](docs/sdks/scim/README.md#remove_scim_users) - Delete user
* [update_scim_groups](docs/sdks/scim/README.md#update_scim_groups) - Update group
* [update_scim_users](docs/sdks/scim/README.md#update_scim_users) - Update user

### [Scorecard](docs/sdks/scorecard/README.md)

* [create_ats_scorecard](docs/sdks/scorecard/README.md#create_ats_scorecard) - Create a scorecard
* [get_ats_scorecard](docs/sdks/scorecard/README.md#get_ats_scorecard) - Retrieve a scorecard
* [get_uc_scorecard](docs/sdks/scorecard/README.md#get_uc_scorecard) - Retrieve a scorecard
* [list_ats_scorecards](docs/sdks/scorecard/README.md#list_ats_scorecards) - List all scorecards
* [list_uc_scorecards](docs/sdks/scorecard/README.md#list_uc_scorecards) - List all scorecards
* [patch_ats_scorecard](docs/sdks/scorecard/README.md#patch_ats_scorecard) - Update a scorecard
* [remove_ats_scorecard](docs/sdks/scorecard/README.md#remove_ats_scorecard) - Remove a scorecard
* [update_ats_scorecard](docs/sdks/scorecard/README.md#update_ats_scorecard) - Update a scorecard

### [Scorecardtemplate](docs/sdks/scorecardtemplate/README.md)

* [get_uc_scorecardtemplate](docs/sdks/scorecardtemplate/README.md#get_uc_scorecardtemplate) - Retrieve a scorecardtemplate
* [list_uc_scorecardtemplates](docs/sdks/scorecardtemplate/README.md#list_uc_scorecardtemplates) - List all scorecardtemplates

### [Secretsmanager](docs/sdks/secretsmanager/README.md)

* [create_unified_secretsmanager](docs/sdks/secretsmanager/README.md#create_unified_secretsmanager) - Create secrets manager
* [get_unified_secretsmanager](docs/sdks/secretsmanager/README.md#get_unified_secretsmanager) - Retrieve secrets manager
* [list_unified_secretsmanager_instructions](docs/sdks/secretsmanager/README.md#list_unified_secretsmanager_instructions) - List secrets manager setup instructions
* [list_unified_secretsmanager_secrets](docs/sdks/secretsmanager/README.md#list_unified_secretsmanager_secrets) - List secrets in a secrets manager
* [list_unified_secretsmanagers](docs/sdks/secretsmanager/README.md#list_unified_secretsmanagers) - List secrets managers
* [patch_unified_secretsmanager](docs/sdks/secretsmanager/README.md#patch_unified_secretsmanager) - Update secrets manager
* [remove_unified_secretsmanager](docs/sdks/secretsmanager/README.md#remove_unified_secretsmanager) - Remove secrets manager
* [update_unified_secretsmanager](docs/sdks/secretsmanager/README.md#update_unified_secretsmanager) - Update secrets manager

### [Segment](docs/sdks/segment/README.md)

* [create_cdp_segment](docs/sdks/segment/README.md#create_cdp_segment) - Create a segment
* [get_cdp_segment](docs/sdks/segment/README.md#get_cdp_segment) - Retrieve a segment
* [list_cdp_segments](docs/sdks/segment/README.md#list_cdp_segments) - List all segments
* [patch_cdp_segment](docs/sdks/segment/README.md#patch_cdp_segment) - Update a segment
* [remove_cdp_segment](docs/sdks/segment/README.md#remove_cdp_segment) - Remove a segment
* [update_cdp_segment](docs/sdks/segment/README.md#update_cdp_segment) - Update a segment

### [Service](docs/sdks/service/README.md)

* [create_compute_service](docs/sdks/service/README.md#create_compute_service) - Create a service
* [get_compute_service](docs/sdks/service/README.md#get_compute_service) - Retrieve a service
* [list_compute_services](docs/sdks/service/README.md#list_compute_services) - List all services
* [patch_compute_service](docs/sdks/service/README.md#patch_compute_service) - Update a service
* [remove_compute_service](docs/sdks/service/README.md#remove_compute_service) - Remove a service
* [update_compute_service](docs/sdks/service/README.md#update_compute_service) - Update a service

### [Session](docs/sdks/session/README.md)

* [get_analytics_session](docs/sdks/session/README.md#get_analytics_session) - Retrieve a session
* [list_analytics_sessions](docs/sdks/session/README.md#list_analytics_sessions) - List all sessions

### [Shipment](docs/sdks/shipment/README.md)

* [create_shipping_shipment](docs/sdks/shipment/README.md#create_shipping_shipment) - Create a shipment
* [get_shipping_shipment](docs/sdks/shipment/README.md#get_shipping_shipment) - Retrieve a shipment
* [list_shipping_shipments](docs/sdks/shipment/README.md#list_shipping_shipments) - List all shipments
* [patch_shipping_shipment](docs/sdks/shipment/README.md#patch_shipping_shipment) - Update a shipment
* [remove_shipping_shipment](docs/sdks/shipment/README.md#remove_shipping_shipment) - Remove a shipment
* [update_shipping_shipment](docs/sdks/shipment/README.md#update_shipping_shipment) - Update a shipment

### [Shipping](docs/sdks/shipping/README.md)

* [create_shipping_label](docs/sdks/shipping/README.md#create_shipping_label) - Create a label
* [create_shipping_rate](docs/sdks/shipping/README.md#create_shipping_rate) - Create a rate
* [create_shipping_shipment](docs/sdks/shipping/README.md#create_shipping_shipment) - Create a shipment
* [get_shipping_carrier](docs/sdks/shipping/README.md#get_shipping_carrier) - Retrieve a carrier
* [get_shipping_label](docs/sdks/shipping/README.md#get_shipping_label) - Retrieve a label
* [get_shipping_shipment](docs/sdks/shipping/README.md#get_shipping_shipment) - Retrieve a shipment
* [get_shipping_tracking](docs/sdks/shipping/README.md#get_shipping_tracking) - Retrieve a tracking
* [list_shipping_carriers](docs/sdks/shipping/README.md#list_shipping_carriers) - List all carriers
* [list_shipping_labels](docs/sdks/shipping/README.md#list_shipping_labels) - List all labels
* [list_shipping_shipments](docs/sdks/shipping/README.md#list_shipping_shipments) - List all shipments
* [list_shipping_trackings](docs/sdks/shipping/README.md#list_shipping_trackings) - List all trackings
* [patch_shipping_label](docs/sdks/shipping/README.md#patch_shipping_label) - Update a label
* [patch_shipping_shipment](docs/sdks/shipping/README.md#patch_shipping_shipment) - Update a shipment
* [remove_shipping_label](docs/sdks/shipping/README.md#remove_shipping_label) - Remove a label
* [remove_shipping_shipment](docs/sdks/shipping/README.md#remove_shipping_shipment) - Remove a shipment
* [update_shipping_label](docs/sdks/shipping/README.md#update_shipping_label) - Update a label
* [update_shipping_shipment](docs/sdks/shipping/README.md#update_shipping_shipment) - Update a shipment

### [Signatory](docs/sdks/signatory/README.md)

* [create_signing_signatory](docs/sdks/signatory/README.md#create_signing_signatory) - Create a signatory
* [get_signing_signatory](docs/sdks/signatory/README.md#get_signing_signatory) - Retrieve a signatory
* [list_signing_signatories](docs/sdks/signatory/README.md#list_signing_signatories) - List all signatories
* [patch_signing_signatory](docs/sdks/signatory/README.md#patch_signing_signatory) - Update a signatory
* [remove_signing_signatory](docs/sdks/signatory/README.md#remove_signing_signatory) - Remove a signatory
* [update_signing_signatory](docs/sdks/signatory/README.md#update_signing_signatory) - Update a signatory

### [Signing](docs/sdks/signing/README.md)

* [create_signing_document](docs/sdks/signing/README.md#create_signing_document) - Create a document
* [create_signing_signatory](docs/sdks/signing/README.md#create_signing_signatory) - Create a signatory
* [get_signing_document](docs/sdks/signing/README.md#get_signing_document) - Retrieve a document
* [get_signing_signatory](docs/sdks/signing/README.md#get_signing_signatory) - Retrieve a signatory
* [get_signing_template](docs/sdks/signing/README.md#get_signing_template) - Retrieve a template
* [list_signing_documents](docs/sdks/signing/README.md#list_signing_documents) - List all documents
* [list_signing_signatories](docs/sdks/signing/README.md#list_signing_signatories) - List all signatories
* [list_signing_templates](docs/sdks/signing/README.md#list_signing_templates) - List all templates
* [patch_signing_document](docs/sdks/signing/README.md#patch_signing_document) - Update a document
* [patch_signing_signatory](docs/sdks/signing/README.md#patch_signing_signatory) - Update a signatory
* [remove_signing_document](docs/sdks/signing/README.md#remove_signing_document) - Remove a document
* [remove_signing_signatory](docs/sdks/signing/README.md#remove_signing_signatory) - Remove a signatory
* [update_signing_document](docs/sdks/signing/README.md#update_signing_document) - Update a document
* [update_signing_signatory](docs/sdks/signing/README.md#update_signing_signatory) - Update a signatory

### [Skill](docs/sdks/skill/README.md)

* [get_genai_skill](docs/sdks/skill/README.md#get_genai_skill) - Retrieve a skill
* [list_genai_skills](docs/sdks/skill/README.md#list_genai_skills) - List all skills
* [remove_genai_skill](docs/sdks/skill/README.md#remove_genai_skill) - Remove a skill

### [Slot](docs/sdks/slot/README.md)

* [get_healthcare_slot](docs/sdks/slot/README.md#get_healthcare_slot) - Retrieve a slot
* [list_healthcare_slots](docs/sdks/slot/README.md#list_healthcare_slots) - List all slots

### [Snapshot](docs/sdks/snapshot/README.md)

* [create_compute_snapshot](docs/sdks/snapshot/README.md#create_compute_snapshot) - Create a snapshot
* [get_compute_snapshot](docs/sdks/snapshot/README.md#get_compute_snapshot) - Retrieve a snapshot
* [list_compute_snapshots](docs/sdks/snapshot/README.md#list_compute_snapshots) - List all snapshots
* [patch_compute_snapshot](docs/sdks/snapshot/README.md#patch_compute_snapshot) - Update a snapshot
* [remove_compute_snapshot](docs/sdks/snapshot/README.md#remove_compute_snapshot) - Remove a snapshot
* [update_compute_snapshot](docs/sdks/snapshot/README.md#update_compute_snapshot) - Update a snapshot

### [Social](docs/sdks/social/README.md)

* [create_social_comment](docs/sdks/social/README.md#create_social_comment) - Create a comment
* [create_social_post](docs/sdks/social/README.md#create_social_post) - Create a post
* [get_social_comment](docs/sdks/social/README.md#get_social_comment) - Retrieve a comment
* [get_social_insight](docs/sdks/social/README.md#get_social_insight) - Retrieve an insight
* [get_social_post](docs/sdks/social/README.md#get_social_post) - Retrieve a post
* [get_social_profile](docs/sdks/social/README.md#get_social_profile) - Retrieve a profile
* [get_social_review](docs/sdks/social/README.md#get_social_review) - Retrieve a review
* [list_social_comments](docs/sdks/social/README.md#list_social_comments) - List all comments
* [list_social_insights](docs/sdks/social/README.md#list_social_insights) - List all insights
* [list_social_posts](docs/sdks/social/README.md#list_social_posts) - List all posts
* [list_social_profiles](docs/sdks/social/README.md#list_social_profiles) - List all profiles
* [list_social_reviews](docs/sdks/social/README.md#list_social_reviews) - List all reviews
* [patch_social_comment](docs/sdks/social/README.md#patch_social_comment) - Update a comment
* [patch_social_post](docs/sdks/social/README.md#patch_social_post) - Update a post
* [patch_social_review](docs/sdks/social/README.md#patch_social_review) - Update a review
* [remove_social_comment](docs/sdks/social/README.md#remove_social_comment) - Remove a comment
* [remove_social_post](docs/sdks/social/README.md#remove_social_post) - Remove a post
* [update_social_comment](docs/sdks/social/README.md#update_social_comment) - Update a comment
* [update_social_post](docs/sdks/social/README.md#update_social_post) - Update a post
* [update_social_review](docs/sdks/social/README.md#update_social_review) - Update a review

### [Source](docs/sdks/source/README.md)

* [create_cdp_source](docs/sdks/source/README.md#create_cdp_source) - Create a source
* [get_cdp_source](docs/sdks/source/README.md#get_cdp_source) - Retrieve a source
* [list_cdp_sources](docs/sdks/source/README.md#list_cdp_sources) - List all sources
* [patch_cdp_source](docs/sdks/source/README.md#patch_cdp_source) - Update a source
* [remove_cdp_source](docs/sdks/source/README.md#remove_cdp_source) - Remove a source
* [update_cdp_source](docs/sdks/source/README.md#update_cdp_source) - Update a source

### [Space](docs/sdks/space/README.md)

* [create_kms_space](docs/sdks/space/README.md#create_kms_space) - Create a space
* [get_kms_space](docs/sdks/space/README.md#get_kms_space) - Retrieve a space
* [list_kms_spaces](docs/sdks/space/README.md#list_kms_spaces) - List all spaces
* [patch_kms_space](docs/sdks/space/README.md#patch_kms_space) - Update a space
* [remove_kms_space](docs/sdks/space/README.md#remove_kms_space) - Remove a space
* [update_kms_space](docs/sdks/space/README.md#update_kms_space) - Update a space

### [Storage](docs/sdks/storage/README.md)

* [create_storage_file](docs/sdks/storage/README.md#create_storage_file) - Create a file
* [get_storage_file](docs/sdks/storage/README.md#get_storage_file) - Retrieve a file
* [list_storage_files](docs/sdks/storage/README.md#list_storage_files) - List all files
* [patch_storage_file](docs/sdks/storage/README.md#patch_storage_file) - Update a file
* [remove_storage_file](docs/sdks/storage/README.md#remove_storage_file) - Remove a file
* [update_storage_file](docs/sdks/storage/README.md#update_storage_file) - Update a file

### [Student](docs/sdks/student/README.md)

* [create_lms_student](docs/sdks/student/README.md#create_lms_student) - Create a student
* [get_lms_student](docs/sdks/student/README.md#get_lms_student) - Retrieve a student
* [list_lms_students](docs/sdks/student/README.md#list_lms_students) - List all students
* [patch_lms_student](docs/sdks/student/README.md#patch_lms_student) - Update a student
* [remove_lms_student](docs/sdks/student/README.md#remove_lms_student) - Remove a student
* [update_lms_student](docs/sdks/student/README.md#update_lms_student) - Update a student

### [Submission](docs/sdks/submission/README.md)

* [get_forms_submission](docs/sdks/submission/README.md#get_forms_submission) - Retrieve a submission
* [list_forms_submissions](docs/sdks/submission/README.md#list_forms_submissions) - List all submissions

### [Subscription](docs/sdks/subscription/README.md)

* [create_payment_subscription](docs/sdks/subscription/README.md#create_payment_subscription) - Create a subscription
* [get_payment_subscription](docs/sdks/subscription/README.md#get_payment_subscription) - Retrieve a subscription
* [list_payment_subscriptions](docs/sdks/subscription/README.md#list_payment_subscriptions) - List all subscriptions
* [patch_payment_subscription](docs/sdks/subscription/README.md#patch_payment_subscription) - Update a subscription
* [remove_payment_subscription](docs/sdks/subscription/README.md#remove_payment_subscription) - Remove a subscription
* [update_payment_subscription](docs/sdks/subscription/README.md#update_payment_subscription) - Update a subscription

### [Table](docs/sdks/table/README.md)

* [create_datastore_table](docs/sdks/table/README.md#create_datastore_table) - Create a table
* [get_commerce_table](docs/sdks/table/README.md#get_commerce_table) - Retrieve a table
* [get_datastore_table](docs/sdks/table/README.md#get_datastore_table) - Retrieve a table
* [list_commerce_tables](docs/sdks/table/README.md#list_commerce_tables) - List all tables
* [list_datastore_tables](docs/sdks/table/README.md#list_datastore_tables) - List all tables
* [patch_datastore_table](docs/sdks/table/README.md#patch_datastore_table) - Update a table
* [remove_datastore_table](docs/sdks/table/README.md#remove_datastore_table) - Remove a table
* [update_datastore_table](docs/sdks/table/README.md#update_datastore_table) - Update a table

### [Target](docs/sdks/target/README.md)

* [get_ads_target](docs/sdks/target/README.md#get_ads_target) - Retrieve a target
* [list_ads_targets](docs/sdks/target/README.md#list_ads_targets) - List all targets

### [Task](docs/sdks/task/README.md)

* [create_genai_task](docs/sdks/task/README.md#create_genai_task) - Create a task
* [create_task_comment](docs/sdks/task/README.md#create_task_comment) - Create a comment
* [create_task_project](docs/sdks/task/README.md#create_task_project) - Create a project
* [create_task_task](docs/sdks/task/README.md#create_task_task) - Create a task
* [get_genai_task](docs/sdks/task/README.md#get_genai_task) - Retrieve a task
* [get_task_change](docs/sdks/task/README.md#get_task_change) - Retrieve a change
* [get_task_comment](docs/sdks/task/README.md#get_task_comment) - Retrieve a comment
* [get_task_project](docs/sdks/task/README.md#get_task_project) - Retrieve a project
* [get_task_task](docs/sdks/task/README.md#get_task_task) - Retrieve a task
* [list_genai_tasks](docs/sdks/task/README.md#list_genai_tasks) - List all tasks
* [list_task_changes](docs/sdks/task/README.md#list_task_changes) - List all changes
* [list_task_comments](docs/sdks/task/README.md#list_task_comments) - List all comments
* [list_task_projects](docs/sdks/task/README.md#list_task_projects) - List all projects
* [list_task_tasks](docs/sdks/task/README.md#list_task_tasks) - List all tasks
* [patch_genai_task](docs/sdks/task/README.md#patch_genai_task) - Update a task
* [patch_task_comment](docs/sdks/task/README.md#patch_task_comment) - Update a comment
* [patch_task_project](docs/sdks/task/README.md#patch_task_project) - Update a project
* [patch_task_task](docs/sdks/task/README.md#patch_task_task) - Update a task
* [remove_genai_task](docs/sdks/task/README.md#remove_genai_task) - Remove a task
* [remove_task_comment](docs/sdks/task/README.md#remove_task_comment) - Remove a comment
* [remove_task_project](docs/sdks/task/README.md#remove_task_project) - Remove a project
* [remove_task_task](docs/sdks/task/README.md#remove_task_task) - Remove a task
* [update_genai_task](docs/sdks/task/README.md#update_genai_task) - Update a task
* [update_task_comment](docs/sdks/task/README.md#update_task_comment) - Update a comment
* [update_task_project](docs/sdks/task/README.md#update_task_project) - Update a project
* [update_task_task](docs/sdks/task/README.md#update_task_task) - Update a task

### [Taxonomy](docs/sdks/taxonomy/README.md)

* [create_hris_taxonomy](docs/sdks/taxonomy/README.md#create_hris_taxonomy) - Create a taxonomy
* [get_hris_taxonomy](docs/sdks/taxonomy/README.md#get_hris_taxonomy) - Retrieve a taxonomy
* [list_crm_taxonomies](docs/sdks/taxonomy/README.md#list_crm_taxonomies) - List all taxonomies
* [list_hris_taxonomies](docs/sdks/taxonomy/README.md#list_hris_taxonomies) - List all taxonomies
* [patch_hris_taxonomy](docs/sdks/taxonomy/README.md#patch_hris_taxonomy) - Update a taxonomy
* [remove_hris_taxonomy](docs/sdks/taxonomy/README.md#remove_hris_taxonomy) - Remove a taxonomy
* [update_hris_taxonomy](docs/sdks/taxonomy/README.md#update_hris_taxonomy) - Update a taxonomy

### [Taxrate](docs/sdks/taxrate/README.md)

* [create_accounting_taxrate](docs/sdks/taxrate/README.md#create_accounting_taxrate) - Create a taxrate
* [get_accounting_taxrate](docs/sdks/taxrate/README.md#get_accounting_taxrate) - Retrieve a taxrate
* [list_accounting_taxrates](docs/sdks/taxrate/README.md#list_accounting_taxrates) - List all taxrates
* [patch_accounting_taxrate](docs/sdks/taxrate/README.md#patch_accounting_taxrate) - Update a taxrate
* [remove_accounting_taxrate](docs/sdks/taxrate/README.md#remove_accounting_taxrate) - Remove a taxrate
* [update_accounting_taxrate](docs/sdks/taxrate/README.md#update_accounting_taxrate) - Update a taxrate

### [Taxwithholding](docs/sdks/taxwithholding/README.md)

* [create_hris_taxwithholding](docs/sdks/taxwithholding/README.md#create_hris_taxwithholding) - Create a taxwithholding
* [get_hris_taxwithholding](docs/sdks/taxwithholding/README.md#get_hris_taxwithholding) - Retrieve a taxwithholding
* [list_hris_taxwithholdings](docs/sdks/taxwithholding/README.md#list_hris_taxwithholdings) - List all taxwithholdings
* [patch_hris_taxwithholding](docs/sdks/taxwithholding/README.md#patch_hris_taxwithholding) - Update a taxwithholding
* [remove_hris_taxwithholding](docs/sdks/taxwithholding/README.md#remove_hris_taxwithholding) - Remove a taxwithholding
* [update_hris_taxwithholding](docs/sdks/taxwithholding/README.md#update_hris_taxwithholding) - Update a taxwithholding

### [Template](docs/sdks/template/README.md)

* [create_compute_template](docs/sdks/template/README.md#create_compute_template) - Create a template
* [get_compute_template](docs/sdks/template/README.md#get_compute_template) - Retrieve a template
* [get_printing_template](docs/sdks/template/README.md#get_printing_template) - Retrieve a template
* [get_signing_template](docs/sdks/template/README.md#get_signing_template) - Retrieve a template
* [list_compute_templates](docs/sdks/template/README.md#list_compute_templates) - List all templates
* [list_printing_templates](docs/sdks/template/README.md#list_printing_templates) - List all templates
* [list_signing_templates](docs/sdks/template/README.md#list_signing_templates) - List all templates
* [patch_compute_template](docs/sdks/template/README.md#patch_compute_template) - Update a template
* [remove_compute_template](docs/sdks/template/README.md#remove_compute_template) - Remove a template
* [update_compute_template](docs/sdks/template/README.md#update_compute_template) - Update a template

### [Ticket](docs/sdks/ticket/README.md)

* [create_ticketing_ticket](docs/sdks/ticket/README.md#create_ticketing_ticket) - Create a ticket
* [get_ticketing_ticket](docs/sdks/ticket/README.md#get_ticketing_ticket) - Retrieve a ticket
* [list_ticketing_tickets](docs/sdks/ticket/README.md#list_ticketing_tickets) - List all tickets
* [patch_ticketing_ticket](docs/sdks/ticket/README.md#patch_ticketing_ticket) - Update a ticket
* [remove_ticketing_ticket](docs/sdks/ticket/README.md#remove_ticketing_ticket) - Remove a ticket
* [update_ticketing_ticket](docs/sdks/ticket/README.md#update_ticketing_ticket) - Update a ticket

### [Ticketing](docs/sdks/ticketing/README.md)

* [create_ticketing_category](docs/sdks/ticketing/README.md#create_ticketing_category) - Create a category
* [create_ticketing_customer](docs/sdks/ticketing/README.md#create_ticketing_customer) - Create a customer
* [create_ticketing_note](docs/sdks/ticketing/README.md#create_ticketing_note) - Create a note
* [create_ticketing_ticket](docs/sdks/ticketing/README.md#create_ticketing_ticket) - Create a ticket
* [get_ticketing_category](docs/sdks/ticketing/README.md#get_ticketing_category) - Retrieve a category
* [get_ticketing_customer](docs/sdks/ticketing/README.md#get_ticketing_customer) - Retrieve a customer
* [get_ticketing_note](docs/sdks/ticketing/README.md#get_ticketing_note) - Retrieve a note
* [get_ticketing_ticket](docs/sdks/ticketing/README.md#get_ticketing_ticket) - Retrieve a ticket
* [list_ticketing_categories](docs/sdks/ticketing/README.md#list_ticketing_categories) - List all categories
* [list_ticketing_customers](docs/sdks/ticketing/README.md#list_ticketing_customers) - List all customers
* [list_ticketing_notes](docs/sdks/ticketing/README.md#list_ticketing_notes) - List all notes
* [list_ticketing_tickets](docs/sdks/ticketing/README.md#list_ticketing_tickets) - List all tickets
* [patch_ticketing_category](docs/sdks/ticketing/README.md#patch_ticketing_category) - Update a category
* [patch_ticketing_customer](docs/sdks/ticketing/README.md#patch_ticketing_customer) - Update a customer
* [patch_ticketing_note](docs/sdks/ticketing/README.md#patch_ticketing_note) - Update a note
* [patch_ticketing_ticket](docs/sdks/ticketing/README.md#patch_ticketing_ticket) - Update a ticket
* [remove_ticketing_category](docs/sdks/ticketing/README.md#remove_ticketing_category) - Remove a category
* [remove_ticketing_customer](docs/sdks/ticketing/README.md#remove_ticketing_customer) - Remove a customer
* [remove_ticketing_note](docs/sdks/ticketing/README.md#remove_ticketing_note) - Remove a note
* [remove_ticketing_ticket](docs/sdks/ticketing/README.md#remove_ticketing_ticket) - Remove a ticket
* [update_ticketing_category](docs/sdks/ticketing/README.md#update_ticketing_category) - Update a category
* [update_ticketing_customer](docs/sdks/ticketing/README.md#update_ticketing_customer) - Update a customer
* [update_ticketing_note](docs/sdks/ticketing/README.md#update_ticketing_note) - Update a note
* [update_ticketing_ticket](docs/sdks/ticketing/README.md#update_ticketing_ticket) - Update a ticket

### [Timeentry](docs/sdks/timeentry/README.md)

* [create_legal_timeentry](docs/sdks/timeentry/README.md#create_legal_timeentry) - Create a timeentry
* [get_legal_timeentry](docs/sdks/timeentry/README.md#get_legal_timeentry) - Retrieve a timeentry
* [list_legal_timeentries](docs/sdks/timeentry/README.md#list_legal_timeentries) - List all timeentries
* [patch_legal_timeentry](docs/sdks/timeentry/README.md#patch_legal_timeentry) - Update a timeentry
* [remove_legal_timeentry](docs/sdks/timeentry/README.md#remove_legal_timeentry) - Remove a timeentry
* [update_legal_timeentry](docs/sdks/timeentry/README.md#update_legal_timeentry) - Update a timeentry

### [Timeoff](docs/sdks/timeoff/README.md)

* [create_hris_timeoff](docs/sdks/timeoff/README.md#create_hris_timeoff) - Create a timeoff
* [get_hris_timeoff](docs/sdks/timeoff/README.md#get_hris_timeoff) - Retrieve a timeoff
* [list_hris_timeoffs](docs/sdks/timeoff/README.md#list_hris_timeoffs) - List all timeoffs
* [patch_hris_timeoff](docs/sdks/timeoff/README.md#patch_hris_timeoff) - Update a timeoff
* [remove_hris_timeoff](docs/sdks/timeoff/README.md#remove_hris_timeoff) - Remove a timeoff
* [update_hris_timeoff](docs/sdks/timeoff/README.md#update_hris_timeoff) - Update a timeoff

### [Timeshift](docs/sdks/timeshift/README.md)

* [create_hris_timeshift](docs/sdks/timeshift/README.md#create_hris_timeshift) - Create a timeshift
* [get_hris_timeshift](docs/sdks/timeshift/README.md#get_hris_timeshift) - Retrieve a timeshift
* [list_hris_timeshifts](docs/sdks/timeshift/README.md#list_hris_timeshifts) - List all timeshifts
* [patch_hris_timeshift](docs/sdks/timeshift/README.md#patch_hris_timeshift) - Update a timeshift
* [remove_hris_timeshift](docs/sdks/timeshift/README.md#remove_hris_timeshift) - Remove a timeshift
* [update_hris_timeshift](docs/sdks/timeshift/README.md#update_hris_timeshift) - Update a timeshift

### [Tracking](docs/sdks/tracking/README.md)

* [get_shipping_tracking](docs/sdks/tracking/README.md#get_shipping_tracking) - Retrieve a tracking
* [list_shipping_trackings](docs/sdks/tracking/README.md#list_shipping_trackings) - List all trackings

### [Transaction](docs/sdks/transaction/README.md)

* [create_accounting_transaction](docs/sdks/transaction/README.md#create_accounting_transaction) - Create a transaction
* [get_accounting_transaction](docs/sdks/transaction/README.md#get_accounting_transaction) - Retrieve a transaction
* [list_accounting_transactions](docs/sdks/transaction/README.md#list_accounting_transactions) - List all transactions
* [patch_accounting_transaction](docs/sdks/transaction/README.md#patch_accounting_transaction) - Update a transaction
* [remove_accounting_transaction](docs/sdks/transaction/README.md#remove_accounting_transaction) - Remove a transaction
* [update_accounting_transaction](docs/sdks/transaction/README.md#update_accounting_transaction) - Update a transaction

### [Trialbalance](docs/sdks/trialbalance/README.md)

* [get_accounting_trialbalance](docs/sdks/trialbalance/README.md#get_accounting_trialbalance) - Retrieve a trialbalance
* [list_accounting_trialbalances](docs/sdks/trialbalance/README.md#list_accounting_trialbalances) - List all trialbalances

### [Uc](docs/sdks/uc/README.md)

* [create_uc_call](docs/sdks/uc/README.md#create_uc_call) - Create a call
* [create_uc_comment](docs/sdks/uc/README.md#create_uc_comment) - Create a comment
* [create_uc_contact](docs/sdks/uc/README.md#create_uc_contact) - Create a contact
* [create_uc_fax](docs/sdks/uc/README.md#create_uc_fax) - Create a fax
* [create_uc_recording](docs/sdks/uc/README.md#create_uc_recording) - Create a recording
* [get_uc_call](docs/sdks/uc/README.md#get_uc_call) - Retrieve a call
* [get_uc_comment](docs/sdks/uc/README.md#get_uc_comment) - Retrieve a comment
* [get_uc_contact](docs/sdks/uc/README.md#get_uc_contact) - Retrieve a contact
* [get_uc_fax](docs/sdks/uc/README.md#get_uc_fax) - Retrieve a fax
* [get_uc_recording](docs/sdks/uc/README.md#get_uc_recording) - Retrieve a recording
* [get_uc_scorecard](docs/sdks/uc/README.md#get_uc_scorecard) - Retrieve a scorecard
* [get_uc_scorecardtemplate](docs/sdks/uc/README.md#get_uc_scorecardtemplate) - Retrieve a scorecardtemplate
* [list_uc_calls](docs/sdks/uc/README.md#list_uc_calls) - List all calls
* [list_uc_comments](docs/sdks/uc/README.md#list_uc_comments) - List all comments
* [list_uc_contacts](docs/sdks/uc/README.md#list_uc_contacts) - List all contacts
* [list_uc_faxes](docs/sdks/uc/README.md#list_uc_faxes) - List all faxes
* [list_uc_recordings](docs/sdks/uc/README.md#list_uc_recordings) - List all recordings
* [list_uc_scorecards](docs/sdks/uc/README.md#list_uc_scorecards) - List all scorecards
* [list_uc_scorecardtemplates](docs/sdks/uc/README.md#list_uc_scorecardtemplates) - List all scorecardtemplates
* [patch_uc_call](docs/sdks/uc/README.md#patch_uc_call) - Update a call
* [patch_uc_comment](docs/sdks/uc/README.md#patch_uc_comment) - Update a comment
* [patch_uc_contact](docs/sdks/uc/README.md#patch_uc_contact) - Update a contact
* [patch_uc_recording](docs/sdks/uc/README.md#patch_uc_recording) - Update a recording
* [remove_uc_comment](docs/sdks/uc/README.md#remove_uc_comment) - Remove a comment
* [remove_uc_contact](docs/sdks/uc/README.md#remove_uc_contact) - Remove a contact
* [remove_uc_fax](docs/sdks/uc/README.md#remove_uc_fax) - Remove a fax
* [remove_uc_recording](docs/sdks/uc/README.md#remove_uc_recording) - Remove a recording
* [update_uc_call](docs/sdks/uc/README.md#update_uc_call) - Update a call
* [update_uc_comment](docs/sdks/uc/README.md#update_uc_comment) - Update a comment
* [update_uc_contact](docs/sdks/uc/README.md#update_uc_contact) - Update a contact
* [update_uc_recording](docs/sdks/uc/README.md#update_uc_recording) - Update a recording

### [Unified](docs/sdks/unified/README.md)

* [create_unified_connection](docs/sdks/unified/README.md#create_unified_connection) - Create connection
* [create_unified_connection_reauth](docs/sdks/unified/README.md#create_unified_connection_reauth) - Create a re-authorization token for a connection
* [create_unified_environment](docs/sdks/unified/README.md#create_unified_environment) - Create new environments
* [create_unified_fieldmapping](docs/sdks/unified/README.md#create_unified_fieldmapping) - Create field mappings for an integration and object
* [create_unified_secretsmanager](docs/sdks/unified/README.md#create_unified_secretsmanager) - Create secrets manager
* [create_unified_webhook](docs/sdks/unified/README.md#create_unified_webhook) - Create webhook subscription
* [create_unified_workspaceintegration](docs/sdks/unified/README.md#create_unified_workspaceintegration) - Create workspace integration
* [get_unified_apicall](docs/sdks/unified/README.md#get_unified_apicall) - Retrieve specific API Call by its ID
* [get_unified_connection](docs/sdks/unified/README.md#get_unified_connection) - Retrieve connection
* [get_unified_fieldmapping](docs/sdks/unified/README.md#get_unified_fieldmapping) - Retrieve field mappings
* [get_unified_integration_auth](docs/sdks/unified/README.md#get_unified_integration_auth) - Authorize or re-authorize a connection
* [get_unified_issue](docs/sdks/unified/README.md#get_unified_issue) - Retrieve support issue
* [get_unified_person](docs/sdks/unified/README.md#get_unified_person) - Retrieve a person by ID
* [get_unified_secretsmanager](docs/sdks/unified/README.md#get_unified_secretsmanager) - Retrieve secrets manager
* [get_unified_webhook](docs/sdks/unified/README.md#get_unified_webhook) - Retrieve webhook by its ID
* [get_unified_workspaceintegration](docs/sdks/unified/README.md#get_unified_workspaceintegration) - Retrieve workspace integration
* [list_unified_apicalls](docs/sdks/unified/README.md#list_unified_apicalls) - Returns API Calls
* [list_unified_apicallusages](docs/sdks/unified/README.md#list_unified_apicallusages) - Returns API call usage
* [list_unified_connections](docs/sdks/unified/README.md#list_unified_connections) - List all connections
* [list_unified_environments](docs/sdks/unified/README.md#list_unified_environments) - Returns all environments
* [list_unified_fieldmappings](docs/sdks/unified/README.md#list_unified_fieldmappings) - List field mappings
* [list_unified_integration_workspaces](docs/sdks/unified/README.md#list_unified_integration_workspaces) - Returns all activated integrations in a workspace
* [list_unified_integrations](docs/sdks/unified/README.md#list_unified_integrations) - Returns all integrations
* [list_unified_issues](docs/sdks/unified/README.md#list_unified_issues) - List support issues
* [list_unified_notifications](docs/sdks/unified/README.md#list_unified_notifications) - List event notifications
* [list_unified_people](docs/sdks/unified/README.md#list_unified_people) - Search for persons by email addresses
* [list_unified_secretsmanager_instructions](docs/sdks/unified/README.md#list_unified_secretsmanager_instructions) - List secrets manager setup instructions
* [list_unified_secretsmanager_secrets](docs/sdks/unified/README.md#list_unified_secretsmanager_secrets) - List secrets in a secrets manager
* [list_unified_secretsmanagers](docs/sdks/unified/README.md#list_unified_secretsmanagers) - List secrets managers
* [list_unified_webhooks](docs/sdks/unified/README.md#list_unified_webhooks) - Returns all registered webhooks
* [list_unified_workspaceintegrations](docs/sdks/unified/README.md#list_unified_workspaceintegrations) - List workspace integrations
* [patch_unified_connection](docs/sdks/unified/README.md#patch_unified_connection) - Update connection
* [patch_unified_fieldmapping](docs/sdks/unified/README.md#patch_unified_fieldmapping) - Update field mappings
* [patch_unified_secretsmanager](docs/sdks/unified/README.md#patch_unified_secretsmanager) - Update secrets manager
* [patch_unified_webhook](docs/sdks/unified/README.md#patch_unified_webhook) - Update webhook subscription
* [patch_unified_webhook_resume](docs/sdks/unified/README.md#patch_unified_webhook_resume) - Resume an unhealthy webhook subscription
* [patch_unified_webhook_trigger](docs/sdks/unified/README.md#patch_unified_webhook_trigger) - Trigger webhook
* [patch_unified_workspaceintegration](docs/sdks/unified/README.md#patch_unified_workspaceintegration) - Update workspace integration
* [remove_unified_connection](docs/sdks/unified/README.md#remove_unified_connection) - Remove connection
* [remove_unified_environment](docs/sdks/unified/README.md#remove_unified_environment) - Remove an environment
* [remove_unified_fieldmapping](docs/sdks/unified/README.md#remove_unified_fieldmapping) - Remove field mappings
* [remove_unified_person](docs/sdks/unified/README.md#remove_unified_person) - Erase email addresses from the unified persons
* [remove_unified_secretsmanager](docs/sdks/unified/README.md#remove_unified_secretsmanager) - Remove secrets manager
* [remove_unified_webhook](docs/sdks/unified/README.md#remove_unified_webhook) - Remove webhook subscription
* [remove_unified_workspaceintegration](docs/sdks/unified/README.md#remove_unified_workspaceintegration) - Remove workspace integration
* [update_unified_connection](docs/sdks/unified/README.md#update_unified_connection) - Update connection
* [update_unified_fieldmapping](docs/sdks/unified/README.md#update_unified_fieldmapping) - Update field mappings
* [update_unified_secretsmanager](docs/sdks/unified/README.md#update_unified_secretsmanager) - Update secrets manager
* [update_unified_webhook](docs/sdks/unified/README.md#update_unified_webhook) - Update webhook subscription
* [update_unified_webhook_resume](docs/sdks/unified/README.md#update_unified_webhook_resume) - Resume an unhealthy webhook subscription
* [update_unified_webhook_trigger](docs/sdks/unified/README.md#update_unified_webhook_trigger) - Trigger webhook
* [update_unified_workspaceintegration](docs/sdks/unified/README.md#update_unified_workspaceintegration) - Update workspace integration

### [Unit](docs/sdks/unit/README.md)

* [create_property_unit](docs/sdks/unit/README.md#create_property_unit) - Create an unit
* [get_property_unit](docs/sdks/unit/README.md#get_property_unit) - Retrieve an unit
* [list_property_units](docs/sdks/unit/README.md#list_property_units) - List all units
* [patch_property_unit](docs/sdks/unit/README.md#patch_property_unit) - Update an unit
* [remove_property_unit](docs/sdks/unit/README.md#remove_property_unit) - Remove an unit
* [update_property_unit](docs/sdks/unit/README.md#update_property_unit) - Update an unit

### [Unittype](docs/sdks/unittype/README.md)

* [get_property_unittype](docs/sdks/unittype/README.md#get_property_unittype) - Retrieve an unittype
* [list_property_unittypes](docs/sdks/unittype/README.md#list_property_unittypes) - List all unittypes

### [Usage](docs/sdks/usage/README.md)

* [list_compute_usages](docs/sdks/usage/README.md#list_compute_usages) - List all usages

### [User](docs/sdks/user/README.md)

* [create_scim_users](docs/sdks/user/README.md#create_scim_users) - Create user
* [get_scim_users](docs/sdks/user/README.md#get_scim_users) - Get user
* [list_scim_users](docs/sdks/user/README.md#list_scim_users) - List users
* [patch_scim_users](docs/sdks/user/README.md#patch_scim_users) - Update user
* [remove_scim_users](docs/sdks/user/README.md#remove_scim_users) - Delete user
* [update_scim_users](docs/sdks/user/README.md#update_scim_users) - Update user

### [Vehicle](docs/sdks/vehicle/README.md)

* [create_dms_vehicle](docs/sdks/vehicle/README.md#create_dms_vehicle) - Create a vehicle
* [get_dms_vehicle](docs/sdks/vehicle/README.md#get_dms_vehicle) - Retrieve a vehicle
* [list_dms_vehicles](docs/sdks/vehicle/README.md#list_dms_vehicles) - List all vehicles
* [patch_dms_vehicle](docs/sdks/vehicle/README.md#patch_dms_vehicle) - Update a vehicle
* [update_dms_vehicle](docs/sdks/vehicle/README.md#update_dms_vehicle) - Update a vehicle

### [Vehiclesale](docs/sdks/vehiclesale/README.md)

* [create_dms_vehiclesale](docs/sdks/vehiclesale/README.md#create_dms_vehiclesale) - Create a vehiclesale
* [get_dms_vehiclesale](docs/sdks/vehiclesale/README.md#get_dms_vehiclesale) - Retrieve a vehiclesale
* [list_dms_vehiclesales](docs/sdks/vehiclesale/README.md#list_dms_vehiclesales) - List all vehiclesales
* [patch_dms_vehiclesale](docs/sdks/vehiclesale/README.md#patch_dms_vehiclesale) - Update a vehiclesale
* [update_dms_vehiclesale](docs/sdks/vehiclesale/README.md#update_dms_vehiclesale) - Update a vehiclesale

### [Vendorcredit](docs/sdks/vendorcredit/README.md)

* [create_accounting_vendorcredit](docs/sdks/vendorcredit/README.md#create_accounting_vendorcredit) - Create a vendorcredit
* [get_accounting_vendorcredit](docs/sdks/vendorcredit/README.md#get_accounting_vendorcredit) - Retrieve a vendorcredit
* [list_accounting_vendorcredits](docs/sdks/vendorcredit/README.md#list_accounting_vendorcredits) - List all vendorcredits
* [patch_accounting_vendorcredit](docs/sdks/vendorcredit/README.md#patch_accounting_vendorcredit) - Update a vendorcredit
* [remove_accounting_vendorcredit](docs/sdks/vendorcredit/README.md#remove_accounting_vendorcredit) - Remove a vendorcredit
* [update_accounting_vendorcredit](docs/sdks/vendorcredit/README.md#update_accounting_vendorcredit) - Update a vendorcredit

### [Verification](docs/sdks/verification/README.md)

* [create_verification_request](docs/sdks/verification/README.md#create_verification_request) - Create a request
* [get_verification_package](docs/sdks/verification/README.md#get_verification_package) - Retrieve a package
* [get_verification_request](docs/sdks/verification/README.md#get_verification_request) - Retrieve a request
* [list_verification_packages](docs/sdks/verification/README.md#list_verification_packages) - List all packages
* [list_verification_requests](docs/sdks/verification/README.md#list_verification_requests) - List all requests
* [patch_verification_request](docs/sdks/verification/README.md#patch_verification_request) - Update a request
* [remove_verification_request](docs/sdks/verification/README.md#remove_verification_request) - Remove a request
* [update_verification_request](docs/sdks/verification/README.md#update_verification_request) - Update a request

### [Visitor](docs/sdks/visitor/README.md)

* [create_analytics_visitor](docs/sdks/visitor/README.md#create_analytics_visitor) - Create a visitor
* [get_analytics_visitor](docs/sdks/visitor/README.md#get_analytics_visitor) - Retrieve a visitor
* [list_analytics_visitors](docs/sdks/visitor/README.md#list_analytics_visitors) - List all visitors
* [patch_analytics_visitor](docs/sdks/visitor/README.md#patch_analytics_visitor) - Update a visitor
* [remove_analytics_visitor](docs/sdks/visitor/README.md#remove_analytics_visitor) - Remove a visitor
* [update_analytics_visitor](docs/sdks/visitor/README.md#update_analytics_visitor) - Update a visitor

### [Volume](docs/sdks/volume/README.md)

* [create_compute_volume](docs/sdks/volume/README.md#create_compute_volume) - Create a volume
* [get_compute_volume](docs/sdks/volume/README.md#get_compute_volume) - Retrieve a volume
* [list_compute_volumes](docs/sdks/volume/README.md#list_compute_volumes) - List all volumes
* [patch_compute_volume](docs/sdks/volume/README.md#patch_compute_volume) - Update a volume
* [remove_compute_volume](docs/sdks/volume/README.md#remove_compute_volume) - Remove a volume
* [update_compute_volume](docs/sdks/volume/README.md#update_compute_volume) - Update a volume

### [Webhook](docs/sdks/webhook/README.md)

* [create_unified_webhook](docs/sdks/webhook/README.md#create_unified_webhook) - Create webhook subscription
* [get_unified_webhook](docs/sdks/webhook/README.md#get_unified_webhook) - Retrieve webhook by its ID
* [list_unified_webhooks](docs/sdks/webhook/README.md#list_unified_webhooks) - Returns all registered webhooks
* [patch_unified_webhook](docs/sdks/webhook/README.md#patch_unified_webhook) - Update webhook subscription
* [patch_unified_webhook_resume](docs/sdks/webhook/README.md#patch_unified_webhook_resume) - Resume an unhealthy webhook subscription
* [patch_unified_webhook_trigger](docs/sdks/webhook/README.md#patch_unified_webhook_trigger) - Trigger webhook
* [remove_unified_webhook](docs/sdks/webhook/README.md#remove_unified_webhook) - Remove webhook subscription
* [update_unified_webhook](docs/sdks/webhook/README.md#update_unified_webhook) - Update webhook subscription
* [update_unified_webhook_resume](docs/sdks/webhook/README.md#update_unified_webhook_resume) - Resume an unhealthy webhook subscription
* [update_unified_webhook_trigger](docs/sdks/webhook/README.md#update_unified_webhook_trigger) - Trigger webhook

### [Webinar](docs/sdks/webinar/README.md)

* [create_calendar_webinar](docs/sdks/webinar/README.md#create_calendar_webinar) - Create a webinar
* [get_calendar_webinar](docs/sdks/webinar/README.md#get_calendar_webinar) - Retrieve a webinar
* [list_calendar_webinars](docs/sdks/webinar/README.md#list_calendar_webinars) - List all webinars
* [patch_calendar_webinar](docs/sdks/webinar/README.md#patch_calendar_webinar) - Update a webinar
* [remove_calendar_webinar](docs/sdks/webinar/README.md#remove_calendar_webinar) - Remove a webinar
* [update_calendar_webinar](docs/sdks/webinar/README.md#update_calendar_webinar) - Update a webinar

### [Workorder](docs/sdks/workorder/README.md)

* [create_property_workorder](docs/sdks/workorder/README.md#create_property_workorder) - Create a workorder
* [get_property_workorder](docs/sdks/workorder/README.md#get_property_workorder) - Retrieve a workorder
* [list_property_workorders](docs/sdks/workorder/README.md#list_property_workorders) - List all workorders
* [patch_property_workorder](docs/sdks/workorder/README.md#patch_property_workorder) - Update a workorder
* [remove_property_workorder](docs/sdks/workorder/README.md#remove_property_workorder) - Remove a workorder
* [update_property_workorder](docs/sdks/workorder/README.md#update_property_workorder) - Update a workorder

### [Workspaceintegration](docs/sdks/workspaceintegration/README.md)

* [create_unified_workspaceintegration](docs/sdks/workspaceintegration/README.md#create_unified_workspaceintegration) - Create workspace integration
* [get_unified_workspaceintegration](docs/sdks/workspaceintegration/README.md#get_unified_workspaceintegration) - Retrieve workspace integration
* [list_unified_workspaceintegrations](docs/sdks/workspaceintegration/README.md#list_unified_workspaceintegrations) - List workspace integrations
* [patch_unified_workspaceintegration](docs/sdks/workspaceintegration/README.md#patch_unified_workspaceintegration) - Update workspace integration
* [remove_unified_workspaceintegration](docs/sdks/workspaceintegration/README.md#remove_unified_workspaceintegration) - Remove workspace integration
* [update_unified_workspaceintegration](docs/sdks/workspaceintegration/README.md#update_unified_workspaceintegration) - Update workspace integration

</details>
<!-- End Available Resources and Operations [operations] -->







<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept file objects as part of a request body or multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> For endpoints that handle file uploads bytes arrays can also be used. However, using streams is recommended for large files.
>

```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.passthrough.create_passthrough_raw(request={
        "connection_id": "<id>",
        "path": "/var/log",
    })

    assert res.default_application_json_any is not None

    # Handle response
    print(res.default_application_json_any)

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import BackoffStrategy, RetryConfig, parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    },
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import BackoffStrategy, RetryConfig, parse_datetime


with UnifiedTo(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    })

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`UnifiedToError`](./src/unified_python_sdk/models/errors/unifiedtoerror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                            |
| ------------------ | ---------------- | ------------------------------------------------------ |
| `err.message`      | `str`            | Error message                                          |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                     |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                  |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned. |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                      |

### Example
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import errors, shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:
    res = None
    try:

        res = unified_to.accounting.create_accounting_account(request={
            "accounting_account": {
                "balance": 12092.0,
                "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
                "currency": "CAD",
                "customer_defined_code": "6170",
                "description": "Comedo vilitas harum cupiditate animus quo iste.",
                "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
                "is_payable": False,
                "metadata": [],
                "name": "Savings Account",
                "status": shared.Status.ARCHIVED,
                "taxonomy": [
                    {
                        "original_type": "peccatus",
                        "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                        "value": "vesper",
                    },
                ],
                "type": shared.Type.ACCOUNTS_RECEIVABLE,
                "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
            },
            "connection_id": "<id>",
        })

        assert res.accounting_account is not None

        # Handle response
        print(res.accounting_account)


    except errors.UnifiedToError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

```

### Error Classes
**Primary error:**
* [`UnifiedToError`](./src/unified_python_sdk/models/errors/unifiedtoerror.py): The base class for HTTP error responses.

<details><summary>Less common errors (5)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`UnifiedToError`](./src/unified_python_sdk/models/errors/unifiedtoerror.py)**:
* [`ResponseValidationError`](./src/unified_python_sdk/models/errors/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>
<!-- End Error Handling [errors] -->



<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `server_idx: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                      | Description                |
| --- | --------------------------- | -------------------------- |
| 0   | `https://api.unified.to`    | North American data region |
| 1   | `https://api-eu.unified.to` | European data region       |
| 2   | `https://api-au.unified.to` | Australian data region     |

#### Example

```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    server_idx=0,
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    })

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    server_url="https://api-au.unified.to",
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    })

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)

```
<!-- End Server Selection [server] -->



<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from unified_python_sdk import UnifiedTo
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = UnifiedTo(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = UnifiedTo(async_client=CustomClient(httpx.AsyncClient()))
```
### httpx2 (Pydantic's httpx fork)

[httpx2](https://httpx2.pydantic.dev/) is Pydantic's maintained fork of `httpx`. To run this SDK on httpx2, call `alias_httpx()` at your program's entry point, before importing the SDK, so every `import httpx` — including the ones inside the SDK — resolves to `httpx2`:
```python
import httpx2

httpx2.alias_httpx()

from unified_python_sdk import UnifiedTo

s = UnifiedTo()
```

An SDK can also be generated against httpx2 directly, so it depends on the fork instead of `httpx`, by setting `python.httpClientLibrary: httpx2` in `gen.yaml`.
<!-- End Custom HTTP Client [http-client] -->



<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name  | Type   | Scheme  |
| ----- | ------ | ------- |
| `jwt` | apiKey | API key |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. For example:
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.accounting.create_accounting_account(request={
        "accounting_account": {
            "balance": 12092.0,
            "created_at": parse_datetime("2022-07-03T17:57:07.391Z"),
            "currency": "CAD",
            "customer_defined_code": "6170",
            "description": "Comedo vilitas harum cupiditate animus quo iste.",
            "id": "9e54d191-652e-4a95-9463-c6c6e23cf30d",
            "is_payable": False,
            "metadata": [],
            "name": "Savings Account",
            "status": shared.Status.ARCHIVED,
            "taxonomy": [
                {
                    "original_type": "peccatus",
                    "type": shared.AccountingAccountTaxonomyType.SUBGROUP,
                    "value": "vesper",
                },
            ],
            "type": shared.Type.ACCOUNTS_RECEIVABLE,
            "updated_at": parse_datetime("2023-08-23T15:36:13.964Z"),
        },
        "connection_id": "<id>",
    })

    assert res.accounting_account is not None

    # Handle response
    print(res.accounting_account)

```
<!-- End Authentication [security] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `UnifiedTo` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
def main():

    with UnifiedTo(
        security=shared.Security(
            jwt="<YOUR_API_KEY_HERE>",
        ),
    ) as unified_to:
        # Rest of application here...
        pass


# Or when using async:
async def amain():

    async with UnifiedTo(
        security=shared.Security(
            jwt="<YOUR_API_KEY_HERE>",
        ),
    ) as unified_to:
        # Rest of application here...
        pass
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from unified_python_sdk import UnifiedTo
import logging

logging.basicConfig(level=logging.DEBUG)
s = UnifiedTo(debug_logger=logging.getLogger("unified_python_sdk"))
```
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->


### Contributions

While we value open-source contributions to this SDK, this library is generated programmatically.
Feel free to open a PR or a Github issue as a proof of concept and we'll do our best to include it in a future release!

### SDK Created by [Speakeasy](https://docs.speakeasyapi.dev/docs/using-speakeasy/client-sdks)
