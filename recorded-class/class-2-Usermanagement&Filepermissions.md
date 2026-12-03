# Linux User Management, Group Management & File Permissions

> **Level:** Beginner | **Track:** Linux System Administration (DevOps & Cloud Engineering)

## 🎯 Key Takeaways

### Part 1: Linux User Management
Linux-এ একাধিক User তৈরি, Password সেট, User Switch এবং Delete করার জন্য User Management ব্যবহার করা হয়।
* **User Creation (`useradd -m`):** নতুন ইউজার এবং তার জন্য Home Directory (`/home/<username>`) তৈরি করে।
* **Password Storage:** `passwd` কমান্ড দিয়ে পাসওয়ার্ড সেট করলে Linux সেটি `/etc/shadow` ফাইলে এনক্রিপ্টেড (password hash) হিসেবে সংরক্ষণ করে।
* **User Switching (`su` vs `su -`):**
  * `su rashed` → শুধু ইউজার সুইচ করে।
  * `su - rashed` → ইউজার সুইচ করার পাশাপাশি নতুন ইউজারের Login Environment এবং Home Directory লোড করে।
* **UID & GID Convention:**
  * `0` → Root User
  * `1–999` → System Users (সাধারণ convention)
  * `1000+` → Regular Users (সাধারণ convention)
  *(Distribution ও configuration অনুযায়ী UID range ভিন্ন হতে পারে।)*
* **User Deletion:** `sudo userdel rashed` শুধু অ্যাকাউন্ট ডিলিট করে (Home Directory থেকে যায়), আর `sudo userdel -r rashed` অ্যাকাউন্টের সাথে Home Directory ও Mail Spool-ও ডিলিট করে।

---

### Part 2: Linux Group Management
একাধিক ইউজারকে আলাদাভাবে পারমিশন না দিয়ে একটি Group-এ রেখে একসঙ্গে পারমিশন ম্যানেজ করা সহজ হয় (যেমন: ৫ জন Developer-এর জন্য একটি `developer` গ্রুপ)।
* **Append User (`usermod -aG`):** আগের গ্রুপ মেম্বারশিপ ঠিক রেখে নতুন Supplementary Group-এ ইউজার যোগ করতে `-aG` একসঙ্গে ব্যবহার করতে হয়।
* **Bulk Member Assignment (`gpasswd -M`):** একসাথে একাধিক ইউজারকে গ্রুপে সেট করা যায়, তবে এটি আগের মেম্বার লিস্ট Replace করে দিতে পারে।

---

### Part 3: Linux File Permissions
Linux-এ প্রতিটি File এবং Directory-এর জন্য ৩টি Category (**Owner**, **Group**, **Others**) এবং ৩ ধরনের Permission থাকে:
* **Read (`r`) = `4`** → ফাইলের কনটেন্ট পড়া যায়।
* **Write (`w`) = `2`** → ফাইলের কনটেন্ট পরিবর্তন করা যায়।
* **Execute (`x`) = `1`** → ফাইল রান করা যায় বা ডিরেক্টরিতে প্রবেশ করা যায়।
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

## 💻 Command Cheat-Sheet

| Command | Purpose / Description |
| :--- | :--- |
| `sudo useradd -m <user>` | নতুন ইউজার এবং তার Home Directory (`/home/<user>`) তৈরি করতে |
| `sudo passwd <user>` | ইউজারের পাসওয়ার্ড সেট বা পরিবর্তন করতে |
| `su <user>` / `su - <user>` | অন্য ইউজারে সুইচ করতে (`-` দিলে Login Environment লোড হয়) |
| `exit` | আগের ইউজারে ফিরে যেতে |
| `cat /etc/passwd` | সিস্টেমের সব ইউজার অ্যাকাউন্টের তথ্য দেখতে |
| `sudo cat /etc/shadow` | ইউজারদের পাসওয়ার্ড হ্যাশ দেখতে (Root only) |
| `sudo userdel -r <user>` | ইউজার এবং তার Home Directory ডিলিট করতে |
| `sudo groupadd <group>` | নতুন গ্রুপ তৈরি করতে |
| `sudo usermod -aG <group> <user>` | আগের গ্রুপ না হারিয়ে ইউজারকে নতুন গ্রুপে যোগ করতে |
| `sudo gpasswd -M u1,u2 <group>` | গ্রুপের মেম্বার লিস্ট একসাথে সেট করতে |
| `cat /etc/group` | সিস্টেমের সব গ্রুপের তথ্য দেখতে |
| `getent group <group>` | নির্দিষ্ট কোনো গ্রুপের তথ্য দেখতে |
| `id <user>` | ইউজারের UID, GID এবং Group Membership দেখতে |
| `groups <user>` | ইউজার কোন কোন গ্রুপে আছে তা দেখতে |
| `ls -l` | ফাইল ও ডিরেক্টরির পারমিশন এবং মালিকানা দেখতে |
| `chmod 755 <file>` | ফাইলের পারমিশন পরিবর্তন করতে (Change Mode) |
| `sudo chown <user>:<group> <file>` | ফাইলের Owner এবং Group একসাথে পরিবর্তন করতে |
| `sudo chgrp <group> <file>` | শুধু ফাইলের Group পরিবর্তন করতে |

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
* `rashed6,...` → Group Members

---

## 🧪 Practical Lab (Rocky Linux / Ubuntu VM)

```bash
# Step 1: Create User & Set Password
sudo useradd -m rashed5
sudo passwd rashed5

# Step 2: Create Group
sudo groupadd tester

# Step 3: Add User to Group
sudo usermod -aG tester rashed5

# Step 4: Verify User and Group
id rashed5
groups rashed5

# Step 5: Create a Test File
sudo touch /home/rashed5/test.txt

# Step 6: Change Owner and Group
sudo chown rashed5:tester /home/rashed5/test.txt

# Step 7: Change Permission (Owner: rw-, Group: r--, Others: ---)
sudo chmod 640 /home/rashed5/test.txt

# Step 8: Verify (Expected: -rw-r-----)
ls -l /home/rashed5/test.txt