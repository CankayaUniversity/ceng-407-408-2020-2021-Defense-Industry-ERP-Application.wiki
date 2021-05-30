# 1-	INTRODUCTION
## 1.1-	Version Control

![image](https://user-images.githubusercontent.com/73291122/115109807-aa7ed080-9f80-11eb-8d29-57955a98fef9.png)


## 1.2-	Overview

In this document, we will control the interfaces and paste that we have specified in the SRS and SDD documents for our project. We will test the feasibility of things that we had planned in the first stage.
## 1.3-	Scope

This document aims to explain how to take control of our project, test our system, and how our test case will be.

## 1.4-	Terminology

![image](https://user-images.githubusercontent.com/73291122/115109816-c4201800-9f80-11eb-9cb4-26785b416213.png)

# 2-	FEATURES TO BE TESTED

This section provides a list of the main features to be tested and a brief description of these lists. The main features have been added at the end of the document as the Test Design Specification.

## 2.1- Graphical User Interface (GUI)

Our project includes a graphical interface component. This section includes the pages in our project, namely; It includes testing the first quality, warehouse, production planning, accounting, human resources, quality, test stages and the pages within these stages.
## 2.2- Admin Mode

Admin performs user creation so that other users can login. Admin has the authority to add users, edit users, add capabilities for each user and delete users when necessary. It basically tests the list of button and user information.
## 2.3- User Mode

Since our users are created by admin, admin gives certain abilities for each user. Depending on these capabilities, it includes buttons that enable users to view pages, upload and edit content.

# 3-	ITEM PASS/FAIL CRITERIA

-	100% of the test cases are executed.
-	98% of the test cases passed.
-	All High and Medium Priority test cases passed.

# 4-	REFERENCES

[1] Group9_SRS_VS1, April 3,2021
[2] Group9_SDD_VS1, April 3,2021

# 5-	TEST DESIGN SPECIFICATIONS
## 5.1 Authotization  Mode
### 5.2.1 Qualifier 

We will test its ability to perform authorized operations on "Record Product", "Entry Quality", "Production" pages. We will test that it does not display "Accounting" and "Human Resource" pages at all.

### 5.2.2 Production Planer

We will test its ability to perform authorized operations on the "Production" page. We will test that it does not display "Accounting" and "Human Resource" pages at all.

### 5.2.3 Warehouseman

We will test its ability to perform authorized operations on the "Warehouse" and "Shipment" page. We will test that it does not display "Accounting" and "Human Resource" pages at all.

### 5.2.4 Tester

We will test its ability to perform authorized operations on the "Production" page. We will test that it does not display "Accounting" and "Human Resource" pages at all.

### 5.2.5 Accountant 
	
We will test its ability to perform authorized operations on the "Accounting" page. We will test its inability to view "Human Resource" pages at all.

### 5.2.6 HR Professional

We will test its ability to perform authorized operations on the "Human Resource" page. We will test that it does not display "Accounting" pages at all.

## 5.2- Graphical User Interface (GUI)

### 5.2.1 Subfeatures to be tested
	
### 5.2.1.1 Login (GUI.LOG)

In this section, users will be tested to log in with the correct password and correct username.

### 5.2.1.2 Admin Welcome Pages Button (GUI.ADW)
Specially for Admin, there are buttons on this page where the information of each user who can create a user and log into the system can be viewed, edited and deleted, and these buttons will be tested.
### 5.2.1.3 Record Product (GUI.RP)
With this button on the interface, the ability of all users to view the registered products will be tested.
### 5.2.1.3.1 Record Product Delete Button (GUI.RP.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.3.2 Record Product Edit Button (GUI.RP.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.3.3 Record Product Detail Button (GUI.RP.DET)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.3.4 Record Product Adding Parts Button (GUI.RP.PARTC)
It controls the working status of the "Parça Sayımı" button.
### 5.2.1.3.5 Record Product Add to Store Button (GUI.RP.STORE)
It controls the working status of the "Depoya Ekle" button.
## 5.2.1.4 Entry Quality (GUI.EQ)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.4.1 Entry Quality Delete Button (GUI.EQ.DEL)
Unauthorized users will want to test the product deletion or not.
### 5.2.1.4.2 Entry Quality Edit Button (GUI.EQ.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
###5.2.1.4.3 Entry Quality Detail Button (GUI.EQ.DET)
The ability of unauthorized users to display product details will be tested.
## 5.2.1.5 Warehouse (GUI.W)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.5.1 Warehouse Delete Button (GUI.W.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.5.2 Warehouse Edit Button (GUI.W.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.5.3 Warehouse Detail Button (GUI.W.DETAIL)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.5.4 Warehouse Send to Production Button (GUI.W.SENDP)
Tests the working status of the send to production button.
## 5.2.1.6 Production Planner (GUI.PP)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.6.1 Production Planner Delete Button (GUI.PP.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.6.2 Production Planner Edit Button (GUI.PP.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.6.3 Production Planner Detail Button (GUI.PP.DET)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.6.4 Production Send it Button (GUI.PP.SH)
It ensures that the referral process is carried out.
## 5.2.1.7 Shipment (GUI.SH)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.7.1 Shipment Delete Button (GUI.SH.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.7.2 Shipment Edit Button (GUI.SH.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.7.3 Shipment Detail Button (GUI.SH.DET)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.7.4 Shipment COC Button (GUI.SH.COC)
The COC document is tested as pdf to the computer.
### 5.2.1.7.5 Shipment COC Record Button (GUI.SH.COCREC)
The uploading of pdfs downloaded as COC to the database will be tested.
### 5.2.1.7.6 Shipment COC Record Button (GUI.SH.MAIL)
The sending of the COC pdf to the e-mail address entered will be tested.
## 5.2.1.8 Human Resource (GUI.HR)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.8.1 Human Resource Delete Button (GUI.HR.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.8.2 Human Resource Edit Button (GUI.HR.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.8.3 Human Resource Detail Button (GUI.HR.DET)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.8.4 Human Resource Detail Button (GUI.HR.CV)
The CV attachment status of the persons will be tested.
## 5.2.1.9 Accounting (GUI.ACC)
With this button on the interface, all users will be tested to view the product list.	
### 5.2.1.9.1 Accounting Edit Button (GUI.ACC.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
## 5.2.1.9.2 Accounting Detail Button (GUI.ACC.DET)
The ability of unauthorized users to display product details will be tested.
### 5.2.2 Test Cases
![1](https://user-images.githubusercontent.com/73291023/120100419-623efa80-c149-11eb-82ea-6927295d7821.jpeg)
![2](https://user-images.githubusercontent.com/73291023/120100420-62d79100-c149-11eb-9622-a853e41d975d.jpeg)
![3](https://user-images.githubusercontent.com/73291023/120100422-63702780-c149-11eb-9a18-132b50076bb1.jpeg)
![4](https://user-images.githubusercontent.com/73291023/120100424-6408be00-c149-11eb-8bba-7ebe6211d2ea.jpeg)
![5](https://user-images.githubusercontent.com/73291023/120100427-6539eb00-c149-11eb-9bcd-06869af4f872.jpeg)
![6](https://user-images.githubusercontent.com/73291023/120100430-666b1800-c149-11eb-956b-3c009a73f77d.jpeg)
![7](https://user-images.githubusercontent.com/73291023/120100433-679c4500-c149-11eb-9c2d-36505d7640e7.jpeg)
![8](https://user-images.githubusercontent.com/73291023/120100434-6834db80-c149-11eb-8a16-467dd48242b9.jpeg)
![9](https://user-images.githubusercontent.com/73291023/120100435-69660880-c149-11eb-9d6a-b599b265b450.jpeg)
## 5.3- Admin Mode
### 5.3.1 Subfeatures to be tested
### 5.3.1.1 Admin Login (ADM.AD.LOG)
Admin must login in order to create new users and to give skills to these users.	
### 5.3.1.2 Record Creation (ADM.REC)
The administrator must create a user for the creation and authorization of the users who will log in to the system.	
### 5.3.1.3 Authorize (ADM.AUT)
In order for the users to enter the page, which is their business area, the admin must give the users the necessary privileges.
### 5.3.1.4 Delete User (ADM.DEL)
In case of need, the admin must delete the user from the system so that the user cannot log into the account.
### 5.3.1.4 Edit User (ADM.EDIT)
The admin must change the authority of the user when necessary.
### 5.3.2 Test Case
![10](https://user-images.githubusercontent.com/73291023/120100519-d4174400-c149-11eb-911f-f4937c4cb62c.jpeg)
# 6. DETAILED TEST CASES
## 6.1 GUI.LOG.01
![image](https://user-images.githubusercontent.com/73291023/120100555-09239680-c14a-11eb-88b5-9daa86e4a138.png)
## 6.2 GUI.LOG.02
![image](https://user-images.githubusercontent.com/73291023/120100587-2d7f7300-c14a-11eb-83c7-031c024b0f05.png)
## 6.3 GUI.ADW.01
![image](https://user-images.githubusercontent.com/73291023/120100638-691a3d00-c14a-11eb-980f-400700bda7a4.png)
## 6.4 GUI.ADW.02
![image](https://user-images.githubusercontent.com/73291023/120100646-746d6880-c14a-11eb-987d-7a032fd0dcf8.png)
## 6.5 GUI.ADW.03
![image](https://user-images.githubusercontent.com/73291023/120100664-89e29280-c14a-11eb-947c-41aa6287c0c2.png)
## 6.6 GUI.RP.01
![image](https://user-images.githubusercontent.com/73291023/120100676-9c5ccc00-c14a-11eb-9afb-4ec0d73ec36f.png)
## 6.7 GUI.RP.02
![image](https://user-images.githubusercontent.com/73291023/120100695-ada5d880-c14a-11eb-87c3-7fd216ba2afd.png)
## 6.8 GUI.RP.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120100708-c0b8a880-c14a-11eb-977c-2a1d721062c1.png)
## 6.9 GUI.RP.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120100714-d037f180-c14a-11eb-8b36-758c2ea24b6d.png)
