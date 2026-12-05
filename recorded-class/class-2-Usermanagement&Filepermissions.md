# Class 02: Linux Users, Permissions, Service Management & Log Analysis

> **Level:** Beginner | **Track:** Linux System Administration (DevOps & Cloud Engineering)

---

## 🎯 Key Takeaways

### Part 1: Linux User Management
Linux-এ একাধিক User তৈরি, Password সেট, User Switch এবং Delete করার জন্য User Management ব্যবহৃত হয়।
* **User Creation (`useradd -m`):** নতুন ইউজার এবং তার জন্য Home Directory (`/home/<username>`) তৈরি করে।
* **Password Storage (`passwd`):** পাসওয়ার্ড সেট করলে Linux সেটি `/etc/shadow` ফাইলে এনক্রিপ্টেড (password hash) হিসেবে সংরক্ষণ করে।
* **User Switching (`su` vs `su -`):**
  * `su rashed` → শুধু ইউজার সুইচ করে।
  * `su - rashed` → ইউজার সুইচ করার পাশাপাশি নতুন ইউজারের Login Environment এবং Home Directory লোড করে।
* **UID & GID Convention:**
  * `0` → Root User
  * `1–999` → System Users (সাধারণ convention)
  * `1000+` → Regular Users (সাধারণ convention)
  *(Distribution ও configuration অনুযায়ী UID range ভিন্ন হতে পারে।)*
* **User Deletion (`userdel`):**
  * `sudo userdel rashed` → শুধু অ্যাকাউন্ট ডিলিট করে (Home Directory থেকে যায়)।
  * `sudo userdel -r rashed` → অ্যাকাউন্টের সাথে Home Directory ও Mail Spool-ও ডিলিট করে।

---

### Part 2: Linux Group Management
একাধিক ইউজারকে আলাদাভাবে পারমিশন না দিয়ে একটি Group-এ রেখে একসঙ্গে পারমিশন ম্যানেজ করা সহজ হয় (যেমন: ৫ জন Developer-এর জন্য একটি `developer` গ্রুপ)।
* **Append User (`usermod -aG`):** আগের গ্রুপ মেম্বারশিপ ঠিক রেখে নতুন Supplementary Group-এ ইউজার যোগ করতে `-aG` একসঙ্গে ব্যবহার করতে হয়।
* **Bulk Member Assignment (`gpasswd -M`):** একসাথে একাধিক ইউজারকে গ্রুপে সেট করা যায়, তবে এটি আগের মেম্বার লিস্ট Replace করে দিতে পারে।

---

### Part 3: Linux File Permissions
Linux-এ প্রতিটি File এবং Directory-এর জন্য ৩টি Category (**Owner**, **Group**, **Others**) এবং ৩ ধরনের Permission থাকে:
* **Read (`r`) = `4`** → ফাইলের কনটেন্ট পড়া যায়।
* **Write (`w`) = `2`** → ফাইলের কনটেন্ট পরিবর্তন করা যায়।
* **Execute (`x`) = `1`** → ফাইল রান করা যায় বা ডিরেক্টরিতে প্রবেশ করা যায়।
* **No Permission (`-`) = `0`**

#### Permission String Breakdown (`ls -l`)
Example: `-rwxr-xr-- 1 rashed tester 1024 Dec 2 test.sh`
* প্রথম `-` → Regular File (`d` হলে Directory)।
* `rwx` (Owner) → Read, Write, Execute (`4+2+1 = 7`)
* `r-x` (Group) → Read, Execute (`4+0+1 = 5`)
* `r--` (Others) → Read Only (`4+0+0 = 4`)

#### Octal (Numeric) Permission Reference
| Permission | Calculation | Value | Common Usage (`chmod`) |
| :--- | :--- | :---: | :--- |
| `rwx` | 4 + 2 + 1 | `7` | `chmod 777 file` (`rwxrwxrwx`) |
| `rw-` | 4 + 2 + 0 | `6` | `chmod 755 file` (`rwxr-xr-x`) — Scripts/Dirs |
| `r-x` | 4 + 0 + 1 | `5` | `chmod 644 file` (`rw-r--r--`) — Regular files (`index.html`) |
| `r--` | 4 + 0 + 0 | `4` | `chmod 700 file` (`rwx------`) — Private dir/script |
| `-wx` | 0 + 2 + 1 | `3` | `chmod 600 file` (`rw-------`) — SSH keys / Secrets |
| `-w-` | 0 + 2 + 0 | `2` | — |
| `--x` | 0 + 0 + 1 | `1` | — |
| `---` | 0 + 0 + 0 | `0` | — |

