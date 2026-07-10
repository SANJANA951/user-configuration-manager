# 🛠️ User Configuration Manager (Python)

A simple Python project that demonstrates how to manage user configuration settings using dictionaries and functions. This project was built as part of my Python learning journey.

## 📌 Features

* ➕ Add a new setting
* ✏️ Update an existing setting
* 🗑️ Delete a setting
* 👀 View all current settings
* ✅ Automatic validation for duplicate and missing settings
* 🔤 Case-insensitive setting names

## 📂 Project Structure

```text
user-configuration-manager/
│
├── main.py
├── README.md
```

## 🚀 Technologies Used

* Python 3

## 📖 Functions

### `add_setting(settings, setting)`

Adds a new setting to the configuration.

### `update_setting(settings, setting)`

Updates the value of an existing setting.

### `delete_setting(settings, key)`

Removes a setting from the configuration.

### `view_settings(settings)`

Displays all saved user settings in a readable format.

## 💻 Example

```python
settings = {
    "theme": "dark",
    "volume": "high"
}

print(view_settings(settings))
```

**Output**

```text
Current User Settings:
Theme: dark
Volume: high
```

## 🎯 Learning Objectives

This project helped me practice:

* Python Functions
* Dictionaries
* Tuples
* String Manipulation
* Conditional Statements
* Loops
* CRUD Operations (Create, Read, Update, Delete)

## 📚 About

This repository is part of my Python practice and learning journey. It contains beginner-friendly exercises focused on building a strong foundation in Python programming.

## 👩‍💻 Author

**Sanjana Saroj**

GitHub: https://github.com/SANJANA951/user-configuration-manager

---

⭐ If you found this project helpful, feel free to star the repository!

