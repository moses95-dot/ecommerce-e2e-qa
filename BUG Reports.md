# Defect Log — Global E-Commerce Checkout (`problem_user`)

## ECOM-BUG-003: Checkout "Last Name" Field Overwrites "First Name" Field (Blocker)
* **Severity:** Critical | **Priority:** P1 (Blocks Order Completion)
* **Environment:** Windows 11, Chrome Desktop & Mobile Viewport, `https://saucedemo.com`
* **Preconditions:** Logged in as `problem_user` with at least 1 item in the cart.
* **Steps to Reproduce:**
  1. Navigate to **Cart** -> click **Checkout**.
  2. Type `Moses` into the **First Name** field.
  3. Click the **Last Name** field and type `Nyamekeh`.
  4. Enter `00233` in **Zip/Postal Code** and click **Continue**.
* **Expected Result:** Both First Name and Last Name populate independently and checkout proceeds to Step Two.
* **Actual Result:** Typing in Last Name overwrites First Name with the last typed character, leaving Last Name empty and triggering `Error: Last Name is required`.

## ECOM-BUG-002: Unresponsive "Add to Cart" Buttons on Specific Catalog Items
* **Severity:** High | **Priority:** P1
* **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Click **Add to cart** on **Sauce Labs Bolt T-Shirt** and **Sauce Labs Fleece Jacket**.
* **Expected Result:** Button changes to **Remove** and cart badge increments.
* **Actual Result:** Buttons fail to trigger any state change; items cannot be purchased.
