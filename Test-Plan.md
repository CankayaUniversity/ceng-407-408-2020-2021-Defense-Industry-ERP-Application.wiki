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
### 5.2.1.7.5 Shipment COC Record Button (GUI.SH.MAIL)
The sending of the COC pdf to the e-mail address entered will be tested.
## 5.2.1.8 Human Resource (GUI.HR)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.8.1 Human Resource Delete Button (GUI.HR.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.8.2 Human Resource Edit Button (GUI.HR.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.8.3 Human Resource Detail Button (GUI.HR.DET)
The ability of unauthorized users to display product details will be tested.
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
## 6.10 GUI.RP.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120100725-e645b200-c14a-11eb-8767-a61899709345.png)
## 6.11 GUI.RP.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120100731-f3fb3780-c14a-11eb-9a87-d4cd029e42b5.png)
## 6.12 GUI.RP.DET
![image](https://user-images.githubusercontent.com/73291023/120100940-193c7580-c14c-11eb-9c7e-f00335f5d32f.png)
## 6.13 GUI.RP.PARTC
![image](https://user-images.githubusercontent.com/73291023/120100747-10976f80-c14b-11eb-9fdc-822035e8eda1.png)
## 6.14 GUI.EQ.01
![image](https://user-images.githubusercontent.com/73291023/120100757-1e4cf500-c14b-11eb-91c1-45a8fa195671.png)
## 6.15 GUI.EQ.02
![image](https://user-images.githubusercontent.com/73291023/120100768-31f85b80-c14b-11eb-957c-7469a8b574d7.png)
## 6.16 GUI.EQ.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120100776-3cb2f080-c14b-11eb-92e5-9b5d624490b9.png)
## 6.17 GUI.EQ.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120100785-4f2d2a00-c14b-11eb-8970-fec5e20b99ac.png)
## 6.18 GUI.EQ.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120100789-59e7bf00-c14b-11eb-93a9-ff4d93110d0e.png)
## 6.19 GUI.EQ.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120100802-666c1780-c14b-11eb-9992-6625dcf4c71c.png)
## 6.20 GUI.EQ.DET
![image](https://user-images.githubusercontent.com/73291023/120100822-77b52400-c14b-11eb-92f9-79947adeb1ad.png)
## 6.21 GUI.W.01
![image](https://user-images.githubusercontent.com/73291023/120100835-87346d00-c14b-11eb-873a-b26cf87027fc.png)
## 6.22 GUI.W.02
![image](https://user-images.githubusercontent.com/73291023/120100850-ab904980-c14b-11eb-9bb7-3834e998b229.png)
## 6.23 GUI.W.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120100861-b6e37500-c14b-11eb-8f6b-eea495585c3d.png)
## 6.24 GUI.W.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120100881-d37fad00-c14b-11eb-9097-6fe3c6b0eec8.png)
## 6.25 GUI.W.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120100893-dda1ab80-c14b-11eb-8bb0-3695f16aa5dd.png)
## 6.26 GUI.W.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120100904-e98d6d80-c14b-11eb-877c-6e3e5577e898.png)
## 6.27 GUI.W.DET.01
![image](https://user-images.githubusercontent.com/73291023/120100915-fc07a700-c14b-11eb-99db-a0be8c56d95f.png)
## 6.28 GUI.W.SENDP
![image](https://user-images.githubusercontent.com/73291023/120101048-bd262100-c14c-11eb-91d1-e86042cf0e80.png)
## 6.29 GUI.PP.01
![image](https://user-images.githubusercontent.com/73291023/120101055-c7481f80-c14c-11eb-8965-b2c6015bbecb.png)
## 6.30 GUI.PP.02
![image](https://user-images.githubusercontent.com/73291023/120101061-d4650e80-c14c-11eb-9ca5-ea39c9b18686.png)
## 6.31 GUI.PP.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120101067-e2b32a80-c14c-11eb-8af6-e1240e277ccd.png)
## 6.32 GUI.PP.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120101470-ee9fec00-c14e-11eb-872f-8780c17acafd.png)
## 6.33 GUI.PP.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120101479-f8295400-c14e-11eb-8625-0d2fd8ccd4a3.png)
## 6.34 GUI.PP.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120101490-024b5280-c14f-11eb-82cf-4c30cb226b9a.png)
## 6.35 GUI.PP.DET
![image](https://user-images.githubusercontent.com/73291023/120101500-0bd4ba80-c14f-11eb-8559-d35058bcbffc.png)
## 6.36 GUI.PP.SH
![image](https://user-images.githubusercontent.com/73291023/120102587-6c1a2b00-c154-11eb-896f-455da439e23a.png)
## 6.37 GUI.SH.01
![image](https://user-images.githubusercontent.com/73291023/120102321-198c3f00-c153-11eb-8cfa-687d45e9d2d8.png)
## 6.38 GUI.SH.02
![image](https://user-images.githubusercontent.com/73291023/120102331-23ae3d80-c153-11eb-8ab7-c1bce0175d0d.png)
## 6.39 GUI.SH.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120102345-33c61d00-c153-11eb-9bb2-196a9c58eb91.png)
## 6.40 GUI.SH.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120102368-493b4700-c153-11eb-910e-eebd24ac6b30.png)
## 6.41 GUI.SH.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120102377-59532680-c153-11eb-9963-d134273f7807.png)
## 6.42 GUI.SH.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120102385-62dc8e80-c153-11eb-83ea-730d5e341054.png)
## 6.43 GUI.SH.DET
![image](https://user-images.githubusercontent.com/73291023/120102396-74be3180-c153-11eb-9798-2bb87ff043bd.png)
## 6.44 GUI.SH.COC
![image](https://user-images.githubusercontent.com/73291023/120102615-82c08200-c154-11eb-8f74-6f61bc490695.png)
## 6.45 GUI.SH.MAIL
![image](https://user-images.githubusercontent.com/73291023/120102703-f5316200-c154-11eb-817a-afe518a0483e.png)
## 6.46 GUI.HR.01
![image](https://user-images.githubusercontent.com/73291023/120102712-0bd7b900-c155-11eb-9160-8b108c936b39.png)
## 6.47 GUI.HR.02
![image](https://user-images.githubusercontent.com/73291023/120102728-1d20c580-c155-11eb-8263-4e27772c30ee.png)
## 6.48 GUI.HR.DEL.01
![image](https://user-images.githubusercontent.com/73291023/120102740-2873f100-c155-11eb-877c-0a90a1569435.png)
## 6.49 GUI.HR.DEL.02
![image](https://user-images.githubusercontent.com/73291023/120102747-34f84980-c155-11eb-840a-974c6296c4c1.png)
## 6.50 GUI.HR.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120102753-404b7500-c155-11eb-9dde-a66afc826a57.png)
## 6.51 GUI.HR.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120102794-6a9d3280-c155-11eb-969a-c0c118f30fc3.png)
## 6.52 GUI.HR.DET
![image](https://user-images.githubusercontent.com/73291023/120102803-77218b00-c155-11eb-948a-33330328ad20.png)
## 6.53 GUI.ACC.01
![image](https://user-images.githubusercontent.com/73291023/120102822-86083d80-c155-11eb-9ed2-da598799c731.png)
## 6.54 GUI.ACC.02
![image](https://user-images.githubusercontent.com/73291023/120102851-9cae9480-c155-11eb-96b4-679ec1b88bb8.png)
## 6.55 GUI.ACC.EDIT.01
![image](https://user-images.githubusercontent.com/73291023/120102867-adf7a100-c155-11eb-93c6-31de3c494921.png)
## 6.56 GUI.ACC.EDIT.02
![image](https://user-images.githubusercontent.com/73291023/120102881-b9e36300-c155-11eb-8e47-eb898f963afc.png)
## 6.57 GUI.ACC.DET
![image](https://user-images.githubusercontent.com/73291023/120102893-c667bb80-c155-11eb-9999-25e1603cbb73.png)
## 6.58 ADM.AD.LOG.01
![image](https://user-images.githubusercontent.com/73291023/120102906-da132200-c155-11eb-8a4d-09cf0dd37b97.png)
## 6.59 ADM.AD.LOG.02
![image](https://user-images.githubusercontent.com/73291023/120102911-e26b5d00-c155-11eb-9ab4-03bbd5c6b24b.png)
## 6.60 ADM.REC
![image](https://user-images.githubusercontent.com/73291023/120102924-ee571f00-c155-11eb-9ac5-77c4f4fb2910.png)
## 6.61 ADM.AUT
![image](https://user-images.githubusercontent.com/73291023/120102934-f8791d80-c155-11eb-9292-1589f21219ac.png)
## 6.62 ADM.DEL
![image](https://user-images.githubusercontent.com/73291023/120102944-0464df80-c156-11eb-81bd-210202b3e936.png)
## 6.63 ADM.EDIT
![image](https://user-images.githubusercontent.com/73291023/120102958-1181ce80-c156-11eb-8d40-28edbc806827.png)