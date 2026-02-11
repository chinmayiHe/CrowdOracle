# CrowdOracle - Anonymous Crowd Detection Software

## Overview

CrowdOracle is a comprehensive IoT-based crowd detection and monitoring system that combines artificial intelligence, Internet of Things sensors, and real-time analytics to provide anonymous crowd counting and environmental monitoring. The system is designed to help organizations monitor occupancy, track environmental conditions, and maintain optimal capacity utilization while preserving privacy.

## Architecture

### Backend (Java Spring Boot)
The backend is built using Java Spring Boot and provides a robust REST API for handling crowd data. Key components include:

- **REST API Controllers**: Provide endpoints for managing crowd data with comprehensive response formatting
- **Data Persistence**: PostgreSQL database with JPA/Hibernate ORM for efficient data storage
- **DTOs and Entities**: Clean separation between data transfer objects and database entities
- **Business Logic Services**: Comprehensive service layer with validation and error handling
- **IoT Integration**: Serial communication support for Arduino sensors via jSerialComm library
- **Security**: Spring Security integration for API protection
- **Validation**: Comprehensive request validation with custom exception handling

### Frontend (Web Application)
The frontend is a modern web application built with HTML, CSS, and JavaScript that includes:

- **Real-time Camera Integration**: WebRTC-based camera feed with live object detection
- **AI-Powered Detection**: TensorFlow.js with COCO-SSD model for person detection
- **Dashboard Interface**: Real-time monitoring dashboard with capacity tracking
- **Environmental Monitoring**: Temperature and crowd count visualization
- **Responsive Design**: Mobile-friendly interface with Tailwind CSS
- **Configuration Management**: Persistent settings storage with localStorage
- **Activity Logging**: System event tracking and logging

### IoT Component (Arduino)
The IoT component uses Arduino hardware with:

- **DHT11 Sensor**: Temperature and humidity monitoring
- **Serial Communication**: USB-based data transmission to backend
- **LCD Display**: Local environmental feedback
- **Motor Control**: Automated motor control based on environmental conditions
- **JSON Data Format**: Structured data transmission compatible with backend API

## Key Features

### Real-time Monitoring
- Live camera feed with AI-powered person detection
- Real-time crowd counting with configurable confidence thresholds
- Environmental monitoring (temperature, humidity)
- Instantaneous data synchronization with backend

### Data Analytics
- Comprehensive statistical analysis of crowd patterns
- Historical data tracking and trend analysis
- Capacity utilization reports
- Performance metrics and monitoring

### Privacy-Focused
- Anonymous crowd detection without personal identification
- No facial recognition or biometric data collection
- Minimal data footprint focused on aggregate metrics
- Secure data transmission protocols

### IoT Integration
- Direct sensor integration with Arduino platform
- Automated environmental controls based on conditions
- Reliable serial communication protocols
- Fail-safe error handling for sensor malfunctions

### Scalable Architecture
- Cloud-ready deployment with containerization support
- RESTful API design for easy integration
- PostgreSQL database for reliable persistence
- Modular code structure for easy maintenance

## Technical Stack

### Backend Technologies
- **Java 21**: Modern Java platform with enhanced performance
- **Spring Boot 3.5.5**: Robust framework for enterprise applications
- **Spring Data JPA**: Simplified database operations
- **Spring Security**: Enterprise-grade security features
- **Hibernate**: Advanced ORM capabilities
- **PostgreSQL**: Reliable relational database
- **jSerialComm**: Serial communication with IoT devices
- **Maven**: Build automation and dependency management

### Frontend Technologies
- **HTML5**: Semantic markup and multimedia support
- **CSS3**: Responsive styling with Tailwind CSS
- **JavaScript ES6+**: Modern client-side scripting
- **TensorFlow.js**: Client-side machine learning
- **COCO-SSD Model**: Pre-trained object detection
- **WebRTC**: Real-time media streaming
- **Font Awesome**: Iconography and visual elements

### IoT Technologies
- **Arduino Uno**: Microcontroller platform
- **DHT11 Sensor**: Temperature and humidity sensing
- **LCD Display**: I2C-based local feedback
- **L298N Motor Driver**: Motor control capabilities
- **USB Serial Communication**: Data transmission protocol

## API Endpoints

The backend provides a comprehensive REST API with the following endpoints:

- `POST /api/crowd-data` - Save individual crowd data entry
- `POST /api/crowd-data/batch` - Save multiple crowd data entries
- `GET /api/crowd-data` - Retrieve all crowd data
- `GET /api/crowd-data/{id}` - Retrieve specific crowd data by ID
- `GET /api/crowd-data/temperature` - Filter by temperature range
- `GET /api/crowd-data/people` - Filter by people count range
- `GET /api/crowd-data/latest` - Get the most recent entry
- `GET /api/crowd-data/stats` - Get statistical summary
- `GET /api/serial/status` - Get serial connection status
- `POST /api/serial/reconnect` - Reconnect to serial device
- `GET /api/serial/ports` - List available serial ports

## Installation & Setup

### Backend Setup
1. Clone the repository
2. Install Java 21 and Maven
3. Set up PostgreSQL database
4. Update `application.properties` with database credentials
5. Run `mvn clean install` to build the project
6. Execute `mvn spring-boot:run` to start the server

### Frontend Setup
1. Navigate to the `frontend` directory
2. Serve the files using a local web server
3. Update the backend URL in settings if needed

### IoT Setup
1. Connect Arduino with DHT11 sensor and LCD display
2. Upload the Arduino sketch
3. Ensure proper serial port configuration in backend
4. Verify serial communication is established

## Project Strengths

### 1. Comprehensive IoT Integration
The system seamlessly integrates physical sensors with digital analytics, creating a complete monitoring ecosystem that bridges the physical and digital worlds.

### 2. Privacy-First Approach
Unlike traditional surveillance systems, CrowdOracle focuses on anonymous counting without capturing personally identifiable information, ensuring compliance with privacy regulations.

### 3. Real-time Processing
The combination of AI-powered detection and IoT sensors enables real-time monitoring and automated responses to environmental conditions.

### 4. Scalable Architecture
The modular design allows for easy scaling and adaptation to various use cases, from small venues to large facilities.

### 5. Comprehensive Analytics
Built-in statistical analysis and reporting capabilities provide valuable insights for operational optimization and planning.

### 6. Robust Error Handling
Comprehensive error handling and fail-safe mechanisms ensure system reliability even in challenging environments.

### 7. User-Friendly Interface
Modern, intuitive interface with real-time dashboards and configurable settings for different operational needs.

### 8. Cross-Platform Compatibility
The web-based frontend works across different devices and platforms, ensuring accessibility from anywhere.

## Use Cases

- **Venue Management**: Monitor capacity at events, theaters, and restaurants
- **Retail Analytics**: Track customer traffic patterns in stores
- **Facility Management**: Optimize space utilization in offices and buildings
- **Public Safety**: Monitor crowds in public spaces for safety compliance
- **Environmental Control**: Automated climate control based on occupancy

## Contributing

Contributions to the CrowdOracle project are welcome. Please follow standard GitHub contribution guidelines and submit pull requests for review.

## License

This project is licensed under the MIT License - see the LICENSE file for details.