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
### 5.2.1.4 Entry Quality (GUI.EQ)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.4.1 Entry Quality Delete Button (GUI.EQ.DEL)
Unauthorized users will want to test the product deletion or not.
### 5.2.1.4.2 Entry Quality Edit Button (GUI.EQ.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.4.3 Entry Quality Detail Button (GUI.EQ.DETAIL)
The ability of unauthorized users to display product details will be tested.
### 5.2.1.5 Warehouse (GUI.W)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.5.1 Warehouse Delete Button (GUI.W.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.5.2 Warehouse Edit Button (GUI.W.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.5.3 Warehouse Detail Button (GUI.W.DETAIL)
The ability of unauthorized users to display product product details will be tested.
### 5.2.1.6 Production Planner (GUI.PP)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.6.1 Production Planner Delete Button (GUI.PP.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.6.2 Production Planner Edit Button (GUI.PP.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.6.3 Production Planner Detail Button (GUI.PP.DETAIL)
The ability of unauthorized users to display product product details will be tested.
### 5.2.1.7 Shipment (GUI.SH)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.7.1 Shipment Delete Button (GUI.SH.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.7.2 Shipment Edit Button (GUI.SH.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.7.3 Shipment Detail Button (GUI.SH.DETAIL)
The ability of unauthorized users to display product product details will be tested.
### 5.2.1.8 Human Resource (GUI.HR)
With this button on the interface, all users will be tested to view the product list.
### 5.2.1.8.1 Human Resource Delete Button (GUI.HR.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.8.2 Human Resource Edit Button (GUI.HR.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.8.3 Human Resource Detail Button (GUI.HR.DETAIL)
The ability of unauthorized users to display product product details will be tested.
### 5.2.1.9 Accounting (GUI.ACC)
With this button on the interface, all users will be tested to view the product list.	
### 5.2.1.9.1 Accounting Delete Button (GUI.ACC.DEL)
Unauthorized users will be tested if they can or cannot delete the product.
### 5.2.1.9.2 Accounting Edit Button (GUI.ACC.EDIT)
The ability of unauthorized users to do or cannot edit the product will be tested.
### 5.2.1.9.3 Accounting Detail Button (GUI.ACC.DETAIL)
The ability of unauthorized users to display product product details will be tested.

### 5.2.2 Test Cases

