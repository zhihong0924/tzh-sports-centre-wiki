# Create a customer account while choosing a user · quick guide

**Administrator**
[Open the Admin Dashboard](https://tzhsports.vercel.app/admin)

When the customer you search for has no account, create it in place. You don't need to leave for **Admin → Users**. Screenshots use fictional customers.

**Every user search works the same way:**

1. Type a name or phone number. Matching accounts appear first.
2. Below the results, choose **Create account for "…"**. A phone number you typed fills **WhatsApp number**; a local number such as 0113995502 becomes Malaysia (+60). A name you typed fills **Name**.
3. Check the name and number, add an email if you have one, then choose **Create account**. The new account is selected straight away.

<a id="name-unknown"></a>

**Don't know the name?** (awaiting deployment) Leave **Name** and **Email** blank; only the WhatsApp number is needed. The account shows as **Name pending** until you add the name in **Admin → Users**. WhatsApp messages to them start with "Hi," and leave the name out. Invoices print the name on the account when the payment is recorded or approved, so add it before then if you want it on the invoice. If you add an email, a name is required.

![Name is optional in the create form](../images/create-account/name-optional-mobile.png)

If a result already has the number you typed, the create link is hidden: choose that result. If you type a number that already has an account, the form shows that account with **Use … instead**.

The new account is a member account. The customer cannot sign in until an email is added.

![Results first, then the create link](../images/create-account/booking-results-then-link.jpg)

<details>
<summary><strong>1. Add stringing</strong></summary>

**Admin → Stringing → Add stringing → Customer.** Type the customer's name or phone, then **Create account for "…"**.

![Create a customer while adding stringing](../images/create-account/add-stringing.jpg)

</details>

<details>
<summary><strong>2. Create Booking</strong></summary>

**Admin → Schedule → Add Booking → Assign to registered user.**

![The create form in Create Booking](../images/create-account/booking-create-form.jpg)

When a result already has the number, choose it. No create link appears.

![A number that already has an account](../images/create-account/booking-number-already-exists.jpg)

</details>

<details>
<summary><strong>3. Add Recurring booking</strong></summary>

**Admin → Schedule → Add Recurring → Assign to registered user.** If the number already has an account, choose **Use … instead**.

![Use the existing account instead](../images/create-account/recurring-booking-use-existing.jpg)

</details>

<details>
<summary><strong>4. Assign a guest booking to a registered user</strong></summary>

**Admin → Schedule → All Recurring Bookings → Assign User** on a guest's row. Search, or create the account, then confirm the [booking count](admin-courts.md#assign-guest). Assignment across start dates is awaiting deployment.

![Confirm the selected account and booking count](../images/schedule-collection/assign-all.png)

</details>

<details>
<summary><strong>5. Add Lesson students</strong></summary>

**Admin → Schedule → Lessons → Add Lesson → Search student account.** An account created here also gets the Student role.

![Create a student while adding a lesson](../images/create-account/schedule-lesson-student.jpg)

If the number belongs to an account without the Student role, add the role in **Admin → Users** first, then search for the account here.

![The number belongs to a non-student account](../images/create-account/student-picker-needs-role.jpg)

</details>

<details>
<summary><strong>6. Create Recurring Lesson students</strong></summary>

**Admin → Schedule → Lessons → Add Recurring** (or **Lesson Management → Create Recurring Lesson**) **→ Search student account.** If the number already belongs to a student, choose **Use … instead**.

![Use the existing student instead](../images/create-account/recurring-lesson-use-existing-student.jpg)

</details>

<details>
<summary><strong>7. Add a student to one lesson</strong></summary>

**Admin → Lesson Management → Schedule → open a lesson → Add student.** The new student is added to the list. Save the lesson to keep the change.

![Create a student inside a lesson](../images/create-account/lesson-occurrence-student.jpg)

</details>

<details>
<summary><strong>8. Lesson Enrollment Management</strong></summary>

**Admin → Lesson Management → Enrollment → Add student.** **Create account** enrolls the new student in that lesson at once.

![Create a student from Add student to lesson](../images/create-account/lesson-management-add-student.jpg)

![The new student is enrolled](../images/create-account/lesson-management-enrolled.jpg)

</details>

<details>
<summary><strong>9. Create Invoice</strong></summary>

**Admin → Invoices → Create invoice → Registered user → Select user.**

![Create a member while creating an invoice](../images/create-account/invoice-create-account.jpg)

</details>

<details>
<summary><strong>10. Assign vouchers</strong></summary>

**Admin → Vouchers → Users.** The new account is ticked in the list, ready for **Assign Voucher**.

![Create a member while assigning a voucher](../images/create-account/vouchers-create-account.jpg)

</details>

<details>
<summary><strong>11. Award or deduct points</strong></summary>

**Admin → Points → Award Points.** Both **Policy-Based Award / Deduct** and **Free-Form Award / Deduct** offer the create link below the member results.

![Policy-based award: results then the create link](../images/create-account/points-policy-award.jpg)

![Free-form award: create a member](../images/create-account/points-free-form.jpg)

</details>

<details>
<summary><strong>On a phone</strong></summary>

The results and the create link stay in the same order. The form opens below them.

![Results then the create link on a phone](../images/create-account/mobile-booking-picker.jpg)

![The create form on a phone](../images/create-account/mobile-booking-create-form.jpg)

</details>