---

### Part 4: Package & Service Management (`dnf` ও `systemctl`)
সার্ভারে কোনো সফটওয়্যার ইনস্টল করা এবং সেটিকে চালু বা বন্ধ রাখা DevOps-এর দৈনন্দিন কাজ। যেমন—**Nginx** একটি জনপ্রিয় ওয়েব সার্ভার।
* **`dnf` (Package Manager):** Rocky Linux / RHEL-এ সফটওয়্যার প্যাকেজ ইনস্টল ও রিমুভ করার টুল।
  * `sudo dnf install nginx` → Nginx ইনস্টল করে।
  * `sudo dnf remove nginx` → Nginx আনইনস্টল করে। *(নোট: `purge` সাধারণত Ubuntu/Debian-এর `apt`-এ ব্যবহৃত হয়; Rocky Linux-এর `dnf`-এ `remove` ব্যবহার করা নিরাপদ।)*
* **`systemctl` (Service Manager):** ব্যাকগ্রাউন্ডে চলা সার্ভিস নিয়ন্ত্রণ করার কমান্ড:
  * `start` → সার্ভিস চালু করে।
  * `stop` → সার্ভিস পুরোপুরি বন্ধ করে।
  * `reload` → সার্ভিস বন্ধ না করেই কনফিগারেশন ফাইলের নতুন পরিবর্তন লোড করে (লাইভ সার্ভারে ডাউনটাইম এড়াতে খুব কাজে লাগে)।
  * `status` → সার্ভিসটি বর্তমানে `active (running)` আছে কি না এবং কোনো এরর আছে কি না তা দেখায়।

---

### Part 5: Log Analysis & Text Processing Tools
সার্ভারে কোনো সমস্যা হলে আমরা সাধারণত `/var/log/` ফোল্ডারের লগ ফাইল চেক করি। বড় লগ ফাইল থেকে কাজের তথ্য বা এরর দ্রুত বের করার জন্য নিচের ৪টি টুল সবচেয়ে বেশি ব্যবহৃত হয়:

1. **`grep` (Pattern / Keyword Search):**
   * ফাইলের ভেতরে নির্দিষ্ট কোনো শব্দ বা Regular Expression প্যাটার্ন খুঁজে বের করে।
   * `grep 'INFO' /var/log/hawkey.log` → শুধু `INFO` লেখা লাইনগুলো দেখাবে।
   * `grep -i 'info' /var/log/hawkey.log` → `-i` মানে **case-insensitive** (বড় বা ছোট হাতের অক্ষর নির্বিশেষে সব মিল দেখাবে)।
2. **`awk` (Column / Line-by-Line Text Processing):**
   * টেক্সট ফাইলকে **লাইন বাই লাইন** পড়ে এবং স্পেস/কলাম অনুযায়ী নির্দিষ্ট অংশ আলাদা করে দেখায়।
   * `awk '{print $5,$6}' /var/log/hawkey.log` → ফাইলের প্রতিটি লাইনের **৫ম এবং ৬ষ্ঠ কলাম** প্রিন্ট করবে।
3. **`sed` (Stream Editor — Find & Replace / Edit):**
   * বড় ফাইল ওপেন না করেই কমান্ডের মাধ্যমে টেক্সট রিপ্লেস, ফিল্টার বা লাইন এডিট করার টুল।
4. **`find` (File & Directory Search):**
   * নির্দিষ্ট ডিরেক্টরির ভেতরে **ফাইলের নাম** অনুযায়ী ফাইল বা ফোল্ডার খুঁজে বের করে।
   * `find /var/log/ -name "*log"` → `/var/log/` ডিরেক্টরির ভেতরে যেসব ফাইলের নামের শেষে `log` আছে, সেগুলোর তালিকা দেখাবে।

