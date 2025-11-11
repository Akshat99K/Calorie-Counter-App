# Calorie-Counter-App
Built using Kotlin, Jetpack Compose, and MVVM, this app helps users track daily calorie intake by scanning barcodes via Google ML Kit or adding items manually. It fetches nutrition data from Edamam/Nutritionix APIs and uses Room, Coroutines, and Flow for offline access and real-time updates.

Tech Stack:-
Language: Kotlin
Architecture: MVVM (Model–View–ViewModel)
UI Framework: Jetpack Compose
Database: Room
Asynchronous Tasks: Coroutines, Flow
Barcode Scanning: Google ML Kit
API Integration: Edamam / Nutritionix API

Features:-
Offline Access: Uses Room Database to store meals locally, allowing users to view data without internet.
Reactive UI Updates: Built with Kotlin Coroutines and Flow for smooth and responsive interactions.
Modern UI: Designed using Jetpack Compose with calorie goals, progress bars, and meal-wise breakdowns.
Search Functionality: Users can manually search and add food items if barcodes aren’t available.
API Integration: Fetches nutritional data from external APIs like Edamam or Nutritionix.
