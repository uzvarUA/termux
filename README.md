# termux
**Termux** — це безкоштовний емулятор термінала для Android, який дозволяє використовувати інтерфейс командного рядка Linux прямо на вашому смартфоні або планшеті.

---

### 🔹 Основні особливості Termux:

* **Повноцінне Linux-середовище** — працює з пакетами з `APT`, схожими на Debian/Ubuntu.
* **Немає потреби у root-доступі** — працює без рутування пристрою.
* **Можливість встановлювати пакети** — наприклад, `git`, `python`, `nodejs`, `curl`, `nmap`, `ssh`, `tor`, `proxychains`, тощо.
* **Підтримка редакторів** — `vim`, `nano`, `emacs`, `neovim`.
* **Можна запускати скрипти** на Bash, Python, Node.js тощо.

---

### 🔹 Що можна робити в Termux:

* Програмувати прямо з Android (на Python, C, C++, JavaScript…)
* Виконувати OSINT, pentest, або мережевий аналіз
* Клонувати та запускати GitHub-репозиторії
* Підключатися до віддалених серверів через `ssh`
* Створювати боти або автоматизувати задачі

---

### 🔹 Приклад простих команд у Termux:

```bash
pkg update && pkg upgrade       # оновлення системи
pkg install git python          # встановлення git і python
git clone https://github.com/...  # клонування репозиторію
python script.py                # запуск Python-скрипта
```

---

### 📦 Як встановити Termux:

* Не з Google Play! Завантаж краще з офіційного джерела:
  🔗 [https://f-droid.org/en/packages/com.termux/](https://f-droid.org/en/packages/com.termux/)

---
Виконувати **OSINT (Open Source Intelligence)** у **Termux** цілком реально. Termux — це як "кишеньковий Kali Linux", де можна запускати різні скрипти та інструменти для збору відкритої інформації.

---

## 🔍 Що потрібно для OSINT у Termux:

### 🔹 1. **Оновлення системи:**

```bash
pkg update && pkg upgrade
```

### 🔹 2. **Встановлення основних утиліт:**

```bash
pkg install git python curl wget php nmap
```

### 🔹 3. **Встановлення OSINT-інструментів із GitHub:**

Ось декілька популярних:

---

## 🛠️ Приклади OSINT-інструментів:

### 🔸 **1. Sherlock** — пошук акаунтів за нікнеймом:

```bash
pkg install python
git clone https://github.com/sherlock-project/sherlock
cd sherlock
pip install -r requirements.txt
python3 sherlock username
```

---

### 🔸 **2. PhoneInfoga** — OSINT за номером телефону:

```bash
pkg install git python
git clone https://github.com/sundowndev/PhoneInfoga
cd PhoneInfoga
python3 -m pip install -r requirements.txt
python3 phoneinfoga.py -n +380991234567
```

---

### 🔸 **3. theHarvester** — збір email, доменів, IP:

```bash
git clone https://github.com/laramies/theHarvester.git
cd theHarvester
pkg install python
pip install -r requirements.txt
python3 theHarvester.py -d example.com -b google
```

---

### 🔸 **4. IP-Tracer** — знаходження IP:

```bash
git clone https://github.com/rajkumardusad/IP-Tracer.git
cd IP-Tracer
chmod +x install
./install
ip-tracer
```

---

### 🔸 **5. Instaloader** — завантаження Instagram-профілів (тільки публічних):

```bash
pip install instaloader
instaloader username
```

---

## 📡 Корисні пакети:

* `whois` — інформація про домени:

  ```bash
  pkg install whois
  whois google.com
  ```
* `nmap` — сканер портів:

  ```bash
  pkg install nmap
  nmap example.com
  ```
* `tor` + `proxychains` — для анонімності.

---

## 🧠 Порада:

Хочеш автоматизувати OSINT? Створи скрипт або використовуй фреймворки на Python/Bash.

---

🔐 **Застереження:** OSINT повинен використовуватися лише в легальних цілях — наприклад, розслідування, дослідження, журналістика, кібербезпека.

---

