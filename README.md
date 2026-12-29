# Abinesh Social starter

This is an early, text-only test app for the Firebase project `abinesh-256-social`.

## Included
- Email/password sign-up and login
- Signed-in text posts
- Public read-only community feed
- Firestore rules limiting post creation to the signed-in author

## Before deploying
1. In Firebase Console, enable Authentication > Email/Password.
2. Create Cloud Firestore.
3. In Firestore > Rules, paste the contents of `firestore.rules` and publish.
4. Add your hosting domain to Authentication > Settings > Authorized domains.
5. Deploy with Firebase CLI from this folder using `firebase deploy`.

## Important limitations
This is a starter, not a production-ready social network. It has no image/video uploads, likes, comments, direct messages, user blocking, moderation dashboard, or abuse-report workflow. Posts are publicly readable. Test privately first and arrange an adult's help with public launch, billing, moderation, privacy, and security review. Do not put service-account private keys in this project.
