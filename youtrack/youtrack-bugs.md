# YouTrack bug reports (English write-ups)

[Русская версия: README.ru.md](../README.ru.md)

- **Tool:** YouTrack Cloud, project SUNRISE
- **Application under test:** https://intern.demoshopping.ru (training online shop)
- **Note:** the application interface is in Russian. Interface texts are given in Russian in quotes, with an English meaning in brackets. The original reports (in Russian, with screenshots) are linked under each title.

| ID | Title | Priority |
|---|---|---|
| [SUN1-11](#sun1-11-insufficient-funds-error-when-paying-with-paypal-if-the-order-total-equals-the-account-balance) | "Insufficient funds" error when paying with PayPal if the order total equals the account balance | Critical |
| [SUN1-13](#sun1-13-uncaught-typeerror-in-appjs-when-submitting-the-order-form-with-empty-fields) | Uncaught TypeError in app.js when submitting the order form with empty fields | Critical |
| [SUN1-14](#sun1-14-network-error-404-axioserror-when-the-product-quantity-in-the-cart-is-set-to-0) | Network error 404 (AxiosError) when the product quantity in the Cart is set to 0 | Critical |

---

## SUN1-11. "Insufficient funds" error when paying with PayPal if the order total equals the account balance

[Original report (PDF, Russian)](SUN1-11.pdf)

**Summary:** it is impossible to pay for an order with PayPal when the order total is equal to the current account balance. This is a boundary-value defect (balance = total).

**Steps to reproduce**
1. Add products with a total of exactly 2000.00 USD to the cart (for example, two "Samsung biceps" products, 1000.00 USD each).
2. Go to the "Оплата" (Payment) screen and choose the payment method PayPal.
3. In the account fields, enter the valid test email `valid@email.com`. According to the specification, its balance is exactly 2000.00.
4. Click the "Оформить заказ" (Place order) button.

**Actual result**
The system rejects the payment and shows a pop-up error at the bottom of the screen: «Недостаточно средств на счете PayPal» (Insufficient funds on the PayPal account). The order is not placed.

**Expected result**
The payment succeeds, because the account balance (2000.00) fully covers the order total (2000.00).

---

## SUN1-13. Uncaught TypeError in app.js when submitting the order form with empty fields

[Original report (PDF, Russian)](SUN1-13.pdf)

**Summary:** a critical script error occurs in `app.js` when the payment form is submitted with empty data.

**Steps to reproduce**
1. Add several products to the cart (for example, Samsung Mi 10, Xiaomi Note 19 and Neo) and go to the "Оплата" (Payment) screen. In the original report the order total with delivery was 1998.00 USD.
2. Leave all card and customer fields empty: card number, first name, last name, MM, YY, CVV and Email.
3. Open the browser developer tools (F12) and the Console tab.
4. Click the "Оформить заказ" (Place order) button.

**Actual result**
The form is not submitted, and a critical error appears in the browser console:
`app.js:4 Uncaught TypeError: Cannot read properties of null (reading 'addEventListener')`
`at HTMLDocument.<anonymous> (app.js:4:5)`
Further script execution on the page is blocked.

**Expected result**
The script does not fail with a technical error. Standard validation of empty fields works: the fields are highlighted in red, and the user sees a clear message, for example «Заполните обязательные поля» (Fill in the required fields).

---

## SUN1-14. Network error 404 (AxiosError) when the product quantity in the Cart is set to 0

[Original report (PDF, Russian)](SUN1-14.pdf)

**Summary:** setting the product quantity to 0 in the Cart causes a failed network request and critical errors in the console.

**Steps to reproduce**
Open the Cart with a product already added (for example, "Тестовый товар QA после PUT", price 1499.00 RUB).
1. In the quantity field, delete the current value and type `0`.
2. Open the browser developer tools (F12) and the Console tab.
3. Click anywhere on the page to send the quantity update request.

**Actual result**
The order total is not recalculated. The console shows critical errors:
`PATCH https://intern.demoshopping.ru/cart/3802 404 (Not Found)`
`cart.js:103 Ошибка при изменении количества товара в корзине: AxiosError: Request failed with status code 404` (Error while changing the product quantity in the cart)
The page logic is blocked.

**Expected result**
When the quantity is set to 0, the system either removes the product from the cart automatically and resets the order total, or blocks entering 0 and shows a clear hint. There must be no failed network requests with status 404.