---

## 💻 Command Cheat-Sheet

### 1. User, Group & File Permission Commands
| Command | Purpose / Description |
| :--- | :--- |
| `sudo useradd -m <user>` | নতুন ইউজার এবং তার Home Directory (`/home/<user>`) তৈরি করতে |
| `sudo passwd <user>` | ইউজারের পাসওয়ার্ড সেট বা পরিবর্তন করতে |
| `su <user>` / `su - <user>` | অন্য ইউজারে সুইচ করতে (`-` দিলে Login Environment লোড হয়) |
| `exit` | আগের ইউজারে ফিরে যেতে |
| `cat /etc/passwd` | সিস্টেমের সব ইউজার অ্যাকাউন্টের তথ্য দেখতে |
| `sudo cat /etc/shadow` | ইউজারদের পাসওয়ার্ড হ্যাশ দেখতে (Root only) |
| `sudo userdel -r <user>` | ইউজার এবং তার Home Directory ডিলিট করতে |
| `sudo groupadd <group>` | নতুন গ্রুপ তৈরি করতে |
| `sudo usermod -aG <group> <user>` | আগের গ্রুপ না হারিয়ে ইউজারকে নতুন গ্রুপে যোগ করতে |
| `sudo gpasswd -M u1,u2 <group>` | গ্রুপের মেম্বার লিস্ট একসাথে সেট করতে |
| `cat /etc/group` | সিস্টেমের সব গ্রুপের তথ্য দেখতে |
| `getent group <group>` | নির্দিষ্ট কোনো গ্রুপের তথ্য দেখতে |
| `id <user>` | ইউজারের UID, GID এবং Group Membership দেখতে |
| `groups <user>` | ইউজার কোন কোন গ্রুপে আছে তা দেখতে |
| `ls -l` | ফাইল ও ডিরেক্টরির পারমিশন এবং মালিকানা দেখতে |
| `chmod 755 <file>` | ফাইলের পারমিশন পরিবর্তন করতে (Change Mode) |
| `sudo chown <user>:<group> <file>` | ফাইলের Owner এবং Group একসাথে পরিবর্তন করতে |
| `sudo chgrp <group> <file>` | শুধু ফাইলের Group পরিবর্তন করতে |

### 2. Package, Service & Log Analysis Commands
| Command | Purpose / Description |
| :--- | :--- |
| `sudo dnf install nginx` | Nginx ওয়েব সার্ভার ইনস্টল করতে |
| `sudo systemctl start nginx` | Nginx সার্ভিস চালু করতে |
| `sudo systemctl status nginx` | Nginx ঠিকমতো চলছে কি না ও এরর লগ দেখতে |
| `sudo systemctl reload nginx` | কনফিগ বদলানোর পর ডাউনটাইম ছাড়া আপডেট করতে |
| `sudo systemctl stop nginx` | Nginx সার্ভিস বন্ধ করতে |
| `sudo dnf remove nginx` | Nginx প্যাকেজ আনইনস্টল করতে |
| `grep 'INFO' /var/log/hawkey.log` | লগে নির্দিষ্ট শব্দ (`INFO`) খুঁজতে |
| `grep -i 'info' /var/log/hawkey.log` | বড়/ছোট হাতের অক্ষর নির্বিশেষে (`case-insensitive`) খুঁজতে |
| `awk '{print $5,$6}' /var/log/hawkey.log` | লগ ফাইলের প্রতিটি লাইনের ৫ম ও ৬ষ্ঠ কলাম প্রিন্ট করতে |
| `find /var/log/ -name "*log"` | `/var/log/` ডিরেক্টরির ভেতরে `log` যুক্ত সব ফাইল খুঁজতে |

---

## ⚙️ Configuration & System Files Breakdown

### 1. `/etc/passwd` Field Breakdown
Example: `rashed:x:1001:1001::/home/rashed:/bin/bash`

| Field # | Value | Description |
| :---: | :--- | :--- |
| 1 | `rashed` | Username |
| 2 | `x` | Password placeholder (Actual hash `/etc/shadow`-এ থাকে) |
| 3 | `1001` | UID (User ID) |
| 4 | `1001` | GID (Primary Group ID) |
| 5 | *(Empty)* | GECOS (User info / description) |
| 6 | `/home/rashed` | Home Directory |
| 7 | `/bin/bash` | Default Login Shell |

