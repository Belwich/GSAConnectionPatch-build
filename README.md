# 🛠️ GSAConnectionPatch `v1.0.3`
**Universal DEB Build (`armv7` / `armv7s` / `arm64`) for iOS 9.0 – 12.x**

*Fixes the December 2026 App Store & Apple ID sign-in connection error on legacy iOS devices.*  
*Исправляет ошибку подключения к серверам App Store и Apple ID (декабрь 2026) на старых устройствах iOS.*

---

## 🇬🇧 English Documentation

### 📌 Overview & Root Cause
In December 2026, Apple's Grand Slam Authentication (`GSA`) servers started terminating network sockets immediately after the initial authentication handshake. On devices running **iOS 9–12**, subsequent requests from `akd` and `itunesstored` attempted to reuse the closed connection, resulting in:
> *"Verification Failed. There was an error connecting to the Apple ID server."*

**GSAConnectionPatch** hooks `NSURLSession` initialization inside the **`akd`** and **`itunesstored`** system daemons to enforce fresh connections, restoring full App Store, iTunes Store, and Apple ID sign-in functionality.

### 📱 Device & OS Compatibility

| Architecture | Supported Devices | iOS Versions |
| :--- | :--- | :--- |
| **`armv7`** *(32-bit)* | iPhone 4S, iPad 2, iPad 3, iPad mini 1, iPod touch 5 | iOS 9.0 – 9.3.6 |
| **`armv7s`** *(32-bit)* | **iPad 4** *(Verified)*, iPhone 5, iPhone 5c | iOS 9.0 – 10.3.4 |
| **`arm64`** *(64-bit)* | iPhone 5s – X, iPad Air 1/2, iPad mini 2–4, iPad Pro | iOS 9.0 – 12.x+ |

* **Required Dependency:** `mobilesubstrate` (Cydia Substrate / Substitute)

### 🚀 Installation Guide
1. Download **`com.podpod123.gsaconnectionpatch_1.0.3_iphoneos-arm.deb`** from the **[Releases](../../releases)** section.
2. Open the `.deb` file in **Filza**, **Zebra**, or **Cydia** and tap **Install**.
3. Perform a **Respring** (restart SpringBoard).

> [!IMPORTANT]
> **For iOS 9 – 10 Users:** This patch resolves the `GSA` socket drop, but for full App Store access on iOS 10 you must also have **`StoreAuthFix`** (v1.4+) and up-to-date root certificates installed (e.g., from `tlsroot.litten.ca`).

---

## 🇷🇺 Описание на русском языке

### 📌 В чём проблема и как работает твик
В декабре 2026 года серверы аутентификации Apple (`GSA` / Grand Slam Authentication) начали принудительно закрывать сетевой сокет сразу после первого этапа запроса. На устройствах под управлением **iOS 9–12** системные службы `akd` и `itunesstored` пытались отправить следующий запрос в уже закрытое соединение, из-за чего при входе в App Store, iTunes Store или iCloud возникала ошибка:
> *«Сбой проверки. Произошла ошибка подключения к серверу Apple ID»*

**GSAConnectionPatch** перехватывает создание сетевых сессий `NSURLSession` внутри системных демонов **`akd`** и **`itunesstored`**, запрещая повторное использование закрытых сокетов и полностью восстанавливая вход в аккаунт Apple ID и App Store.

### 📱 Совместимость с устройствами и iOS

| Архитектура | Поддерживаемые устройства | Версии iOS |
| :--- | :--- | :--- |
| **`armv7`** *(32-bit)* | iPhone 4S, iPad 2, iPad 3, iPad mini 1, iPod touch 5 | iOS 9.0 – 9.3.6 |
| **`armv7s`** *(32-bit)* | **iPad 4** *(Проверено лично)*, iPhone 5, iPhone 5c | iOS 9.0 – 10.3.4 |
| **`arm64`** *(64-bit)* | iPhone 5s – X, iPad Air 1/2, iPad mini 2–4, iPad Pro | iOS 9.0 – 12.x+ |

* **Обязательная зависимость:** `mobilesubstrate` (Cydia Substrate / Substitute)

### 🚀 Инструкция по установке
1. Скачайте готовый пакет **`com.podpod123.gsaconnectionpatch_1.0.3_iphoneos-arm.deb`** из раздела **[Releases](../../releases)**.
2. Откройте `.deb`-файл в **Filza**, **Zebra** или **Cydia** и нажмите **«Установить»**.
3. Сделайте **Respring** (перезапуск SpringBoard).

> [!IMPORTANT]
> **Важно для пользователей iOS 9 – 10:** Твик устраняет разрыв соединения `GSA`, но для полноценной работы самого магазина на iOS 10 у вас также должны быть установлены **`StoreAuthFix`** (v1.4+) и актуальные корневые сертификаты (например, с `tlsroot.litten.ca`).

---

## 🤝 Credits / Авторство
* **Original Tweak Source (`Tweak.x`):** Pod (`podpod123`)
* **Universal `.deb` Packaging & GitHub Actions Build:** Belwich
