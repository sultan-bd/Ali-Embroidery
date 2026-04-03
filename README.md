# 📘 Ali Embroidery — Google Apps Script সংযোগের তালিকা

> এই ফাইলে ওয়েবসাইটের সকল JavaScript ফাইলে ব্যবহৃত Google Apps Script (GAS) Deployment URL গুলোর সম্পূর্ণ তালিকা এবং তাদের কাজের বিবরণ দেওয়া হয়েছে।

---

## 🗂️ Google Apps Script প্রজেক্ট সমূহ

এই ওয়েবসাইটে মোট **৪টি** আলাদা Google Apps Script প্রজেক্ট ব্যবহার করা হয়েছে। প্রতিটির আলাদা কাজ এবং আলাদা Deployment URL রয়েছে।

---

## ১. 🧾 AliEmbroidery.gs — মেইন অর্ডার ও খরচ ব্যবস্থাপনা

**Deployment URL:**
```
https://script.google.com/macros/s/AKfycbyFKFnvuQU6HbL0KvWHY6nwDNwkJBP8eQDQskeq4wNQszxQ6_EyE1sTFdR3MsGqIibDHA/exec
```

**এই Script কী করে?**
- Google Sheet-এর "Order" শিটে নতুন অর্ডার যোগ করে, সম্পাদনা করে এবং মুছে দেয়
- Google Sheet-এর "Expenses" শিটে নতুন খরচ যোগ করে
- কাস্টমার-ভিত্তিক Paid ও Unpaid মোট টাকার হিসাব দেয় (customer_list.html-এর জন্য)
- সকল অর্ডার ও খরচের ডেটা পড়ে table আকারে পাঠায়

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/data-order.js` | অ্যাডমিন প্যানেলে অর্ডার টেবিল দেখানো ও CRUD অপারেশন |
| `assets/js/data-expenses.js` | অ্যাডমিন প্যানেলে খরচের টেবিল দেখানো ও CRUD অপারেশন |
| `assets/js/customer-list.js` | কাস্টমার কার্ডে Paid/Unpaid মোট টাকা দেখানো |

---

## ২. 🗃️ AliEmbroidery_Database.gs — কাস্টমার ও ইনভেন্টরি ডেটাবেস

**Deployment URL:**
```
https://script.google.com/macros/s/AKfycbwZKgu-3QHYIx__9-WUkf8vRl5pWfXyLVXue7S6XE6lqbeEkoZElNCQflpfT0dT20MC/exec
```

**এই Script কী করে?**
- কাস্টমারের নাম ও রোল নম্বর সংরক্ষণ ও ব্যবস্থাপনা করে
- পণ্যের তালিকা (ইনভেন্টরি) ও দাম সংরক্ষণ ও ব্যবস্থাপনা করে
- খরচের ক্যাটাগরির তালিকা সংরক্ষণ ও ব্যবস্থাপনা করে
- নতুন কাস্টমার যোগের সময় Duplicate নাম ও রোল নম্বর চেক করে
- কাস্টমার কার্ডে রোল নম্বর দেখানোর জন্য ডেটা সরবরাহ করে

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/selection-modal.js` | অর্ডার/খরচ ফর্মে কাস্টমার, পণ্য ও ক্যাটাগরি সিলেক্ট করার modal পরিচালনা |
| `assets/js/customer-list.js` | কাস্টমার কার্ডে রোল নম্বর দেখানো |

---

## ৩. 📝 অর্ডার ফর্ম GAS — নতুন অর্ডার ও বাল্ক অর্ডার জমা দেওয়া

**Deployment URL:**
```
https://script.google.com/macros/s/AKfycbwCmHPv3MHTe7tSuEVIEZtGllIj9lTtiqC_fEYUFteHumBlULuisjPPMCFmA_lI2I7fWg/exec
```

