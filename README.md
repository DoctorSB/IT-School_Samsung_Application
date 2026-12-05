# Notice — мессенджер на Android

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

Финальный проект [IT-школы Samsung](https://innovationcampus.ru/itschool/) (2021). Приложение-мессенджер: регистрация, список пользователей и личные чаты в реальном времени.

## Возможности

- регистрация и вход по email и паролю (Firebase Authentication);
- профиль с аватаркой и статусом, аватар хранится в Firebase Storage;
- список всех пользователей приложения;
- личный чат с обновлением сообщений в реальном времени (Firebase Realtime Database);
- настройки профиля и выход из аккаунта.

## Стек

- **Java**, Android SDK (minSdk 16, targetSdk 30)
- **Firebase**: Auth, Realtime Database, Storage
- Material Components, ConstraintLayout
- Picasso — загрузка изображений, CircleImageView — круглые аватары, SDP — адаптивные размеры

## Структура

```
app/src/main/java/com/example/notice/
├── Activity/     # экраны: Main, Login, Registration, Home, Chat, Setting
├── Adapter/      # адаптеры RecyclerView для пользователей и сообщений
└── ModelClass/   # модели Users и Messages
```

## Запуск

1. Откройте проект в Android Studio.
2. Создайте свой проект в [Firebase Console](https://console.firebase.google.com), включите Authentication (Email/Password), Realtime Database и Storage.
3. Замените `app/google-services.json` на файл своего проекта.
4. Соберите и запустите приложение на эмуляторе или устройстве.
