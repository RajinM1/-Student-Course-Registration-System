# Student Course Registration System

A professional, robust, and interactive enterprise-style web application designed for managing student profiles, course registrations, administrative approvals, and feedback workflows. This system is built using **Java 17**, **Jakarta Servlet API 6.0**, **Jakarta Server Pages (JSP) 3.1**, and styled dynamically using **Tailwind CSS**.

The application utilizes a local flat-file system for persistence, highlighting key concepts of Object-Oriented Design (OOD), MVC architecture, and custom sorting algorithms.

---

## 🚀 Key Features

### 👨‍🎓 Student Portal
- **Secure Authentication**: Session-based login using Student ID and password.
- **Interactive Dashboard**: Quick access to enrollment statistics and registered courses.
- **Course Enrollment**: Browse available courses by category (Undergraduate/Postgraduate IT & Business) and submit registration requests.
- **Registration Queue**: Handles enrollment requests through a FIFO queue for administrator approval.
- **Course Management**: Drop registered courses dynamically to free up capacity.
- **Profile Customization**: Self-service profile updates (Name, Email, Phone, Gender, District, and Password).
- **Feedback Loop**: Submit text reviews and suggestions directly to the administration.

### 👮‍♂️ Administrator Portal
- **Secure Admin Panel**: Dedicated administrative interface with credentials validation.
- **Student Management**: Full CRUD capabilities to add new students or remove existing records.
- **Course Management**: Add new courses, adjust course capacities, edit titles, or remove courses from the curriculum.
- **Queue Processing**: Approve or reject pending registration requests individually or process the entire queue in batches.
- **Chronological Enrollment Tracking**: View students registered in specific courses, sorted chronologically by registration timestamp using a custom-implemented **Insertion Sort** algorithm.
- **Feedback Monitor**: View all student-submitted feedback and reviews.

---

## 🛠️ Technology Stack & Requirements

- **Java Development Kit**: JDK 17 or higher
- **Enterprise Web Specifications**: Jakarta EE 10 (Servlet API 6.0, JSP API 3.1, JSTL 3.0)
- **Build Automation**: Apache Maven 3.8+
- **Frontend Frameworks**: Tailwind CSS (via CDN), Font Awesome Icons
- **Application Server**: Apache Tomcat 10.x+ *(Note: Tomcat 9 or older is unsupported due to the `jakarta.*` namespace migration)*

---

## 📂 Project Architecture

The codebase adheres strictly to the **Model-View-Controller (MVC)** design pattern:

```text
Student-Registration-System/
├── pom.xml                               # Maven build configuration and Jakarta dependencies
├── src/
│   └── main/
│       ├── java/                         # Backend Source Code
│       │   ├── listener/
│       │   │   └── AppContextListener.java# Servlet Context setup & RegistrationService initialization
│       │   ├── model/
│       │   │   ├── Admin.java            # Admin validation and registration queue logic
│       │   │   ├── Course.java           # Course fields, capacity management, and student registries
│       │   │   ├── CourseDetails.java    # Course catalog and category definitions
│       │   │   ├── Feedback.java         # Feedback model
│       │   │   └── Student.java          # Student entity with registration list
│       │   ├── service/
│       │   │   ├── FileService.java      # Flat-file persistence, load/save operations
│       │   │   └── RegistrationService.java# Business facade coordinating models and servlets
│       │   └── servlet/
│       │       ├── AdminServlet.java     # Controls admin interactions and dashboard pages
│       │       ├── CourseServlet.java    # Handles course listing and registrations
│       │       └── StudentServlet.java   # Processes student updates and feedback
│       ├── resources/
│       │   └── META-INF/
│       │       └── data/                 # Database flat files (.txt)
│       │           ├── admins.txt
│       │           ├── courses.txt
│       │           ├── feedback.txt
│       │           ├── registrations.txt
│       │           └── students.txt
│       └── webapp/                       # Presentation Layer
│           ├── WEB-INF/
│           │   └── web.xml               # Servlet and Listener registration mappings
│           ├── admin/                    # Admin JSP dashboard and controls
│           ├── course/                   # Course registration pages
│           ├── student/                  # Student profile management and dashboards
│           └── index.jsp                 # Portal landing page
```

---

## ⚙️ Configuration & Setup

### 1. Configure Data Directory
The application persists data to text files. Before building, you must update the database directory path to match your local file system:

1. Open [FileService.java](file:///d:/ai%20models/Student-Registration-System--05.24/src/main/java/service/FileService.java).
2. Locate the static directory variable on line 12:
   ```java
   private static final String DATA_DIR = "C:\\Users\\HP\\Desktop\\StudentCourseRegistrationSystem\\src\\main\\resources\\META-INF\\data";
   ```
3. Change it to the absolute path of your workspace's data folder:
   ```java
   private static final String DATA_DIR = "D:\\ai models\\Student-Registration-System--05.24\\src\\main\\resources\\META-INF\\data";
   ```

### 2. Build the Application
Compile and package the codebase using Maven:
```bash
mvn clean package
```
This generates the deployable web archive file at `target/StudentCourseRegistrationSystem.war`.

### 3. Deployment
1. Copy the generated `StudentCourseRegistrationSystem.war` file.
2. Deploy it into the `webapps/` folder of your Apache Tomcat 10.x+ server.
3. Access the portal in your browser at:
   ```text
   http://localhost:8080/StudentCourseRegistrationSystem/
   ```

---

## 💾 File Database Schema Specifications

The database consists of structured comma-separated value (CSV) text files:

- **students.txt**: `StudentId,Name,PhoneNumber,Email,Gender,District,Password`
- **courses.txt**: `CourseCode,Title,Capacity`
- **registrations.txt**: `StudentId,CourseCode,Status,Timestamp`
- **feedback.txt**: `StudentId,FeedbackText,Timestamp`
- **admins.txt**: `AdminId,Password`