**এই Script কী করে?**
- গ্রাহকের নতুন অর্ডার Google Sheet-এ সরাসরি জমা করে
- বাল্ক অর্ডার (একাধিক পণ্য একসাথে) জমা দেওয়ার কাজ করে
- অর্ডার জমার পর সংশ্লিষ্ট টেলিগ্রাম চ্যানেলে নোটিফিকেশন পাঠায়

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/mine-js/new-order.js` | নতুন একটি অর্ডার ফর্ম জমা দেওয়া (`new-order.html`) |
| `assets/js/mine-js/bulk-orders.js` | একাধিক পণ্যের বাল্ক অর্ডার জমা দেওয়া (`bulk-orders.html`) |

---

## ৪. 💸 খরচ ও ব্যালেন্স ট্র্যাকার GAS — খরচ ও ড্যাশবোর্ড পরিসংখ্যান

**Deployment URL (ব্যালেন্স ট্র্যাকার):**
```
https://script.google.com/macros/s/AKfycbz3bA4hQgX2Y6RbYepe0p_OqJYpvJnhBAKSPJVXUObFYe8uxwECHRoWUENvKcJFS6Qwpw/exec
```

**এই Script কী করে?**
- অর্ডারের মোট Paid ও Unpaid ব্যালেন্স ট্র্যাক করে
- খরচের মোট ব্যালেন্স ট্র্যাক করে এবং আপডেট করে

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/mine-js/new-order-balance-tracker.js` | নতুন অর্ডার জমার পর ব্যালেন্স আপডেট করে |
| `assets/js/mine-js/expenses-balance-tracker.js` | খরচ জমার পর ব্যালেন্স আপডেট করে |

---

**Deployment URL (খরচ ফর্ম):**
```
https://script.google.com/macros/s/AKfycbxXFmfTLUOXvLM548JruKs7_ejjMvRa7LQ_haEBw_wl5v_v7LHaIfr-vFMMV3SVJwwW/exec
```

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/mine-js/expenses.js` | খরচ ফর্ম জমা দেওয়া (`expenses.html`) |

---

**Deployment URL (ড্যাশবোর্ড):**
```
https://script.google.com/macros/s/AKfycbwljSY__SRv1GZqF4IegB51bajWxT80jrXXkLVQPlKl1WGk30sWskrDRxbUnCItExX6Vw/exec
```

**কোন কোন JavaScript ফাইলে এই URL ব্যবহার হয়েছে:**

| JavaScript ফাইল | কাজ |
|---|---|
| `assets/js/dashboard-analytics.js` | ড্যাশবোর্ডে মোট অর্ডার, আয়, খরচ ও বাকি টাকার চার্ট দেখানো |

---

## 📊 সংক্ষিপ্ত সারসংক্ষেপ

| ক্রমিক | GAS প্রজেক্ট | ব্যবহৃত JavaScript ফাইল | মূল কাজ |
|:---:|---|---|---|
| ১ | AliEmbroidery.gs | `data-order.js`, `data-expenses.js`, `customer-list.js` | অর্ডার ও খরচের CRUD + কাস্টমার সামারি |
| ২ | AliEmbroidery_Database.gs | `selection-modal.js`, `customer-list.js` | কাস্টমার ও ইনভেন্টরি ডেটাবেস |
| ৩ | অর্ডার ফর্ম GAS | `new-order.js`, `bulk-orders.js` | অর্ডার ফর্ম জমা |
| ৪ | ব্যালেন্স ট্র্যাকার GAS | `new-order-balance-tracker.js`, `expenses-balance-tracker.js` | ব্যালেন্স আপডেট |
| ৫ | খরচ ফর্ম GAS | `expenses.js` | খরচ ফর্ম জমা |
| ৬ | ড্যাশবোর্ড GAS | `dashboard-analytics.js` | ড্যাশবোর্ড পরিসংখ্যান |

---

> **⚠️ গুরুত্বপূর্ণ নোট:** যখনই কোনো GAS ফাইলে (`AliEmbroidery.gs` বা `AliEmbroidery_Database.gs`) নতুন কোড যোগ বা পরিবর্তন করা হবে, Google Apps Script এর console থেকে **"New Deployment"** করতে হবে। তা না হলে নতুন কোড কাজ করবে না।
