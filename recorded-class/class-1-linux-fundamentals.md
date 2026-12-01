# Class 01: Linux Fundamentals, Distributions & Architecture

## 🎯 Key Takeaways

### ১. Linux কী এবং কেন এটি সার্ভারের ভাষা?
* **Linux:** এটি একটি ওপেন-সোর্স অপারেটিং সিস্টেম, যা মূলত **সার্ভারের ভাষা (Language of Servers)** হিসেবে পরিচিত। এর মাধ্যমে আমরা সার্ভারের সাথে সরাসরি যোগাযোগ ও সার্ভার পরিচালনা করতে পারি।
* **সার্ভার অপারেশনের ৩টি স্তর (3 Layers of Working in Linux):**
  1. **Navigation (অবস্থান নির্ণয়):** সার্ভারে আপনি কোথায় আছেন এবং ডিরেক্টরি পরিবর্তন করা (যেমন: `pwd`, `cd`, `ls`)।
  2. **Observation (পর্যবেক্ষণ):** সার্ভারের ভেতরে কী ঘটছে তা দেখা—ফাইলের ভেতরের লেখা, লগ, বা রানিং প্রসেস চেক করা (যেমন: `cat`, `top`, `ps`, `df -h`)।
  3. **Action (কার্যক্রম সম্পাদন):** সার্ভারের ফাইল বা সিস্টেমে পরিবর্তন আনা—ফাইল তৈরি, এডিট, ডিলিট, পারমিশন পরিবর্তন বা সার্ভিস রিস্টার্ট করা (যেমন: `mkdir`, `touch`, `rm`, `chmod`, `systemctl`)।

---

### ২. অপারেটিং সিস্টেমের সংক্ষিপ্ত ইতিহাস (Evolution of Operating Systems)
* **UNIX (১৯৬৯):** AT&T Bell Labs-এর কেন থম্পসন (Ken Thompson) উদ্ভাবন করেন। এটি CLI-ভিত্তিক, অত্যন্ত সুরক্ষিত (Highly Secured), বাণিজ্যিক (Commercial) ও মালিকানাধীন (Proprietorship) OS।
* **Windows (১৯৮৫):** বিল গেটস ও পল অ্যালেনের নেতৃত্বে Microsoft তৈরি করে। সাধারণ ইউজারদের জন্য সহজ GUI নিয়ে আসে; এটি বাণিজ্যিক ও মাঝারি মানের সুরক্ষিত (Moderately Secured)।
* **Linux (১৯৯১):** লিনাস টরভাল্ডস (Linus Torvalds) UNIX-এর মূলনীতির ওপর ভিত্তি করে এটি তৈরি করেন। এটি সম্পূর্ণ ফ্রি, ওপেন-সোর্স এবং অত্যন্ত সুরক্ষিত হওয়ায় ক্লাউড ও সার্ভারে সবচেয়ে বেশি ব্যবহৃত হয়।
* **OS X / macOS (২০০১):** স্টিভ জবস ও Apple UNIX-এর মূলনীতির ওপর ভিত্তি করে এই পেইড (Paid) ও অত্যন্ত সুরক্ষিত OS তৈরি করে।

---

### ৩. Linux Distributions Overview (ডিস্ট্রো ফ্যামিলি)
মূল Linux Kernel-এর সাথে GNU tools এবং প্যাকেজ ম্যানেজার যুক্ত হয়ে একেকটি পূর্ণাঙ্গ **Linux Distribution** তৈরি হয়।

* **Debian ফ্যামিলি (`.deb` প্যাকেজ | `apt` ম্যানেজার):**
  * **Debian:** অত্যন্ত স্থিতিশীল (Rock-solid stability) সার্ভার OS এবং অন্যান্য ডিস্ট্রোর মূল ভিত্তি (Mother Distro)।
  * **Ubuntu:** ক্লাউড সার্ভার (AWS, Azure, GCP), DevOps ওয়ার্কলোড এবং বিগিনারদের জন্য সবচেয়ে জনপ্রিয়।
  * **Linux Mint:** Windows থেকে আসা ইউজারদের জন্য সহজ ও পরিচিত ডেস্কটপ ইন্টারফেসসমৃদ্ধ ডিস্ট্রো।
  * **Kali Linux:** Cybersecurity, Penetration Testing ও Ethical Hacking-এর ৬০০+ প্রি-ইনস্টলড টুলসহ বিশেষায়িত ডিস্ট্রো।
* **Red Hat / RPM ফ্যামিলি (`.rpm` প্যাকেজ | `dnf` / `yum` ম্যানেজার):**
  * **Red Hat (RHEL):** কর্পোরেট ডেটা সেন্টার ও প্রোডাকশন সার্ভারের জন্য এন্টারপ্রাইজ-গ্রেড বাণিজ্যিক লিনাক্স।
  * **Fedora:** Red Hat-এর কমিউনিটি-স্পন্সরড ডিস্ট্রো, যেখানে সবার আগে লেটেস্ট ফিচার ও কার্নেল আপডেট আসে।
  * **CentOS:** ঐতিহ্যগতভাবে RHEL-এর ফ্রি কমিউনিটি ক্লোন হিসেবে সার্ভারে ব্যবহৃত হতো (বর্তমানে Rocky Linux ও AlmaLinux এর বিকল্প হিসেবে ব্যবহৃত হচ্ছে)।
