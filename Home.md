# SSIS Package Documentation

## Project Overview

This SSIS package project transforms employee data from one database to another, performs various calculations, and handles errors appropriately. The package consists of two main data flow tasks and an event handler for logging errors.

## Source Database

### Database: `70-461`

#### Table: `tblemployee`

| Column Name          | Data Type   | Description                       |
|----------------------|-------------|-----------------------------------|
| EmployeeNumber       | int         | Employee identifier               |
| EmployeeFirstName    | varchar(50) | Employee's first name             |
| EmployeeMiddleName   | varchar(50) | Employee's middle name (nullable) |
| EmployeeLastName     | varchar(50) | Employee's last name              |
| EmployeeGovernmentID | char(10)    | Government ID of the employee     |
| DateOfBirth          | date        | Employee's date of birth          |
| Department           | varchar(19) | Employee's department (nullable)  |

## Intermediate Database

### Database: `source_database`

#### Table: `employee_info`

| Column Name          | Data Type   | Description                       |
|----------------------|-------------|-----------------------------------|
| EmployeeFirstName    | varchar(50) | Employee's first name             |
| EmployeeMiddleName   | varchar(50) | Employee's middle name (nullable) |
| EmployeeLastName     | varchar(50) | Employee's last name              |
| DateOfBirth          | nvarchar(10)| Employee's date of birth          |
| Salary               | int         | Calculated salary                 |

## Destination Database

### Database: `destination_database`

#### Table: `Transformed_Employee_Info`

| Column Name          | Data Type   | Description                       |
|----------------------|-------------|-----------------------------------|
| Salary               | int         | Calculated salary                 |
| Full_Name            | varchar(152)| Concatenated full name            |
| Age                  | int         | Calculated age from DOB           |
| Salary_Grade         | varchar(2)  | Assigned salary grade             |

#### Table: `LogError`

| Column Name          | Data Type   | Description                       |
|----------------------|-------------|-----------------------------------|
| id                   | int         | Primary key, auto-incremented     |
| Package_Name         | varchar(50) | Name of the SSIS package          |
| Error_Messages       | varchar(max)| Detailed error message            |

## Data Flow Tasks

### Data Flow Task 1: Salary Calculation

![0](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/6f062e14-61c0-44ee-b44c-458481a2d5ac)

1. **Source:**

   - Table: `tblemployee` from the database `70-461`
   
   ![Employee Data Retrieval]

![1](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/e59c0fc3-cd3f-40eb-bca4-d0220c4ece2a)

2. **Derived Column Transformation: Salary Calculation**
   - Expression: `EmployeeNumber * 1000`
   
   ![Salary Calculation]

![2](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/7420df7d-f7d4-476e-8b37-d1f910b6a1a7)

3. **Destination:**
   - Table: `employee_info` in the database `source_database`
   
   ![Loading into Source]

![3](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/88653cfc-f2c0-4314-84b9-b634d4c412d8)

### Data Flow Task 2: Transformations and Loading

![4](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/c0c88307-c16e-4c96-9728-5d124727f2f4)

1. **Source:**
   - Table: `employee_info` from the database `source_database`
   
   ![Extracting Data From Source]

![5](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/5d67cb45-f118-46e0-8278-72374d243429)

2. **Derived Column Transformation: Full Name Calculation**
   - Expression: `(DT_STR,50,1252)(EmployeeFirstName + " " + (ISNULL(EmployeeMiddleName) ? "" : EmployeeMiddleName + " ") + EmployeeLastName)`
   
   ![Full_Name Calculation]

![6](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/3e4b7483-b4e0-4958-99d4-767fa224a747)

3. **Derived Column Transformation: Age Calculation**
   - Expression: `(DT_I4)((DATEDIFF("DD",(DT_DBTIMESTAMP)DateOfBirth,GETDATE()) / 365.25))`
   
   ![Age Calculation]

![7](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/6afcee52-c576-497c-82ee-f7be046372b7)

4. **Derived Column Transformation: Salary Grade Calculation**
   - Expression: `(DT_STR,2,1252)(Salary > 1000000 ? "A" : Salary > 500000 ? "B" : Salary > 250000 ? "C" : "D")`
   
   ![Salary_Grade Calculation]

![8](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/67a89013-d04c-4f66-8e2a-969fc8eeea63)

5. **Destination:**
   - Table: `Transformed_Employee_Info` in the database `destination_database`
   
   ![Destination Loading]

![9](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/f47ae62d-90e0-48a8-89d5-dcee346d12b2)

## Control Flow

The control flow integrates both data flow tasks and ensures they are executed sequentially.

![Control Flow]

![10](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/26b7667a-bf95-4a19-8428-bca0bc0332a2)

## Event Handler

### OnError Event Handler

This event handler captures errors during package execution and logs them into the `LogError` table in the `destination_database`.

1. **Execute SQL Task: Log Error**
   - SQL Command: `insert into LogError(Package_Name,Error_Messages) values(?,?)`
   - Parameters:
     - `Package_Name`: System variable `System::PackageName`
     - `Error_Messages`: System variable `System::ErrorDescription`
   
   ![Error Handling]

![11](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/b5b98757-1cf5-4a43-826a-c9e23c456431)

![12](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/4eea9db8-a2b5-414f-a5a5-b1bea7f2fbf1)

![13](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/6669469b-4389-4806-909f-5aaf6c3645dd)

## Expressions Used in Derived Column Transformations

### Data Flow Task 1: Salary Calculation
- **Expression:** `EmployeeNumber * 1000`

