# ecommerce-e2e-qa
# Global E-Commerce E2E & Role-Based QA Portfolio (SauceDemo)

An end-to-end Quality Assurance portfolio project validating authentication, shopping cart tax calculations, responsive mobile viewports, and multi-role defect discovery on a global e-commerce web application.

## Scope & Test Coverage
* **Role-Based Access Testing:** Verified `standard_user`, `locked_out_user`, `problem_user`, and `performance_glitch_user` permissions.
* **E-Commerce Checkout & Tax Math:** Validated cart state persistence, item subtotal aggregation, 8% tax calculation (`$39.98 + $3.20 = $43.18`), and order confirmation.
* **Cross-Viewport Responsiveness:** Tested desktop (`1280x720`) and mobile (`375x812` iPhone) layouts via Chrome DevTools.

## Key Defects Logged (`ECOM-BUG-001` to `003`)

| Bug ID | User Role | Summary | Severity |
| :--- | :--- | :--- | :--- |
| **ECOM-BUG-001** | `problem_user` | Broken product catalog images (all items render identical placeholder dog image) | Medium |
| **ECOM-BUG-002** | `problem_user` | "Add to Cart" buttons unresponsive for Bolt T-Shirt and Fleece Jacket | High |
| **ECOM-BUG-003** | `problem_user` | Checkout "Last Name" input field overwrites "First Name" field, blocking checkout | Critical |
