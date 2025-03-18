Welcome to the SHAPE wiki!


Step 1:
npx create-expo-app@latest ConaApp --template typescript

Step 2:
# After project generation, add these libraries:
cd ConaApp; npm install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs axios react-native-safe-area-context react-native-screens @react-native-async-storage/async-storage

Step 3:
npm i --save-dev @types/react

npm i --save-dev expo 
npx expo start
npm install -g expo-cli


API Authentication: 

POST /api/auth/login
{
  "username": "user@example.com",
  "password": "password123"
}
Response:

{
  "token": "eyJhbGciOiJIUzI1NiIs..."
}

Use Token in Protected Endpoints:
POST /api/analyze
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
{
  "ingredients": ["spinach", "olive oil"],
  "healthGoal": "heart_health"
}
