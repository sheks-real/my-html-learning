## Form 1 (POST): Guest Feedback

<form method="POST" action="...">
```
**Purpose:** Submitting sensitive data (personal feedback, ratings, email)

**Why POST?**
- Data is **hidden** in request body (not visible in URL)
- More **secure** for sensitive info
- Can send **large amounts** of data
- **Changes server data** (creates new feedback record)

**Example URL after submit:**
```
https://myhotel.free.beeceptor.com

## Form 2 (GET): Contact/Inquiry

<form method="GET" action="...">
```
**Purpose:** Simple contact message or inquiry

**Why GET?**
- Data appears **in the URL** (visible)
- Good for **searches** or **queries**
- Can be **bookmarked** or **shared**
- **Doesn't change** server data (just retrieves info)

**Example URL after submit:**
```
https://example.com/contact?contact-name=John&contact-email=john@email.com&subject=Question

🎯 Real-World Usage:
Form TypeMethodExampleLoginPOSTPasswords shouldn't show in URLRegistrationPOSTPersonal data is sensitivePaymentPOSTCredit card info must be hiddenFeedback/SurveyPOSTPrivate responsesSearchGETgoogle.com/search?q=hotelsFiltersGETshop.com/products?color=red&size=largeContact inquiryGET or POSTBoth work, GET if you want shareable URLs

💡 Simple Rule:
Use POST when:

❌ Sensitive data (passwords, personal info)
❌ Large data (file uploads, long text)
✅ Creating/changing server data

Use GET when:

✅ Public data (searches, filters)
✅ Small data
✅ Want shareable/bookmarkable URLs
❌ NOT changing server data (just reading)


🔒 Security Note:
GET is NOT secure for sensitive data because:

Data shows in browser history
Data shows in URL bar
Server logs may record URLs
Can be shared accidentally

POST is MORE secure (but still needs HTTPS for full security)