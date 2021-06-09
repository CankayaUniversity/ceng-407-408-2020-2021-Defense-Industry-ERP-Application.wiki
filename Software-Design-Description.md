###  1.1 Introduction

The Software Design Summary is a manual that will be used to facilitate the development of software by providing descriptions of how the software should be designed. Within the Software Design Summary are narrative and graphical documentation of the software design for the project including use case models, sequence diagrams, collaboration models, object behavior models, and other supporting requirement material.

### 1.2 Purpose

The purpose of Software Design Definitions is to outline the design views of the project and provide a full description of the system design. Software Design Definitions should describe the components required for the application and the structure of the software, as well as data and interfaces. The SDD should contain the necessary information for the software and framework to be designed to provide an explanation of the details.

### 1.3 Scope

This summary of the software design is for a full-level framework that will act as a final product for the use of a system that provides full functionality for construction. The framework focuses on this Software Design Summary. The emphasis is focused on creating the documents and changing the documents for this unique Software Design Definition. The method will be used separately and will consist mainly of an exterior of document interaction that abstracts interactions with documents and handling.

### 1.4 Definitions, Abbreviations, Acronyms

![SDD_tablo](https://user-images.githubusercontent.com/73291122/103476969-35b9c900-4dcb-11eb-9d5b-1a89fb93f1c5.png)

### 1.5 References

* [1]	IEEE Std 1016-2009, IEEE Standard for Information Technology—Systems Design—Software Design Descriptions
* [2]	Pressman, Roger S., Software Engineering “A Practitioner's Approach”, Fifth Edition, McGraw-Hill, 2000.

### 1.6 Overview

The primary objective of the ERP Application project is to assist the MCC of the Organization to make their job easy. With separate subsections, the Software Design Document is split into 11 sections. The Software Design Document parts are:

1. Introduction
2. Design Considerations 
3. Architecture
4. System Interfaces
5. User Interface Design 
6. Process Design
7. Database Design

 
## 2 Design Considerations

This section covers the main constraints of the Defense ERP Project, its possibilities and dependencies. The general activities and authorities of the users were mentioned and information about the general design of the project was provided.

### 2.1 Approach
By design, usability, user experience and correct process management are the main issues. Minimalized modern designs and colors are intended for the benefit of users.

### 2.2 Tools Used
The ERP program is directly drafted with Adobe Photoshop, the material and interface are drafted, customizable, Bootstrap and the hover effects it brings are available for the buttons with integrated Mock-Up and UI / UX components. Graphics and their providers are Illustrator designs integrated as HTML. Single page designs are organized within the framework of ASP.NET architecture with the helpers mentioned above.

### 2.3 Constraints

The limitations of the ERP system may vary due to the system being prepared for corporate purposes. Since the main issue of the restrictions will be for the correct management of the company's resources, visual-based warehouse control operations and density controls will be made based on user data, and as you can see in the sample interfaces, a decision mechanism will be created in this way that will be reflected in the technicians of the relevant field. Each user is authorized to perform data entry, data update and deletion operations according to their access authorization, in line with the system infrastructure. Admin has the authority to view, modify and delete all these directly remotely. Software restrictions, other than institutional controls, will be made based on the logic of working within the unit. According to the requirements of the institution, the warehouse clerk, test clerk, quality officer (hereinafter referred to as the technical staff) will have the authority to arrange the work in his unit. The human resources department, the accounting officer (hereinafter referred to as the officer) will have the authority to regulate the data in their units and their sub-units. Adminde has the authority to create an extra account. It is not possible to create an external membership for security reasons.

### 2.4 Assumptions and Dependencies

Each user has privileges in the ERP system with their own units. The system provides data to the decision-making structure in manpower, from person to person or from person to person, and the data provided according to this data and according to the work done is entered as a record within the institution and displayed institutionally.

_**Technical Staff**_
Production personnel, test personnel, first control personnel, quality control personnel, shipping personnel, warehouse personnel are gathered under this heading and each user who has access to the system updates the data in their unit.


_**Officer**_
People who have access to the system in the human resources employees, accounting employees, management and administrative employees group, see the performance and instant activity status in organizing the data in their field and in graphics and operation.
 

_**Admin**_
Admin is the only person who is responsible for performing user account transactions and has direct access to all data in the system. It is the user who sees all the performance, all the statistical data and the whole operation within the institution.

## 3    Architecture

### 3.1 Software Architecture

ERP software will have a database-centric and continuously changeable, updatable and viewable software architecture. Model - View - Controller structure of ASP.NET language and Razor structure basics directly offered by the language can be used in our project. Management of the software architecture to devices and access accounts will provide different access possibilities for basic users and update them in a common database. In this way, the process and ERP structure will be facilitated. In Figure 1, there is a software architecture for ERP.

![SDD_Figure1](https://user-images.githubusercontent.com/73291122/103476974-49652f80-4dcb-11eb-86f0-eaa249389b8f.png)

### 3.2 Hardware Architecture

The system will be hosted on a server belonging to the institution for data security, which is considered important by the sector, and will be included in a Windows-supported hosting provider. Failure conditions will be calculated and manual and automatic backups will be made regularly, and it will be suitable for speed and active use. In Figure 2, there is a hardware architecture for ERP.

## 4 System Interfaces

**_Server-Side_**

The server has the XTreme SSD package, 6C / 12T - E5-2620 v3 Core, 32 GB DDR4 (Max 768GB) RAM, 2 x 240 GB SSD Disk, RAID 1 - 5 - 10.

_**Client-Side**_

Devices that have an internet browser connection that meets the requirements of Google Firebase on the client side and can run JavaScript above HTML 3.0 are sufficient to use the system actively.

### 4.1 External System Interfaces

The external system interface will not be used for the ERP system, but there will be an unincorporated page path to be added on demand. 

## 5. User Interface Design

The Interface perspective provides the means for information designers, programmers, and testers to know how to use the resources supplied by a design topic correctly. The descriptions of external and internal interfaces not given in the SRS are included in this description. This point of view consists of a collection of screens' interface requirements.

### 5.1 Navigation

      A.  Admin Pages
           i.  Create New Account
                1.Success Message
                2.Failure Message
           ii.   Delete Account
                1.Success Message
                2.Failure Message
           iii. Update Account
                1.Success Message
                2.Failure Message

      B. Login Page
            a. Home Page
            b. Technical Page
               b.1. FirstQualifier Page
                   i.List Technical Page
                   ii.Add FirstQualifier Page
                       1.Success Message
                       2.Failure Message 
                  iii.Update FirstQualifier Page
                       1.Success Message
                       2.Failure Message 
                   iv. Delete FirstQualifier Page
                       1.Success Message
                       2. Failure Message 
                b.2. Warehouseman Page
                   i.List Technical Page
                   ii.Add Warehouseman Page
                       1.Success Message
                       2.Failure Message 
                   iii.Update Warehouseman Page
                       1.Success Message
                       2.Failure Message 
                    iv. Delete Warehouseman Page
                       1.Success Message
                       2. Failure Message 
                b.3. ProductionPlanOfficer,Tester,Qualifier Page
                     i.List Technical Page
                     ii.Add ProductionPlanOfficer,Tester,Qualifier Page 
                       1.Success Message
                       2.Failure Message
                    iii.Update ProductionPlanOfficer,Tester,Qualifier Page
                       1.Success Message
                       2.Failure Message 
                    iv. Delete ProductionPlanOfficer,Tester,Qualifier Page
                       1.Success Message
                       2. Failure Message 
                 b.4. Shipment Page
                    i.List Technical Page
                    ii.Add Shipment Page 
                        1.Success Message
                        2.Failure Message
                   iii.Update Shipment Page
                        1.Success Message
                        2.Failure Message 
                    iv. Delete Shipment Page
                       1.Success Message
                       2. Failure Message 
              c. Officer Page
                 c.1. HumanResource Page
                    i.List Technical Page and HumanResource Page
                    ii.Add HumanResource Page
                       1.Success Message
                       2.Failure Message 
                   iii.Update HumanResource Page
                       1.Success Message
                       2.Failure Message 
                   iv. Delete HumanResource Page
                       1.Success Message
                       2. Failure Message 
                  c.2. Accounting Page
                   i.List Technical Page and Accounting Page
                   ii.Add Accounting Page
                       1.Success Message
                       2.Failure Message 
                  iii.Update Accounting Page
                       1.Success Message
                       2.Failure Message 
                   iv. Delete Accounting Page
                       1.Success Message
                       2. Failure Message 


### 5.1.A Admin Page

![SDD_Figure2](https://user-images.githubusercontent.com/73291122/103476975-4c602000-4dcb-11eb-91b2-c2d303322270.png)

Figure 3 shows the admin page where users can log in by the administrator authorized to issue the accounts they need to log in. In addition to creating an account, this page can be performed for editing and deleting an account.

![SDD_Figure3](https://user-images.githubusercontent.com/73291122/103476983-597d0f00-4dcb-11eb-90ae-16656df3f2c5.png)

### 5.1.B Login Page

![SDD_LoginPage](https://user-images.githubusercontent.com/73291122/103476984-5e41c300-4dcb-11eb-83fc-f91eabbdcc66.png)
![SDD_Figure4](https://user-images.githubusercontent.com/73291122/103476985-639f0d80-4dcb-11eb-9cde-4cd05033b37a.png)

Figure 4 shows the login page for the accounts created by the Admin. It is the login page where the employees enter their username and password.

### 5.1.B.a – Home Page

![SDD_Figure5](https://user-images.githubusercontent.com/73291122/103476990-7285c000-4dcb-11eb-87cc-a88e0b10e8b6.png)

Figure 5 shows the home page for each user who can log in.

### 5.1.B.b Technical Page

### 5.1.B.b.1 FirstQualifier Page

![SDD_Figure6](https://user-images.githubusercontent.com/73291122/103476992-76194700-4dcb-11eb-98d4-b02281808150.png)

Figure 6 shows the registration page of the products sent to the company in the ERP system. Only those with first quality authorization are allowed to access this page.

### 5.1.B.b.2 Warehouseman Page

![SDD_Figure7](https://user-images.githubusercontent.com/73291122/103476994-79143780-4dcb-11eb-8e49-65ca82a0db81.png)

In Figure 7, the products entered from the first quality page are added to the warehouse page on this page. Detailed information for the warehouse page of the products is entered on this page. Only persons authorized to warehouseman can access this page.

### 5.1.B.b.3 ProductionPlanOfficer, Tester, Qualifier Page

![SDD_Figure8](https://user-images.githubusercontent.com/73291122/103476995-7c0f2800-4dcb-11eb-9c97-1712c656daab.png)

In Figure 8, a page to show the production status of the products is given. On this page, tester and qualifier have the authority to make changes in the "DURUM" section in the page only after processing. ProductionPlanOfficer officials also have the authority to make changes in the rest. 

### 5.1.B.b.4 Shipment Page

![SDD_Figure9](https://user-images.githubusercontent.com/73291122/103476996-7f0a1880-4dcb-11eb-9b0a-11b55e08f269.png)

The page for the products coming to the shipment stage is shown in Figure 9. Only those with shipment authorization can do this.

### 5.1.B.c Officer Page

### 5.1.B.c.1 HumanResource Page

![SDD_Figure10](https://user-images.githubusercontent.com/73291122/103476998-82050900-4dcb-11eb-884e-b2f13adfa9ce.png)

Figure 10 shows the page where people with human resources authority can log in and enter information.

### 5.1.B.c.2 Accounting Page

![sdd_figure11](https://user-images.githubusercontent.com/73291122/103477000-84fff980-4dcb-11eb-8a1f-7e3118f7d3b2.png)

Figure 11 shows the page where people with accounting authority can log in and enter information. 

## 5.2 Use Cases

ERP system; It will be used by tester, warehouseman, human resource, first qualifier, qualifier, admin, production planning officer, shipper and accountant. Different attributes are available for each user.

![SDD_UseCase1](https://user-images.githubusercontent.com/73291122/103477004-8df0cb00-4dcb-11eb-8536-9f610c66e907.png)

![SDD_UseCase2](https://user-images.githubusercontent.com/73291122/103477006-92b57f00-4dcb-11eb-83d6-cc931524c93d.png)

![SDD_UseCase3](https://user-images.githubusercontent.com/73291122/103477007-93e6ac00-4dcb-11eb-8553-42a42afaf61c.png)

# 6. UML Diagrams
## 6.1 Sequence Diagram

![SDD_Figure12](https://user-images.githubusercontent.com/73291122/103477011-9ea14100-4dcb-11eb-8550-12121b05dd2c.png)

## 6.2 Class Diagram

![SDD_Figure13](https://user-images.githubusercontent.com/73291122/103477019-ab259980-4dcb-11eb-8978-4294f55c9e16.png)

## 6.3 Activity Diagram

![DiagramActivity](https://user-images.githubusercontent.com/73291122/121404687-da38cc00-c964-11eb-9655-8d040de21bb5.png)

# 7  Database Design

## 7.1Tables

### 7.1.1 Admin Table

![Blank diagram (9)](https://user-images.githubusercontent.com/73291023/120755348-8e29f980-c516-11eb-8a44-073b21acdc76.jpeg)

### 7.1.2 Accounting Table

![accounting](https://user-images.githubusercontent.com/73291023/120755743-0d1f3200-c517-11eb-8ab7-5bc4a48ac5bd.jpeg)

### 7.1.3 FirstQuality Table

![firstq](https://user-images.githubusercontent.com/73291023/120756017-625b4380-c517-11eb-89b7-42d99990a0ca.jpeg)

### 7.1.4 HumanResources Table

![humanre](https://user-images.githubusercontent.com/73291023/120756333-ca118e80-c517-11eb-86ca-e13a315c13a5.jpeg)

### 7.1.5 Production Table

![production](https://user-images.githubusercontent.com/73291023/120756663-355b6080-c518-11eb-9805-4dc2f9bdf3a7.jpeg)

### 7.1.6 WareHouse Table

![warehouse](https://user-images.githubusercontent.com/73291023/120756867-794e6580-c518-11eb-946b-0059a0623fc0.jpeg)

### 7.1.7 Shipment

![Blank diagram (8)](https://user-images.githubusercontent.com/73291023/120755096-312e4380-c516-11eb-98fe-5338e0199a7d.jpeg)

### 7.1.8 RecordProduct Table

![recordproduct](https://user-images.githubusercontent.com/73291023/120757230-f11c9000-c518-11eb-89ed-c03fddd8c93a.jpeg)

## 7.2 Database Diagram

![image](https://user-images.githubusercontent.com/73291122/120685378-7025b000-c4a8-11eb-878f-0e74950eca6d.png)

## 7.3 ER Diagram

![SDD_Figure16](https://user-images.githubusercontent.com/73291122/103477051-e4f6a000-4dcb-11eb-8975-ea9241711f1a.png)
 