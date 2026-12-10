# Bug reports in Jira

[Русская версия](jira-bugs.ru.md)

- **Project:** Scrum (Jira)
- **Date:** 30.09.2026
- **Application under test:** https://demoshopping.ru (training online shop)
- **Area:** registration, access rights, catalog filtering
- **Note:** the application interface is in Russian. Interface texts are given in Russian in quotes, with an English meaning in brackets.

| ID | Title |
|---|---|
| [SCRUM-1](#scrum-1-registration-accepts-a-login-that-is-too-short) | Registration accepts a login that is too short |
| [SCRUM-2](#scrum-2-registration-accepts-a-login-that-is-too-long) | Registration accepts a login that is too long |
| [SCRUM-3](#scrum-3-registration-accepts-a-password-that-is-too-short) | Registration accepts a password that is too short |
| [SCRUM-4](#scrum-4-unauthorized-user-can-open-order-history) | Unauthorized user can open "Order history" |
| [SCRUM-5](#scrum-5-category-filter-watches-is-not-applied) | Category filter "Watches" is not applied |

---

## SCRUM-1. Registration accepts a login that is too short

**Steps to reproduce**
1. Open the main page https://demoshopping.ru.
2. Click the "Регистрация / Войти" button (Register / Log in).
3. Enter `us` (2 characters) in the "Логин" field (Login).
4. Enter a valid password `ValidPass123` in the "Пароль" field (Password).
5. Click the "Регистрация" button (Register).

**Expected result**
The form is not submitted and the user is not registered. A message is shown: «Логин должен содержать от 3 до 15 символов и может включать буквы, цифры и символы: _. Пароль должен содержать не менее 8 символов, включая минимум одну букву и одну цифру» (The login must contain 3 to 15 characters and may include letters, digits and the symbol _. The password must contain at least 8 characters, including at least one letter and one digit).

**Actual result**
No validation error is shown. The user is registered successfully with an invalid (too short) login.

---

## SCRUM-2. Registration accepts a login that is too long

**Steps to reproduce**
1. Open the main page https://demoshopping.ru.
2. Click the "Регистрация / Войти" button.
3. Enter `userstoryusersto` (16 characters) in the "Логин" field.
4. Enter a valid password `ValidPass123` in the "Пароль" field.
5. Click the "Регистрация" button.

**Expected result**
The form is not submitted and the user is not registered. The same validation message as in SCRUM-1 is shown.

**Actual result**
No validation error is shown. The user is registered successfully with an invalid (too long) login.

---

## SCRUM-3. Registration accepts a password that is too short

**Steps to reproduce**
1. Open the main page https://demoshopping.ru.
2. Click the "Регистрация / Войти" button.
3. Enter a valid login `qa_tester` in the "Логин" field.
4. Enter an invalid password `ValidPa` (7 characters) in the "Пароль" field.
5. Click the "Регистрация" button.

**Expected result**
The form is not submitted and the user is not registered. The same validation message as in SCRUM-1 is shown.

**Actual result**
No validation error is shown. The user is registered successfully with an invalid (too short) password.

---

## SCRUM-4. Unauthorized user can open "Order history"

**Precondition:** the user is not logged in.

**Steps to reproduce**
1. Open https://demoshopping.ru.
2. Click "История заказов" (Order history) in the site header.

**Expected result**
A message is shown: «Пожалуйста, войдите в систему, чтобы получить доступ к этой функциональности» (Please log in to access this functionality).

**Actual result**
No message is shown. The system does not check the login status when the user opens "Order history", so an unauthorized user can open this page.

---

## SCRUM-5. Category filter "Watches" is not applied

**Steps to reproduce**
1. Open the main page https://demoshopping.ru.
2. In the filter panel on the left, choose the category "Watches" in the drop-down list "Все категории" (All categories).
3. Click the green button "Применить фильтры" (Apply filters) under the category field.

**Expected result**
The page is updated and shows products of the selected category.

**Actual result**
The page is updated, but the product list does not change. Products from all categories are still shown.
