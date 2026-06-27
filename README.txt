Use these two files directly:
- controller_single.html for phones/supervisors
- display_single.html for projector

If status says Firebase blocked:
Firebase Console > Firestore Database > Rules:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
Then click Publish.
