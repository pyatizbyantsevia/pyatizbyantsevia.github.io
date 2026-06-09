---
title: "Some"
date: 2026-05-13 12:00:00 +0300
# last_modified_at: 2025-08-24 15:30:00 +0300
tags: [new]
description: >-
  Some
---

## Как использовать внешние библиотеки в пайплайнах и либе

### Grab

### Можно поставить плагин
например JRedis Notifier. Нам в classpath приедут все его зависимости и можно пользоваться его классами.

вот прям можно
```
import com.google.gson.Gson

def gson = new Gson()
```

### Per job secret