### 2. `/etc/group` Field Breakdown
Example: `tester:x:1002:rashed6,rashed7,rashed5,rashed2`
* `tester` → Group Name
* `x` → Password Placeholder
* `1002` → GID (Group ID)
* `rashed6,rashed7,rashed5,rashed2` → Group Members

---

## 🧪 Complete Practical Lab (Rocky Linux / Ubuntu VM)

```bash
# --- Part A: User, Group & Permission Setup ---
# Step 1: Create User & Set Password
sudo useradd -m rashed5
sudo passwd rashed5

# Step 2: Create Group & Add User
sudo groupadd tester
sudo usermod -aG tester rashed5

# Step 3: Verify User and Group
id rashed5
groups rashed5

# Step 4: Create File, Set Ownership & Permission
sudo touch /home/rashed5/test.txt
sudo chown rashed5:tester /home/rashed5/test.txt
sudo chmod 640 /home/rashed5/test.txt

# Step 5: Verify (Expected: -rw-r-----)
ls -l /home/rashed5/test.txt

# --- Part B: Nginx Service Management (Rocky Linux) ---
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl status nginx
sudo systemctl reload nginx
sudo systemctl stop nginx
sudo dnf remove nginx -y

# --- Part C: Log Analysis & File Search ---
grep 'INFO' /var/log/hawkey.log
grep -i 'info' /var/log/hawkey.log
awk '{print $5,$6}' /var/log/hawkey.log
find /var/log/ -name "*log"
```

---

## 🚨 Errors & Troubleshooting Log

| Problem / Error | Cause | Fix / Best Practice |
| :--- | :--- | :--- |
| ইউজারের আগের গ্রুপগুলো মুছে যাওয়া | `usermod -G group user` কমান্ডে `-a` (append) ফ্ল্যাগ বাদ দেওয়া | সবসময় `sudo usermod -aG <group> <user>` একসঙ্গে ব্যবহার করা |
| প্রোডাকশন সার্ভারে গ্রুপের পুরনো মেম্বার হারিয়ে যাওয়া | `gpasswd -M` ব্যবহার করলে আগের মেম্বার লিস্ট replace হয়ে যায় | নতুন ইউজার যোগ করতে `usermod -aG` ব্যবহার করা; `-M` সাবধানে ব্যবহার করা |
| ইউজার ডিলিট করার পরও `/home/<user>` থেকে যাওয়া | `sudo userdel <user>` কমান্ডে `-r` ফ্ল্যাগ না দেওয়া | Home Directory-সহ ডিলিট করতে `sudo userdel -r <user>` ব্যবহার করা |
| `dnf` কমান্ডে `purge` কাজ না করা (`sudo dnf purge nginx`) | `purge` মূলত Ubuntu/Debian-এর `apt` কমান্ডের অপশন; RHEL/Rocky Linux-এ এটি নেই | Rocky Linux / RHEL-এ প্যাকেজ সরাতে `sudo dnf remove nginx` ব্যবহার করা |
| `systemctl` কমান্ডে `Permission denied` | সাধারণ ইউজার হিসেবে সিস্টেম সার্ভিস কন্ট্রোল করার চেষ্টা | কমান্ডের শুরুতে `sudo` ব্যবহার করা |
| `grep -i 'info'` দিয়েও কোনো আউটপুট না পাওয়া | ঐ লগ ফাইলে শব্দটি নেই অথবা ফাইলের পাথ ভুল | আগে `ls -l /var/log/` দিয়ে ফাইল আছে কি না দেখুন, তারপর `head /var/log/hawkey.log` দিয়ে ফাইলের ভেতরের লেখা চেক করুন |
| `awk '{print $5,$6}'` দিলে ফাঁকা বা ভুল অংশ আসা | ফাইলে কলামের সংখ্যা ৬-এর কম বা delimiter (স্পেস/ট্যাব) ভিন্ন | প্রথমে `head -n 5 /var/log/hawkey.log` চালিয়ে লাইনের গঠন দেখে নিন |