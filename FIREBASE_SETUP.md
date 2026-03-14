# Firebase Setup Instructions for Translator App

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Add project"** or **"Create a project"**
3. Enter a project name (e.g., "Translator App")
4. Click **Continue**
5. (Optional) Enable Google Analytics
6. Click **Create project**

## Step 2: Add a Web App to Firebase

1. In Firebase Console, click the **Web** icon (`</>`)
2. Register your app with a nickname (e.g., "Translator Web")
3. **Copy the Firebase configuration** - you'll need this!
4. Click **Continue to Console**

## Step 3: Enable Authentication

1. In Firebase Console, go to **Build** → **Authentication**
2. Click **Get started**
3. Click **Email/Password** provider
4. Toggle **Enable** 
5. Click **Save**

## Step 4: Create Firestore Database

1. In Firebase Console, go to **Build** → **Firestore Database**
2. Click **Create database**
3. Choose **Start in test mode** (for development)
4. Select a location closest to your users
5. Click **Enable**

## Step 5: Set Firestore Security Rules

1. In Firestore Database, go to **Rules** tab
2. Replace the rules with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      
      // History subcollection - only owner can access
      match /history/{historyId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

3. Click **Publish**

## Step 6: Update Your Code

Open `lib/main.dart` and replace the `firebaseOptions` with YOUR config:

```dart
final FirebaseOptions firebaseOptions = const FirebaseOptions(
  apiKey: 'YOUR_ACTUAL_API_KEY',
  appId: '1:YOUR_APP_ID:web:YOUR_APP_ID',
  messagingSenderId: 'YOUR_SENDER_ID',
  projectId: 'YOUR_PROJECT_ID',
  authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
  storageBucket: 'YOUR_PROJECT_ID.appspot.com',
);
```

**Your config will look something like:**
```dart
final FirebaseOptions firebaseOptions = const FirebaseOptions(
  apiKey: 'AIzaSyDxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  appId: '1:123456789:web:abc123def456',
  messagingSenderId: '123456789',
  projectId: 'translator-app-12345',
  authDomain: 'translator-app-12345.firebaseapp.com',
  storageBucket: 'translator-app-12345.appspot.com',
);
```

## Step 7: Run the App

```bash
flutter run -d chrome
```

## Features Enabled

✅ **Login Page** - Email/Password authentication
✅ **Register Page** - Create new account with name, email, password
✅ **Forgot Password** - UI ready (non-functional as requested)
✅ **User-specific History** - Each user sees only their own translations
✅ **Logout** - Sign out from Settings or Home page
✅ **Profile Display** - Shows user name/email in Settings

## Firestore Data Structure

```
users/
  {userId}/
    - name: string
    - email: string
    - createdAt: timestamp
    - uid: string
    
    history/
      {autoId}/
        - original: string
        - translated: string
        - fromLang: string
        - toLang: string
        - timestamp: timestamp
```

## Security

- Each user can ONLY access their own data
- History is stored under `users/{userId}/history/`
- Firestore rules prevent unauthorized access
- Authentication required for all data operations

## Troubleshooting

**Error: FirebaseException: No Firebase App**
→ Make sure you updated `firebaseOptions` in `lib/main.dart`

**Error: Permission denied**
→ Check Firestore security rules are published correctly

**Error: User not found**
→ Make sure Authentication is enabled in Firebase Console

**App compiles but auth doesn't work**
→ Verify Email/Password provider is enabled in Authentication
