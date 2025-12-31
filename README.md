# Gestion de Tournoi de Football / Football Tournament Management System

A comprehensive C++ application for managing football (soccer) tournaments. This system provides complete tournament organization capabilities including team management, referee assignments, venue coordination, match scheduling, and tournament standings.

## 📋 Description

This project is a command-line application that allows tournament organizers to efficiently manage all aspects of a football tournament. The system supports multi-phase tournament formats including group stages, elimination rounds, quarter-finals, semi-finals, and finals. The application features an interactive French-language menu system for easy navigation and data entry.

## ✨ Features

### Tournament Management
- **Tournament Configuration**: Set up tournament name, date, and maximum number of teams
- **Tournament Phases**: Support for multiple tournament phases:
  - Group stage (Phase de groupes)
  - Elimination rounds (Éliminatoires)
  - Quarter-finals (Quarts de finale)
  - Semi-finals (Demi-finales)
  - Finals (Finale)
- **Tournament Planning**: Automated planning and scheduling of tournament phases
- **Tournament Status Tracking**: Monitor tournament progress and completion status

### Team Management
- Add and register teams with detailed information (ID, name, number of players, city)
- View all registered teams
- Search teams by multiple criteria (ID, name, city, score, ranking)
- Automatic score calculation and ranking updates
- Track team performance throughout the tournament

### Referee Management
- Register referees with unique codes and names
- View all registered referees
- Record referee decisions and match actions
- Assign referees to matches

### Venue/Field Management
- Register football fields/stadiums with complete details (ID, name, city, owner, capacity)
- View all available venues
- Search venues by various criteria (ID, name, city, owner)
- Track venue assignments for matches

### Match Management
- Create matches for different tournament phases
- View all scheduled and completed matches
- Record match results and scores
- Assign teams, referees, and venues to matches
- Verify match prerequisites before starting

### Standings and Rankings
- Display current tournament standings
- Automatic ranking calculation based on match results
- Real-time score updates

## 🛠️ Technologies

- **Language**: C++20
- **Build System**: CMake (minimum version 3.29)
- **Standard Library**: STL (vectors, strings, memory management)

## 📦 Prerequisites

To build and run this project, you need:

- C++ compiler with C++20 support (GCC 10+, Clang 10+, MSVC 2019+, or equivalent)
- CMake 3.29 or higher
- Standard development tools (make, etc.)

## 🚀 Installation and Build

### Clone the Repository
```bash
git clone https://github.com/SalahKhadir/Gestion-Tournament.git
cd Gestion-Tournament
```

### Build with CMake
```bash
# Create build directory
mkdir build
cd build

# Configure the project
cmake ..

# Build the project
cmake --build .
```

### Alternative: Using IDE Build Directory
If you're using an IDE (like CLion) that has already configured the cmake-build-debug directory:
```bash
cd cmake-build-debug
# If using Ninja (default for many IDEs)
ninja
# Or if using Make
make
```

## 🎮 Usage

### Running the Application
After building, run the executable from the build directory:
```bash
# On Linux/macOS
./gestionTournoi

# On Windows
gestionTournoi.exe
```

### Main Menu Navigation
The application presents an interactive menu system in French:

1. **Création et configuration du tournoi** - Tournament creation and configuration
   - Configure tournament details
   - Add teams, referees, and venues
   - Plan tournament phases
   - Start the tournament

2. **Gestion des équipes** - Team management
   - Add new teams
   - View all teams
   - Search for specific teams

3. **Gestion des arbitres** - Referee management
   - Register new referees
   - View all referees
   - Record referee decisions

4. **Gestion des terrains** - Venue management
   - Add new venues
   - View all venues
   - Search for specific venues

5. **Gestion des matchs** - Match management
   - Create new matches
   - View all matches
   - Record match results

6. **Afficher le classement** - Display tournament standings

0. **Quitter** - Exit the application

### Typical Workflow

1. **Configure the Tournament**
   - Enter menu option 1 (Tournament creation)
   - Configure tournament name, date, and team limit
   - Add teams, referees, and venues
   - Plan tournament phases
   - Start the tournament

2. **Manage Matches**
   - Create matches for each phase
   - Assign teams, referees, and venues
   - Record match results as they complete

3. **View Standings**
   - Check tournament rankings at any time
   - Track team performance and scores

## 📁 Project Structure

```
Gestion-Tournament/
├── main.cpp           # Main application entry point with menu system
├── Tournoi.h/cpp      # Tournament class - main tournament management
├── Equipe.h/cpp       # Team class - team data and operations
├── Match.h/cpp        # Match class - match scheduling and results
├── Arbitre.h/cpp      # Referee class - referee management
├── Terrain.h/cpp      # Venue/Field class - venue management
├── CMakeLists.txt     # CMake build configuration
└── README.md          # This file
```

### Class Overview

- **Tournoi (Tournament)**: Central class managing the entire tournament, including teams, referees, venues, and matches
- **Equipe (Team)**: Represents a football team with properties like ID, name, players, city, score, and ranking
- **Match**: Represents a match between teams, including phase, assigned referee, venue, and scores
- **Arbitre (Referee)**: Represents a referee with code, name, and recorded decisions
- **Terrain (Field/Venue)**: Represents a playing field with location, capacity, and ownership information

## 🌍 Language

The application interface is in French, making it ideal for French-speaking tournament organizers. The code and comments use a mix of French naming conventions with English programming standards.

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is available for educational and personal use. Please check with the repository owner for specific licensing terms.

## 👤 Author

**Salah Khadir**
- GitHub: [@SalahKhadir](https://github.com/SalahKhadir)

## 🙏 Acknowledgments

This project demonstrates object-oriented programming concepts in C++ including:
- Class design and encapsulation
- Memory management with vectors and pointers
- Modular code organization
- Interactive console application development
- Tournament management algorithms

---

*This project is a practical implementation of a tournament management system, suitable for learning C++ programming and software design patterns.*
