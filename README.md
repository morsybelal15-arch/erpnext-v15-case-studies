# erpnext-v15-case-studies
# ERPNext v15 Implementation Case Studies & Sanitized Scripts
**Author:** Belal Morsy — ERP/CRM Systems & Workflow Automation Specialist

> **Confidentiality Notice:** All live production environments, client names, and financial databases are protected under client NDAs. This repository documents real-world anonymized architectures, workflow designs, and sanitized Frappe Client/Server scripts from delivered ERPNext v15 deployments.

---

## Case Study 1: Retail & Electrical Appliance Showroom ERP (ERPNext v15)
* **Environment:** Self-hosted Ubuntu VPS, Docker, Nginx, SSL, automated off-site backups.
* **Scale & Modules:** ~15 daily users | 1,800+ SKUs | Selling, Buying, Stock, Accounts, POS.
* **Key Customizations:**
  * Custom DocTypes for customer installment schedules and post-sale warehouse delivery tracking.
  * Custom 58mm thermal receipt Print Formats (HTML/Jinja) tailored for showroom POS terminals.
  * Strict Role-Based Access Control isolating cashier POS views from cost prices and valuation rates.
  * Client & Server Scripts enforcing maximum role-based discount thresholds before invoice submission.

## Case Study 2: Service & Multi-Stage Operations Workflow System (ERPNext v15)
* **Modules:** Selling, Stock, Accounts, Custom Operations Module.
* **Key Customizations:**
  * Built multi-state Workflow tracking item lifecycle across reservation, preparation/servicing, dispatch, return inspection, and late-return penalty calculation.
  * Automated status alerts and role-specific operational dashboards using Custom Reports and Workspace shortcuts.

---

## Sample Sanitized Frappe Scripts

### 1. Server Script (DocType Event: `Sales Invoice` — `Before Submit`)
Blocks invoice submission if discount exceeds the allowed threshold without a Manager role:

```python
max_user_discount = 5.0

if doc.additional_discount_percentage > max_user_discount:
    user_roles = frappe.get_roles(frappe.session.user)
    if "Sales Manager" not in user_roles and "System Manager" not in user_roles:
        frappe.throw(
            f"Discounts above {max_user_discount}% require Sales Manager approval."
        )
```

### 2. Client Script (DocType: `Purchase Order` — UI Banner & Validation)
Alerts buyers in real time when a Purchase Order crosses the manager approval threshold in base currency:

```javascript
frappe.ui.form.on('Purchase Order', {
    refresh(frm) {
        if (frm.doc.docstatus === 0 && frm.doc.base_grand_total > 20000) {
            frm.set_intro(
                'Orders exceeding 20,000 in base currency require Purchase Manager approval.',
                'orange'
            );
        }
    }
});
```
