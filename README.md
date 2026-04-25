

# 🍽️ RecipeFinder

A native Android application for discovering, managing, and organizing your favorite recipes. Built with Java and powered by Firebase for authentication and cloud storage.

## ✨ Features

- **User Authentication** - Secure login and registration with Firebase Auth
- **Browse Recipes** - Explore a collection of recipes in an intuitive interface
- **Recipe Details** - View comprehensive recipe information including ingredients and instructions
- **Add & Edit Recipes** - Create and modify your own recipes
- **My Recipes** - Personal collection to manage your contributed recipes
- **Profile Management** - Customize and manage your user profile
- **Image Loading** - Efficient image handling with Picasso library
- **Material Design UI** - Modern, clean interface with bottom navigation

## 📱 Screenshots

*Add your app screenshots here*

## 🛠️ Tech Stack

- **Language:** Java
- **Min SDK:** 24 (Android 7.0)
- **Target SDK:** 34
- **Architecture:** MVVM with Navigation Component
- **Backend:** Firebase
  - Firebase Authentication
  - Cloud Firestore
- **UI Components:**
  - Material Design Components
  - RecyclerView & CardView
  - View Binding
  - Navigation Component
- **Image Loading:** Picasso
- **Build Tool:** Gradle 8.2.0

## 📦 Installation

### Prerequisites

- Android Studio (Arctic Fox or later recommended)
- JDK 8 or higher
- Android SDK 24+
- Firebase project setup

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/RecipeFinder.git
   cd RecipeFinder
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned repository

3. **Setup Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Add an Android app with package name: `com.example.recipefinder`
   - Download `google-services.json` and place it in the `app/` directory
   - Enable Firebase Authentication (Email/Password)
   - Create a Cloud Firestore database

4. **Build and Run**
   ```bash
   ./gradlew assembleDebug
   ```
   Or use Android Studio's Run button (Shift + F10)

## 📂 Project Structure

```
app/src/main/java/com/example/recipefinder/
├── ui/
│   ├── home/              # Home fragment and ViewModel
│   ├── dashboard/         # Dashboard fragment and ViewModel
│   └── notifications/     # Notifications fragment and ViewModel
├── LoginActivity.java     # User authentication
├── RegisterActivity.java  # User registration
├── MainActivity.java      # Main app container
├── MyRecipes.java         # User's recipe collection
├── ProfileActivity.java   # User profile management
├── RecipeAdapter.java     # RecyclerView adapter
├── RecipeDetailActivity.java  # Recipe details view
├── EditRecipeActivity.java    # Recipe editing
└── RecipeModel.java       # Data model
```

## 🔧 Configuration

### Firebase Setup

1. Enable **Email/Password Authentication** in Firebase Console
2. Create a **Cloud Firestore** database in production mode
3. Set up Firestore security rules:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /recipes/{recipe} {
         allow read: if true;
         allow write: if request.auth != null;
       }
     }
   }
   ```



## 📱 Supported Devices

- Android 7.0 (Nougat) and above
- Mobile phones and tablets


