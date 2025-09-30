# WhatsApp Clone Setup Instructions

## 🔧 Required Setup for Production

### 1. ImgBB Setup (For Images)
1. Go to [imgbb.com/api](https://api.imgbb.com/)
2. Create free account
3. Get your API key
4. Replace `7c9b2e8f8a8c8d8e8f8g8h8i8j8k8l8m` in `FreeStorageService.kt` with your real key

### 2. GitHub Setup (For Videos/Documents)
1. Create GitHub account
2. Create public repository named `media-storage`
3. Go to Settings → Developer settings → Personal access tokens
4. Generate token with `repo` permissions
5. Replace `ghp_demo123456789abcdef` in `FreeStorageService.kt` with your real token
6. Replace `whatsappclone` with your GitHub username

### 3. Firebase Setup
1. Go to [Firebase Console](https://console.firebase.google.com)
2. Select your project `sumo-415bf`
3. Enable these services:
   - **Authentication** → Phone
   - **Realtime Database** → Create database
   - **Cloud Messaging** → Enable

### 4. Firebase Database Rules
```json
{
  "rules": {
    "messages": {
      "$chatId": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    },
    "chats": {
      "$chatId": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    },
    "users": {
      "$userId": {
        ".read": "auth != null",
        ".write": "$userId == auth.uid"
      }
    }
  }
}
```

## 🚀 Storage Costs
- **ImgBB**: FREE (32MB per image, unlimited uploads)
- **GitHub**: FREE (Unlimited storage for public repos)
- **Firebase Database**: FREE (1GB storage, 10GB bandwidth/month)
- **Firebase Auth**: FREE (10K phone verifications/month)

## ✅ Ready to Use!
After setup, your WhatsApp clone will have:
- Real-time messaging
- Image sharing via ImgBB
- Video/document sharing via GitHub
- Phone authentication
- Push notifications
- **ZERO monthly costs!**