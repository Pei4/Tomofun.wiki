# Introduction
## Stakeholders
1. Managers
    - CFO: Ken
    - Finance, ERP project manager: Eric
    - Business Process: Tina
    - Operation: Dennis
2. Staffs
    - Finance: Mia
    - Business Process: Justin
    - Operation: Liane, Wendy, Serena
    - IT: Roy (Use Python)
## Background
- Manufacture: OEM but have their own factory
- Channel: Amazon 45%, Shopify 10% (Peak season: Dec.)
- Branch (Different tenants) **→ The users are all in Taiwan for now**
    - TW
        - Marketplace: SG, AU (Intra)
    - US
        - Marketplace: US, CA, MX (Inter)
    - JP
        - Marketplace: JP (Inter)
    - EU
        - Marketplace: BE, DE, ES, EU, FR, IT, NL, SE, UK (Inter)

# Environment and References
- Site url
    - Sandbox (UAT): http://44.238.146.140/Sandbox
    - PRD: http://44.238.146.140/PRD
- [OneDrive](https://onedrive.live.com/?authkey=%21AKVWjiSSCrwFx8U&id=E3DEBC277FF44117%2166409&cid=E3DEBC277FF44117)
- Remote Desktop
    - URL: 44.238.146.140
    - ID: Administrator
    - Password: KEM*..6EFPs(.i&Z7WzjhnKoLNZrhFuJ
- Documentation
    - [Process Flow](https://onedrive.live.com/view.aspx?resid=E3DEBC277FF44117!95047)
    - [Training & Practice SOP](https://1drv.ms/f/s!AhdB9H8nvN7jhL0Pxfx0jHkB67D7rg?e=6vEzHC)

# History
## Important Change in 2023R1
- Activate "Disable Automatic Tax Calculation" for Order Type "FA" and "SP"
  - Be aware
    - Tax Calculation Mode in **Customer**, **Customer Location** and **Taxes** need to be "Tax Setting" or "Exclusive"
    - For those Marketplaces whose tax should be calculated automatically by the system, the "Tax Calculation" in **Marketplace Preference - Amazon / Shopify** should be checked
      - The customization will uncheck the "Disable Automatic Tax Calculation" in Finance tab for those specific orders

# Customizations
## 1. EC Transactions & Payments `(Dev by Wayne)` 
### Preference
- Marketplace Preference - Amazon / Shopify
  - Different customers as different marketplaces
  - Tax calculation: only AU & SG need to calculate tax for now (other marketplaces get tax amount from Amazon / Shopify)
  - Time zone: used to fix Amazon datetime (Amazon only provides GMT+0)
  - ~~Payment report format: used to fix EU format~~ `not used now`
### Process
- Roy calls Amazon / Shopify API (JSON) into **Amazon / Shopify API Interface** per 5 min
- Automation Schedule translate JSON into table in **Amazon / Shopify Transactions**
  - [Translation Spec](https://1drv.ms/x/s!AhdB9H8nvN7jhpMdhlkuydLqJOqQ5Q?e=ThoZri)
- Automation Schedule process table into SO and Invoice
  - Process Amazon Order [Spec](https://1drv.ms/w/s!AhdB9H8nvN7jhot78hBqW1mIf27jpQ?e=MYtYSy) (Order type = FA)
    - `Order status = Pending`: Create empty SO with header only
    - `Order status = Shipped`: Add SO lines and prepare invoice
  - Process Shopify Order [Spec](https://1drv.ms/w/s!AhdB9H8nvN7jhot62Tu9tJJiy5caIw?e=PZcsw8) (Order type = SP)
    - `Financial status = paid`: Create SO with header and lines
    - `Fulfillment status = fulfilled`: Prepare invoice
- Eric manually uploads Payment into **Amazon / Shopify Payment Upload** → Posted to clearing accounts
  - Process Amazon Payment [Spec](https://1drv.ms/w/s!AhdB9H8nvN7jhpJQ9h4UAiWxF3N6aA?e=9gLJes)
  - Process Shopify Payment [Spec](https://1drv.ms/w/s!AhdB9H8nvN7jhop5MaOmAI1S0UbbGw?e=Urkpcw) (Include ShopifyPay, AmazonPay, PayPal, JP-NP, JP-Docomo)  
## 2. MRP & Inter / Intra Transaction
→ No manufacture module, all customization
### Preference
- Set "Purchase lead time" in Vendors / Stock Items
### Process
- (Inter) Dennis creates PO based on MRP's prediction, and clicks "Create IC SO" to automatically create SO in TW tenant  
  (Intra) Dennis directly create TR SO in TW tenant based on MRP's prediction
## 3. Inventory Reconciliation `(Dev by Jeff)`
### PSI Report
- Please check native reports first or recalculate inventory when issues occur
### Daily Inventory & Reconciliation
### FBA IN Report
- MWS Setup: [Amazon API Connection Key](https://1drv.ms/t/s!AhdB9H8nvN7jhodNGu724H7wiFf4Cw?e=7ThuEP)
- Automation Schedule call API to get inventory data in 14 days
### 3PL IN Report
- 3PL Preference: API Keys (Topest, Return Helper, FEDEX, Google Sheet)
- Be aware: **Should only be processed in TW tenant**

# Common Issue
## 1. PO SO link disconnect
- Issue: Users often change PO / SO line which have been linked, causing the disconnection of PO and SO
- Solution: [SO to PO Process Training v2.0](https://1drv.ms/b/s!AhdB9H8nvN7jhpgi-7GSi3MdlkJJCA?e=SaGlJz)
## 2. Failed to create Amazon order
- Issue: `error: can not find Inventory item ID (xxxxxx)`
- Solution: Check Stock Items > Cross Reference
## 3. Shipping-related documents
- Commercial Invoice: Get unit price from PO
- Packing List: Most of the columns are defined in Stock Items > Attributes