![image](https://user-images.githubusercontent.com/73291122/115110234-f6cb1000-9f82-11eb-8b6d-dfbb3bc02c81.png)
![image](https://user-images.githubusercontent.com/73291122/115110266-372a8e00-9f83-11eb-9c07-157018ea813d.png)
![image](https://user-images.githubusercontent.com/73291122/115110304-588b7a00-9f83-11eb-8f7f-cd0fa93a3c86.png)
![image](https://user-images.githubusercontent.com/73291122/115110323-807add80-9f83-11eb-8d9b-4265ba8ac70c.png)
![image](https://user-images.githubusercontent.com/73291122/115110345-a4d6ba00-9f83-11eb-9e35-ae880c60bc21.png)
![image](https://user-images.githubusercontent.com/73291122/115110349-b0c27c00-9f83-11eb-9ed2-7d294f0788a8.png)
![image](https://user-images.githubusercontent.com/73291122/115110359-b9b34d80-9f83-11eb-849f-533399b9ec1b.png)
![image](https://user-images.githubusercontent.com/73291122/115110371-c6d03c80-9f83-11eb-9258-5474988e8678.png)
![image](https://user-images.githubusercontent.com/73291122/115110377-cf287780-9f83-11eb-9b56-6d8e8f7c05c5.png)
![image](https://user-images.githubusercontent.com/73291122/115110387-d9e30c80-9f83-11eb-9353-7d85f6953ece.png)
![image](https://user-images.githubusercontent.com/73291122/115110398-e49da180-9f83-11eb-80ee-70b240b23a23.png)
![image](https://user-images.githubusercontent.com/73291122/115110419-03039d00-9f84-11eb-8fd4-da613b68c3df.png)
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
![image](https://user-images.githubusercontent.com/73291122/115110480-58d84500-9f84-11eb-98dd-ebae05ff7581.png)
![image](https://user-images.githubusercontent.com/73291122/115110494-642b7080-9f84-11eb-9982-fd3d4bd9ddbe.png)

# 6. DETAILED TEST CASES
## 6.1 GUI.LOG.01
![image](https://user-images.githubusercontent.com/73291122/115110639-19f6bf00-9f85-11eb-93bc-0aaf3320b6d1.png)
## 6.2 GUI.LOG.02
![image](https://user-images.githubusercontent.com/73291122/115110649-224efa00-9f85-11eb-8593-b07aa822f306.png)
## 6.3 GUI.ADW.01
![image](https://user-images.githubusercontent.com/73291122/115110657-2d098f00-9f85-11eb-9be4-908d964834f5.png)
## 6.4 GUI.ADW.02
![image](https://user-images.githubusercontent.com/73291122/115110668-34309d00-9f85-11eb-9c4e-a3006047da9e.png)
## 6.5 GUI.ADW.03
![image](https://user-images.githubusercontent.com/73291122/115110704-5f1af100-9f85-11eb-949d-d340fc7ad2d6.png)
## 6.6 GUI.RP.01
![image](https://user-images.githubusercontent.com/73291122/115110712-68a45900-9f85-11eb-98d5-ec829dc964dc.png)
## 6.7 GUI.RP.02
![image](https://user-images.githubusercontent.com/73291122/115110786-d5b7ee80-9f85-11eb-912e-ccf9137bcea0.png)
## 6.8 GUI.RP.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115110793-df415680-9f85-11eb-9373-cd1d5da747ad.png)
## 6.9 GUI.RP.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115110814-e9fbeb80-9f85-11eb-852e-ca3a46f4bb15.png)
## 6.10 GUI.RP.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115110821-f2ecbd00-9f85-11eb-8ae9-dcaff2e7fa95.png)
## 6.11 GUI.RP.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115110824-faac6180-9f85-11eb-9aea-6c7126bba09f.png)
## 6.12 GUI.RP.DET.01
![image](https://user-images.githubusercontent.com/73291122/115110842-08fa7d80-9f86-11eb-807b-764d2c871417.png)
## 6.13 GUI.RP.DET.02
![image](https://user-images.githubusercontent.com/73291122/115110865-20396b00-9f86-11eb-94de-84b300c47978.png)
## 6.14 GUI.EQ.01
![image](https://user-images.githubusercontent.com/73291122/115110874-2af40000-9f86-11eb-8098-5242a26b46c8.png)
## 6.15 GUI.EQ.02
![image](https://user-images.githubusercontent.com/73291122/115110884-334c3b00-9f86-11eb-84c7-6504f6ea3334.png)
## 6.16 GUI.EQ.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115110892-3c3d0c80-9f86-11eb-9b71-1e52ae9f7a18.png)
## 6.17 GUI.EQ.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115110909-52e36380-9f86-11eb-9450-ac5ec57d208c.png)
## 6.18 GUI.EQ.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115110917-5bd43500-9f86-11eb-9305-5a7701e299a4.png)
## 6.19 GUI.EQ.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115110922-64c50680-9f86-11eb-8e1d-1681f130fd2d.png)
## 6.20 GUI.EQ.DET.01
![image](https://user-images.githubusercontent.com/73291122/115110933-6f7f9b80-9f86-11eb-89d2-343a11c71a5a.png)
## 6.21 GUI.EQ.DET.02
![image](https://user-images.githubusercontent.com/73291122/115110941-7ad2c700-9f86-11eb-87f9-b1f5f22fd0df.png)
## 6.22 GUI.W.01
![image](https://user-images.githubusercontent.com/73291122/115110950-8c1bd380-9f86-11eb-8e7b-491aeadb0b91.png)
## 6.23 GUI.W.02
![image](https://user-images.githubusercontent.com/73291122/115110956-9938c280-9f86-11eb-9d70-a7b4b3d21c40.png)
## 6.24 GUI.W.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115110975-b40b3700-9f86-11eb-98c7-25abeb8c3a19.png)
## 6.25 GUI.W.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115110992-c71e0700-9f86-11eb-8f30-3cbb69364705.png)
## 6.26 GUI.W.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111005-d1400580-9f86-11eb-82c5-db76a0e62e29.png)
## 6.27 GUI.W.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111012-db620400-9f86-11eb-8a4c-2c788945a90f.png)
## 6.28 GUI.W.DET.01
![image](https://user-images.githubusercontent.com/73291122/115111019-e7e65c80-9f86-11eb-98be-190d0a166d05.png)
## 6.29 GUI.W.DET.02
![image](https://user-images.githubusercontent.com/73291122/115111030-f2085b00-9f86-11eb-9abd-a4f9b274fa12.png)
## 6.30 GUI.PP.01
![image](https://user-images.githubusercontent.com/73291122/115111037-fd5b8680-9f86-11eb-9ff2-4ca6dbf26afc.png)
## 6.31 GUI.PP.02
![image](https://user-images.githubusercontent.com/73291122/115111041-05b3c180-9f87-11eb-9c1e-9d15f177ff5b.png)
## 6.32 GUI.PP.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115111045-0ea49300-9f87-11eb-92a3-8defc883e2b8.png)
## 6.33 GUI.PP.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115111054-17956480-9f87-11eb-83b5-23559779de5c.png)
## 6.34 GUI.PP.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111061-1fed9f80-9f87-11eb-9999-e240f82028f9.png)
## 6.35 GUI.PP.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111070-2aa83480-9f87-11eb-9aba-5b682393ab38.png)
## 6.36 GUI.PP.DET.01
![image](https://user-images.githubusercontent.com/73291122/115111079-34ca3300-9f87-11eb-80df-c604462c861d.png)
## 6.37 GUI.PP.DET.02
![image](https://user-images.githubusercontent.com/73291122/115111087-3d226e00-9f87-11eb-9a4e-4b237a8c3fa9.png)
## 6.38 GUI.SH.01
![image](https://user-images.githubusercontent.com/73291122/115111091-457aa900-9f87-11eb-9c5b-469528dcbeb0.png)
## 6.39 GUI.SH.02
![image](https://user-images.githubusercontent.com/73291122/115111096-4d3a4d80-9f87-11eb-83e6-a78b93226d47.png)
## 6.40 GUI.SH.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115111106-55928880-9f87-11eb-90ad-49bb3148d543.png)
## 6.41 GUI.SH.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115111115-5deac380-9f87-11eb-92b6-bac3114b00c2.png)
## 6.42 GUI.SH.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111124-693def00-9f87-11eb-8fb6-bee098da532a.png)
## 6.43 GUI.SH.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111129-6e9b3980-9f87-11eb-8dd9-77e5cf6a59b0.png)
## 6.44 GUI.SH.DET.01
![image](https://user-images.githubusercontent.com/73291122/115111137-765ade00-9f87-11eb-9991-d4762cc7b6b7.png)
## 6.45 GUI.SH.DET.02
![image](https://user-images.githubusercontent.com/73291122/115111149-85da2700-9f87-11eb-86c9-cb6465b156c5.png)
## 6.46 GUI.HR.01
![image](https://user-images.githubusercontent.com/73291122/115111157-8e326200-9f87-11eb-9ea0-046969bbe5b9.png)
## 6.47 GUI.HR.02
![image](https://user-images.githubusercontent.com/73291122/115111163-99858d80-9f87-11eb-962a-b58d3d026555.png)
## 6.48 GUI.HR.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115111171-a2765f00-9f87-11eb-86dc-621c48831338.png)
## 6.49 GUI.HR.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115111498-5af0d280-9f89-11eb-9b5c-9fd060f913ca.png)
## 6.50 GUI.HR.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111502-6217e080-9f89-11eb-8542-9ff22bf7fc5a.png)
## 6.51 GUI.HR.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111511-6c39df00-9f89-11eb-93bb-cd7a09564ae0.png)
## 6.52 GUI.HR.DET.01
![image](https://user-images.githubusercontent.com/73291122/115111521-765bdd80-9f89-11eb-9f0e-60d97f89521c.png)
## 6.53 GUI.HR.DET.02
![image](https://user-images.githubusercontent.com/73291122/115111535-7f4caf00-9f89-11eb-9ffe-2626fbee4d56.png)
## 6.54 GUI.ACC.01
![image](https://user-images.githubusercontent.com/73291122/115111544-883d8080-9f89-11eb-91e7-906517ebcbce.png)
## 6.55 GUI.ACC.02
![image](https://user-images.githubusercontent.com/73291122/115111558-925f7f00-9f89-11eb-92a0-9e8eec5b2ccf.png)
## 6.56 GUI.ACC.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115111566-9ab7ba00-9f89-11eb-8d36-48b950a5325a.png)
## 6.57 GUI.ACC.DEL.02
![image](https://user-images.githubusercontent.com/73291122/115111574-a5724f00-9f89-11eb-815c-a5467f0ff345.png)
## 6.58 GUI.ACC.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111586-b327d480-9f89-11eb-88ff-f6f65df87aeb.png)
## 6.59 GUI.ACC.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111596-ba4ee280-9f89-11eb-868d-7856d1e95491.png)
## 6.60 GUI.ACC.DET.01
![image](https://user-images.githubusercontent.com/73291122/115111614-c5097780-9f89-11eb-831d-b1b6957b6f03.png)
## 6.61 GUI.ACC.DET.02
![image](https://user-images.githubusercontent.com/73291122/115111621-ce92df80-9f89-11eb-8ba3-6e09f0724974.png)
## 6.62 ADM.AD.LOG.01
![image](https://user-images.githubusercontent.com/73291122/115111626-d5b9ed80-9f89-11eb-92ba-f33f5eafc777.png)
## 6.63 ADM.AD.LOG.02
![image](https://user-images.githubusercontent.com/73291122/115111633-deaabf00-9f89-11eb-973c-4ec127f13508.png)
## 6.64 ADM.REC.01
![image](https://user-images.githubusercontent.com/73291122/115111639-e9655400-9f89-11eb-9250-f27c30dbe8e6.png)
## 6.65 ADM.REC.02
![image](https://user-images.githubusercontent.com/73291122/115111655-ff731480-9f89-11eb-9c11-7cad9bf54b15.png)
## 6.66 ADM.AUT.01
![image](https://user-images.githubusercontent.com/73291122/115111666-07cb4f80-9f8a-11eb-8cc9-242ae3ca2c80.png)
## 6.67 ADM.AUT.02
![image](https://user-images.githubusercontent.com/73291122/115111678-14e83e80-9f8a-11eb-8f5b-88d08f5f4791.png)
## 6.68 ADM.DEL.01
![image](https://user-images.githubusercontent.com/73291122/115111697-31847680-9f8a-11eb-87e0-82df0199dcc6.png)
## 6.69 ADM.EDIT.01
![image](https://user-images.githubusercontent.com/73291122/115111708-3ba67500-9f8a-11eb-9aa3-db254eb8d8e9.png)
## 6.70 ADM.EDIT.02
![image](https://user-images.githubusercontent.com/73291122/115111717-46610a00-9f8a-11eb-8f5d-c86e6468d0a8.png)