* **Arch ফ্যামিলি (`.pkg.tar.zst` প্যাকেজ | `pacman` ম্যানেজার):**
  * **Arch Linux:** অ্যাডভান্সড ইউজারদের জন্য লাইটওয়েট ও রোলিং-রিলিজ (Rolling Release) ডিস্ট্রো, যা পুরোপুরি কাস্টমাইজ করা যায়।
  * **Manjaro:** Arch Linux-ভিত্তিক ইউজার-ফ্রেন্ডলি ডিস্ট্রো, যাতে গ্রাফিক্যাল ইনস্টলার ও প্রি-কনফিগারড ডেস্কটপ থাকে।

---

### ৪. Kernel কী এবং Linux Architecture ("ASK Hard")
* **Kernel:** OS একটি সফটওয়্যার, আর **Kernel** হলো সেই অপারেটিং সিস্টেমের মূল কোর বা হৃদপিণ্ড। এটি **Hardware এবং Software-এর মধ্যে সরাসরি যোগাযোগ (Communication)** স্থাপন করে—যেমন মেমোরি ম্যানেজমেন্ট, প্রসেস শিডিউলিং ও ডিভাইস ড্রাইভার নিয়ন্ত্রণ।
* **Linux Architecture-এর ৪টি স্তর (ভেতর থেকে বাইরে):**
  মনে রাখার সহজ সূত্র: **"ASK Hard"** (Applications → Shell → Kernel → Hardware)
  1. **Hardware (ভৌত যন্ত্রাংশ):** একেবারে ভেতরের স্তর (CPU, RAM, Hard Disk/SSD, Network Card)।
  2. **Kernel (মূল কোর):** Hardware-এর ঠিক বাইরের স্তর; সরাসরি হার্ডওয়্যারকে নিয়ন্ত্রণ করে।
  3. **Shell (অনুবাদক/ইন্টারফেস):** ইউজারের কমান্ড গ্রহণ করে Kernel-কে বুঝিয়ে দেয় এবং আউটপুট ফিরিয়ে আনে (যেমন: Bash, Zsh)।
  4. **Applications & Utilities (সফটওয়্যার ও টুলস):** সবচেয়ে বাইরের স্তর, যেখানে ইউজার সরাসরি কাজ করে (যেমন: ব্রাউজার, এডিটর এবং `ssh`, `find`, `grep`, `awk`-এর মতো ইউটিলিটি টুলস)।

---

## 💻 Command Cheat-Sheet

### ক. সার্ভার অপারেশনের ৩ স্তরের বেসিক কমান্ড
| Layer | Command | Description / Purpose |
| :--- | :--- | :--- |
| **1. Navigation** | `pwd` | বর্তমানে কোন ডিরেক্টরিতে (Print Working Directory) আছেন তা দেখতে |
| **1. Navigation** | `ls -la` / `cd <dir>` | ফাইল তালিকা দেখতে এবং ডিরেক্টরি পরিবর্তন করতে |
| **2. Observation** | `cat /etc/os-release` | কোন Linux Distribution ব্যবহৃত হচ্ছে তা দেখতে |
| **2. Observation** | `uname -a` / `uname -r` | Linux Kernel ভার্সন এবং সিস্টেম আর্কিটেকচার দেখতে |
| **2. Observation** | `top` / `free -h` | সার্ভারে রানিং প্রসেস এবং RAM ব্যবহার পর্যবেক্ষণ করতে |
| **3. Action** | `mkdir <dir>` / `touch <file>` | নতুন ফোল্ডার বা খালি ফাইল তৈরি করতে |

### খ. ডিস্ট্রিবিউশন অনুযায়ী প্যাকেজ ম্যানেজমেন্ট
| Distro Family | Distros | OS Info Check | Update & Install Package |
| :--- | :--- | :--- | :--- |
| **Debian-based** | Debian, Ubuntu, Linux Mint, Kali Linux | `cat /etc/os-release` | `sudo apt update && sudo apt install <pkg>` |
| **RHEL-based** | Red Hat, Fedora, CentOS | `cat /etc/redhat-release` | `sudo dnf update && sudo dnf install <pkg>` |
| **Arch-based** | Arch Linux, Manjaro | `uname -r` | `sudo pacman -Syu <pkg>` |

```bash
# বর্তমানে কোন Linux Distribution ব্যবহৃত হচ্ছে তা চেক করার কমান্ড
cat /etc/os-release

# Linux Kernel ভার্সন এবং আর্কিটেকচার চেক করার কমান্ড
uname -a

# বর্তমান ডিরেক্টরি চেক করার কমান্ড (Navigation)
pwd