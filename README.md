# Digital Diary with Lock

A secure, web-based digital diary application built with C++ backend and modern web frontend. Features user authentication, encrypted storage, and a beautiful responsive interface.

## Features 

- **Secure Authentication**: User registration and login with password hashing
- **Session Management**: Token-based session handling for security
- **CRUD Operations**: Create, read, update, and delete diary entries
- **Search Functionality**: Search through diary entries by keywords
- **Data Export**: Export diary entries in JSON format
- **Responsive Design**: Modern UI with Tailwind CSS
- **Database Integration**: Oracle Database backend with OCCI

## Tech Stack

### Backend
- **Language**: C++ 
- **Database**: Oracle Database with OCCI (Oracle C++ Call Interface)
- **Server**: Custom HTTP server using Winsock2
- **Security**: Password hashing with salt

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Custom styles with Tailwind CSS framework
- **JavaScript**: Vanilla JS for dynamic interactions
- **Icons**: Font Awesome icons

## Project Structure

```
digital-diary/
├── main.cpp              # Main server application
├── db.cpp               # Database operations
├── db.h                 # Database header file
├── build/               # Compiled executables
│   └── main.exe
├── public/              # Frontend assets
│   ├── index.html       # Main HTML page
│   ├── script.js        # Frontend JavaScript
│   ├── style.css        # Custom CSS styles
│   ├── Diary.png        # Favicon
│   └── diary_background.jpg # Background image
└── README.md           # This file
```

## Prerequisites

- **Windows OS** (uses Winsock2)
- **Oracle Database** (11g or higher)
- **Oracle Instant Client**
- **OCCI Libraries**
- **C++ Compiler** (Visual Studio or MinGW)

## Environment Variables

Set these environment variables for database connection:

```bash
DB_USER=your_oracle_username     # Default: system
DB_PASS=your_oracle_password     # Default: Oracle@123
DB_HOST=your_oracle_host         # Default: localhost:1521/orcl
```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd digital-diary
   ```

2. **Install Oracle Instant Client**
   - Download from Oracle website
   - Add to system PATH

3. **Configure Database**
   - Ensure Oracle Database is running
   - Set environment variables for connection

4. **Compile the application**
   ```bash
   nodemon --watch . --ext cpp,h,html --exec "cl /EHsc /std:c++17 main.cpp db.cpp /I \"C:\\Program Files\\Oracle\\instantclient_23_8\\sdk\\include\" /Fe:build\\main.exe /link /LIBPATH:\"C:\\Program Files\\Oracle\\instantclient_23_8\\sdk\\lib\\msvc\" oraocci23.lib oci.lib && build\\main.exe"
   ```
5. **Run the server**
   ```bash
   ./build/main.exe
   ```

6. **Access the application**
   - Open browser and navigate to `http://localhost:8080`

## API Endpoints

### Authentication
- `POST /login` - User login
- `POST /register` - User registration  
- `GET /logout` - User logout

### Diary Entries
- `POST /entry/create` - Create new entry
- `GET /entry/view` - View all entries
- `POST /entry/edit` - Edit existing entry
- `GET /entry/delete?id=<id>` - Delete entry
- `GET /entry/search?q=<keyword>` - Search entries
- `GET /entry/export` - Export all entries

### Static Files
- `GET /` - Main application page
- `GET /style.css` - CSS styles
- `GET /script.js` - JavaScript code
- `GET /Diary.png` - Favicon
- `GET /diary_background.jpg` - Background image

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR2(50) UNIQUE NOT NULL,
    password VARCHAR2(100) NOT NULL
);
```

### Entries Table
```sql
CREATE TABLE entries (
    id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id NUMBER NOT NULL,
    title VARCHAR2(200),
    content CLOB,
    entry_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Security Features

- **Password Hashing**: Passwords are hashed with salt before storage
- **Session Tokens**: 32-character hexadecimal session tokens
- **Input Validation**: Server-side validation for all inputs
- **HTML Escaping**: Prevents XSS attacks
- **SQL Injection Protection**: Parameterized queries
- **Content Length Validation**: Prevents buffer overflow attacks

## Usage

1. **Registration**: Create a new account with username and password
2. **Login**: Access your diary with credentials
3. **Create Entry**: Write new diary entries with title, content, and date
4. **View Entries**: Browse all your diary entries
5. **Edit/Delete**: Modify or remove existing entries
6. **Search**: Find specific entries using keywords
7. **Export**: Download your diary data in JSON format

## Development

### Code Structure

- **main.cpp**: HTTP server, routing, session management
- **db.cpp**: Database operations, CRUD functions
- **db.h**: Database interface definitions
- **public/**: Frontend assets and UI components

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source. Please check the license file for details.

## Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Verify Oracle Database is running
   - Check environment variables
   - Ensure OCCI libraries are installed

2. **Compilation Errors**
   - Install Oracle Instant Client
   - Add libraries to linker path
   - Check C++ compiler version

3. **Port Already in Use**
   - Change port in main.cpp (default: 8080)
   - Kill existing processes using the port

4. **Session Expired**
   - Clear browser cache and cookies
   - Restart the server application

## Support

For issues and questions:
- Check the troubleshooting section
- Review the code documentation
- Create an issue in the repository

---

**Note**: This application is designed for personal use and educational purposes. For production deployment, additional security measures and optimizations should be implemented.
