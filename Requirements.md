**# ReturnWise – Project Requirements**

**## 1. Problem Statement**
1. People forget product return/exchange dates?
2. Don't remeber warrenty expiry dates?
3. Struggle to fing old invoice details?
4. Status of refund?
5. Purchase information missed in thousands of emails, apps, and physical documents.
**Solution:**
**ReturnWise** aims to solve these problems by providing a centralized platform where users can manage their purchases, store invoices, track return deadlines, monitor warranties and keep track of refunds. 


**## 2. Target Users** - Who will use Return wise?
**1. Frequently online shoppers:** need to track multiple return deadlines
**2. Electronic and home appliances buyers:** need to manage product warranties and invoices
**3. Customer purchasing from multiple retailers:** need to maintain purchase information from different stores in one place
**4. Organize purchase invoice and warranty details:** need to maintain records of invoices, warranties and refunds for future reference


**## 3. Problems Faced by Users**- What difficulties do they face
**Problem**                         **Example**
**1. Forgotten deadlines**           User missed the return window
**2. Last invoice**                  User can't find the invoice for warranty claim
**3. Warranty expiry**               User forgets when the warranty ends
**4. Refund delays**                 User doesn't follow up on pending refunds
**5. Scattered information**         Purchase details are spread across diff platforms


**## 4. Core Features**
**1. User registration and login:** Allow users to create accounts and securely access the application.
**2. Purchase registration:** Allow users to add and manage thei purchase details.
**3. Invoice storage:** Allow users to upload and access purchase invoices.
**4. Return deadline tracking:** Display return deadlines and eligibilty information.
**5. Warranty tracking:** Maintain warranty start dates, expiry dates and status.
**6. Refund tracking:** Allow users to record and monitor refund statuses
**7. Purchase history:** Display all registered purchases and their related information.


**## 5. Version 1.0 Scope**
**### 5.1 Features Included**
1. User registration and login
2. Add view, update and delete purchases
3. Store purchase details such as product name, price, seller and purchase date.
4. Upload and access purchase invoices
5. Track return deadlines
6. Maintain warranty information and expiry dates
7. Record and update refund statuses
8. View purchase history

**### 5.2 Features Excluded**
The following features will not be included in the intial release, can be considered for future versions: 
1. Automatic invoice data extraction.
2. Automatic return-policy detection.
3. Automated email or notificatin remainders.
4. Automatic refund delay detection.
5. Hosehold or shared purchase management


**## 6. Future Enhancements**
**1. OCR- based invoice data extraction:** Automatically extract product and purchase details from uploaded invoices.
**2. Automatic return-policy detection:** Identify applicable return polices based on retailer and product information.
**3. Automated warranty remainders:** Notify users before theri product warranties expire.
**4. Refund delay detection:** Identify refunds that have been pending longer that expected.
**5. Household purchase management:** Allow multiple family members to manage and track purchases together.


## 7. Technical Requirements and Technology Stack
The following technologies will be used to develop ReturnWise.

| Component | Technology | Purpose |
|---|---|---|
| Backend | C# | Core application development |
| Framework | ASP.NET Core Web API | Build REST APIs |
| ORM | Entity Framework Core | Database operations and data access |
| Database | PostgreSQL | Store application data |
| Authentication | JWT | Secure user authentication |
| API Testing | Postman | Test API endpoints |
| Unit Testing | xUnit | Test application logic |
| Mocking | Moq | Mock dependencies during testing |
| Version Control | Git and GitHub | Manage source code and collaboration |
| Containerization | Docker | Package and run the application |
| Frontend (planned) | React | Build the user interface |

### Architecture

ReturnWise will follow a layered architecture to maintain separation of concerns:

- **API Layer:** Handles HTTPs requests and responses.
- **Application Layer:** Contains business logic and application services.
- **Domain Layer:** Contains core entities and business rules.
- **Infrastructure Layer:** Handles database access and external dependencies.

### Development Approach
- Follow clean coding principles and separation of concerns.
- Use dependency injection.
- Implement repository and service patterns where appropriate.
- Maintain unit and integration tests.
- Use Git for version control and feature-based development.


**## 8. Non-Functional Requirements**
**1. Security:** User authentication and password storage must be secure.
**2. Authorization:** Users must only be able to access their own purchase information.
**3. Validation:** Invalid or incomplete input must be handled appropriately.
**4. Error Handling:** The application must provide meaningful error responses.
**5. Maintainability:** Code should follow a clean and organized structure.
**6. Testability:** Application functionality should be covered by unit and integration tests.
**7. Reliability:** Database operations should maintain data consistency and integrity.
