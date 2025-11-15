# My Book Catalog

A modern Android application that displays a curated collection of books with detailed information viewing capabilities.

## 📱 Features

- **Book List Display**: Browse through a collection of 10 diverse books
- **Detailed Book View**: Tap on any book to view comprehensive details including:
  - Title and Author
  - Full Description
  - Publication Year
  - Genre
  - Rating (out of 5.0)
- **Modern UI**: Clean, card-based design with Material Design principles
- **Smooth Navigation**: Back navigation support from detail view

## 📚 Current Book Collection

The app features a diverse collection of books across various genres:

1. **The Last Ember** - Historical Thriller
2. **Quantum Mirage** - Science Fiction  
3. **Roots & Wings** - Literary Fiction
4. **The Mind Sculptor** - Psychology / Non-Fiction
5. **Inkbound: Chronicles of the Lost Library** - Fantasy / Adventure
6. **Startup Savage** - Business / Entrepreneurship
7. **Beneath Crimson Skies** - Historical Fiction / WWII
8. **The Art of Stillness** - Self-Help / Mindfulness
9. **Neon Ghosts** - Urban Fantasy / Mystery
10. **Eat Green, Live Clean** - Health / Wellness

## 🏗️ Architecture

The app follows Android development best practices with a clean, modular structure:

### Core Components

- **MainActivity**: Entry point displaying the book list using RecyclerView
- **BookDetailActivity**: Displays detailed information for selected books
- **BookAdapter**: RecyclerView adapter for binding book data to list items
- **Book Model**: Data model class implementing Parcelable for data passing

### Key Technologies Used

- **RecyclerView**: For efficient list display
- **Parcelable Interface**: For passing Book objects between activities
- **ConstraintLayout**: For responsive UI layouts
- **CardView**: For modern card-based list items
- **Intent System**: For navigation between activities

## 📂 Project Structure

```
app/
├── src/main/
│   ├── java/com/example/mybookcatalog/
│   │   ├── MainActivity.java
│   │   ├── BookDetailActivity.java
│   │   ├── BookAdapter.java
│   │   └── Book.java
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_main.xml
│   │   │   ├── activity_book_detail.xml
│   │   │   └── item_book.xml
│   │   └── values/
│   │       └── strings.xml
│   └── AndroidManifest.xml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Android Studio (latest version recommended)
- Android SDK (API level 21+)
- Java 8 or higher

### Installation

1. Clone or download this project
2. Open the project in Android Studio
3. Sync the project with Gradle files
4. Run the app on an emulator or physical device

### Build and Run

```bash
# Using Android Studio
1. Click Run > Run 'app'
2. Select target device (emulator or physical)
3. The app will build and launch automatically

# Using Command Line
./gradlew assembleDebug
./gradlew installDebug
```

## 🔧 Technical Details

### Data Model

The `Book` class implements `Parcelable` to enable efficient data passing between activities:

```java
public class Book implements Parcelable {
    private String title;
    private String author;
    private String description;
    private int year;
    private String genre;
    private double rating;
    // ... getters, setters, and Parcelable implementation
}
```

### UI Components

- **RecyclerView with LinearLayoutManager**: For efficient scrolling
- **Custom ViewHolder Pattern**: For optimal performance
- **Click Listeners**: For navigation to detail views
- **Material Design Components**: For consistent styling

### Navigation Flow

1. **MainActivity** → Displays book list
2. **User taps book** → Intent created with Book object
3. **BookDetailActivity** → Receives Book object and displays details
4. **Back navigation** → Returns to MainActivity

## 🎨 UI/UX Features

- **Card-based Layout**: Each book displayed in an elevated card
- **Consistent Typography**: Clear hierarchy with title, author, and genre
- **Smooth Transitions**: Material Design navigation patterns
- **Responsive Design**: Adapts to different screen sizes
- **Accessibility**: Proper content descriptions and semantic markup

## 📱 Screenshots

*(Add screenshots when available)*

- Book list view with card-based layout
- Book detail view with comprehensive information
- Navigation between screens

## 🔮 Future Enhancements

Potential features for future versions:

- **Search Functionality**: Filter books by title, author, or genre
- **Favorites System**: Mark and save favorite books
- **Book Categories**: Organize books by genre
- **Rating System**: User ratings and reviews
- **Book Covers**: Add cover images for visual appeal
- **Data Persistence**: Save user preferences and favorites
- **Network Integration**: Fetch books from external APIs

## 🐛 Known Issues

- No known issues at this time

## 📄 License

This project is for educational purposes as part of mobile application development coursework.

## 👨‍💻 Author

Developed as part of mobile application development studies.

## 📞 Support

For questions or issues related to this project, please refer to the course materials or contact the development team.

---

**Note**: This is a demonstration project showcasing Android development fundamentals including RecyclerView, Activities, Intents, and Material Design principles.