### Data Flow Task 2: Full Name Calculation
- **Expression:** `(DT_STR,50,1252)(EmployeeFirstName + " " + (ISNULL(EmployeeMiddleName) ? "" : EmployeeMiddleName + " ") + EmployeeLastName)`

### Data Flow Task 2: Age Calculation
- **Expression:** `(DT_I4)((DATEDIFF("DD",(DT_DBTIMESTAMP)DateOfBirth,GETDATE()) / 365.25))`

### Data Flow Task 2: Salary Grade Calculation
- **Expression:** `(DT_STR,2,1252)(Salary > 1000000 ? "A" : Salary > 500000 ? "B" : Salary > 250000 ? "C" : "D")`

## Creating the SSIS Catalog on SSMS

1. **Create the SSISDB Catalog:**
   - Right-click on `Integration Services Catalogs` in Object Explorer.
   - Select `Create Catalog`.

   ![Create Catalog]

![1](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/59ee68ab-ff62-4bc6-a335-1d2b23ea63ac)

2. **Enter Password for Catalog:**
   - Ensure `Enable CLR Integration` is checked.
   - Provide a strong password for the encryption key.
   - Click `OK`.

   ![Enter Password]

![2](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/ac7ffbd0-b43f-4e8f-8449-207f6886efe0)

3. **Verify SSISDB Catalog:**
   - Ensure that the `SSISDB` node appears under `Integration Services Catalogs` and under `Databases`.

   ![Verify SSISDB]

![3](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/7720051c-34c9-42a7-afc5-895b46f71bde)

## Building the SSIS Package

1. **Open SQL Server Data Tools (SSDT) or Visual Studio:**
   - Open your SSIS project in Visual Studio.

2. **Build the Project:**
   - Click on `Build` in the menu.
   - Select `Build Solution`.

3. **Check Output:**
   - Ensure there are no build errors in the `Output` window.

   ![Build Solution] ![Check Output]

![4](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/9bd8f83d-04d2-43e1-9d9d-9233c751e454)


## Deploying the SSIS Package

1. **Create a Deployment File:**
   - Right-click on the project in Solution Explorer.
   - Select `Deploy`.

   ![Create Deployment File]

![4](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/06b77ef3-195c-4fdb-b81c-8c25012015d1)

2. **Deployment Wizard - Select Deployment Target:**
   - Choose `SSIS in SQL Server` and click `Next`.

   ![Select Deployment Target]

![5](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/602e51dd-94be-4d37-9db3-35012220dc02)

3. **Deployment Wizard - Select Destination:**
   - Enter the server name and path where the project will be located in the SSISDB catalog.

   ![Select Destination]

![6](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/84de8256-ef23-4338-8514-a1d170c7b01e)

4. **Deployment Wizard - Review:**
   - Review your selections and click `Deploy`.

   ![Review Deployment]

![7](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/65ca7c72-e1a2-4fa7-af2e-99079d20c58c)

5. **Deployment Wizard - Results:**
   - Ensure all steps are passed and click `Close`.

   ![Deployment Results]

![8](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/a28bb253-9273-4bd1-a106-5d5362a93324)

## Verifying the Tables Before Execution

1. **Check `employee_info` Table:**
   - Ensure there is no data in the `employee_info` table in the `source_database`.

   ![Check Employee Info Table]

![9](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/d1dcf4e5-667f-4069-b31e-fcef5329646e)

2. **Check `Transformed_Employee_Info` or `LogError` Table:**
   - Ensure there is no data in the `Transformed_Employee_Info` table in the `destination_database`.

   ![Check Transformed Employee Info Table]

![10](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/cd0276ec-48ce-4dd4-ba40-1480d322563d)

## Executing the SSIS Package

1. **Execute the Package:**
   - Navigate to your deployed package in SSMS.
   - Right-click on the package and select `Execute`.

   ![Execute Package]

![11](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/82bfef26-1baa-44bb-bada-96400a36b744)

2. **Configure Connection Managers:**
   - Ensure the connection managers are correctly configured.
   - Click `OK` to start the execution.

3. **Start Execution:**
   - Confirm the execution start in the dialog box.

   ![Start Execution] ![Configure Connection Managers]

![12](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/60bbadd0-29b1-4dbb-acac-5f5e33255322)

## Viewing Execution Reports

1. **Open Overview Report:**
   - Upon execution start, choose to open the Overview Report.

   ![Open Overview Report]

![13](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/12e88cd1-7145-483e-909b-79e2536b0082)

2. **Monitor Execution Progress:**
   - View the execution progress and details in the Overview Report.

   ![Monitor Execution Progress]

![14](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/b7d8a1dc-bbb0-4a44-acd8-e77dc48f4099)

## Verifying the Results

1. **Verify `employee_info` Table:**
   - After the `Source Loading` task completes, verify the data in the `employee_info` table.

   ![Verify Employee Info Table]

![15](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/4fd26190-4b66-4f1e-b776-96305554b6d9)

2. **Verify `Transformed_Employee_Info` and `LogError` Tables:**
   - Upon completion of the SSIS package, verify the data in the `Transformed_Employee_Info` and `LogError` tables.

   ![Verify Transformed Employee Info and LogError Table]

![16](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/99dd3a54-36b8-4fa9-982b-524bdc0b4cc6)

![17](https://github.com/Engr-M-A-Malik/SSIS/assets/174581545/c9fd6846-ba06-402f-b121-46aaa9150645)

## Conclusion

By following these steps, you have successfully created, deployed, and executed an SSIS package, moving data from a source database to a destination database while performing various transformations. You have also set up error handling and logged any issues encountered during the package execution. This documentation provides a comprehensive guide to managing your SSIS package lifecycle, from development to monitoring execution results in SQL Server Management Studio (SSMS).


