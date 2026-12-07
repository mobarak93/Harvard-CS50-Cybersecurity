# Week 0: Securing Accounts — Key Concepts

* **Brute-Force vs. Dictionary Attack:** Brute-force সব সম্ভাব্য ক্যারেক্টার কম্বিনেশন চেষ্টা করে, আর Dictionary attack প্রচলিত শব্দ ও ফাঁস হওয়া পাসওয়ার্ডের লিস্ট ব্যবহার করে।
* **NIST Password Rules:** কমপক্ষে ৮ অক্ষর, ফাঁস হওয়া পাসওয়ার্ড ব্লক করা, লগইন ছাড়া হিন্ট না দেখানো এবং নিয়মিত পাসওয়ার্ড পরিবর্তনে বাধ্য না করা।
* **3 Factors of MFA:** Something you **know** (Password), something you **have** (Phone/Key), something you **are** (Biometrics)।
* **SMS vs. App OTP:** SIM Swapping-এর ঝুঁকি থাকায় SMS-এর চেয়ে Authenticator App OTP অনেক বেশি নিরাপদ।
* **Credential Stuffing Defense:** প্রতিটি ওয়েবসাইটের জন্য সম্পূর্ণ আলাদা (unique) পাসওয়ার্ড ব্যবহার করা।
* **Phishing Defense:** ইমেইল বা মেসেজের সন্দেহজনক লিংকে ক্লিক না করে সরাসরি ব্রাউজারে ওয়েবসাইটের ঠিকানা টাইপ করা।
* **Passkeys:** ওয়েবসাইটে থাকা Public Key এবং আপনার ডিভাইসে সুরক্ষিত Private Key-এর মাধ্যমে পাসওয়ার্ড ছাড়াই ফিশিং-প্রুফ লগইন।