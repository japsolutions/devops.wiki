Test conexion
( Test-NetConnection -ComputerName "notify.ontp.app" -Port 443 -InformationLevel "Detailed" )
bastion>
nprneutpntwvm01

https://www.notify.ontp.app/auth/login 


Environments

- [ ] **Dev Environment******

1.	Resource groups:  Dev-TPBanner
2.	Subscription: Teleperformance Colombia
3.	App Service:
-	tpNT-message-api: API used to generate messages for users.
-	tpNt-auth-api: API used for generate tokens and refresh token.
-	tpNt-adm-api: API used for consult and register data about clients, subsidiaries with the Data Centralization structure.
-	tpNt-business-api: API used for consult and register data about Campaign, Notifications.
4.	Application Insights:
-	tpnt_appinsights: Application for monitoring logs.
5.	Key vault:
-	tpbannerkeyvault-dev: Application for store secrets key about the DB connections of clients.
6.	Function App:
-	tpNT-scheduled: Function used for consult the queue of the service bus for scheduled notifications.
7.	Service Bus Namespace:
-	tpnotify: Storage the scheduled notifications.

- [ ] 8.	**SQL server**
-	tpnotify-dev: Database to store customer data.
9.	Storage account:
-	tpntadmuidev: Web Site.
-	tpntfiles: Storage contain files (Image, csv, installer desktop).
-	tpntstencil: Stencil deploy for integrations.
10.	Web PubSub Service:
-	tpNT-webpubsub: Generates notifications for the agents.


 
- [ ] **QA Environment** 

1.	Resource groups:  aznprd-neu-tpnt-rg01
2.	Subscription: TP Global Non-Production
3.	App Service:
-	aznprd-neu-tpnt-app03
-	aznprd-neu-tpnt-app02
-	aznprd-neu-tpnt-app01
-	aznprd-neu-tpnt-app04
4.	Application Insights:
-	aznprd-neu-tpnt-appi01
5.	Key vault:
-	aznprd-neu-tpnt-kv01
6.	Function App:
-	aznprd-neu-tpnt-func01
7.	Service Bus Namespace:
-	aznprd-neu-tpnt-sb01
8.	SQL server
-	aznprd-neu-tpnt-sql01
9.	Storage account:
-	aznprdneutpntst01
-	aznprdneutpntst02
10.	Web PubSub Service:
-	aznprd-neu-tpnt-pbs01
11.	Virtual machine
-	nprneutpntwvm01: Virtual Machine for manage the resources in QA and PROD Environment.
12.	Gateway:
-	aznprd-neu-tpnt-agw02


**Manual de Installation VDI**
https://teleperformance.sharepoint.com/:w:/s/ApplicationSupportTeam/EW4YYrK716pMnntej4LRLn8BG6iz4rCUXegENnJWjfM-kA?email=Johonny.AhumadaPereira%40teleperformance.com&e=qWMNye

**Tp_Notify_DesktopApp_VDI_Installation_Manual**

https://teleperformance.sharepoint.com/:w:/s/ApplicationSupportTeam/EUjKz_oC-A5Ev3mHrLG6D4ABcIM-frxr-4BtT2LrtcB-IA?email=Johonny.AhumadaPereira%40teleperformance.com&e=86GlbP

**TP_Notify_Resources**
https://teleperformance.sharepoint.com/:w:/s/ApplicationSupportTeam/EbLisG1ca_FAjfp8n3JeZdkBOQ2HG_mo30E8VJw8lt62Aw?email=Johonny.AhumadaPereira%40teleperformance.com&e=6rkpQR



---- 

**-  **Training Section 1****
https://teleperformance.sharepoint.com/:v:/s/ApplicationSupportTeam/EVU7mENH_N1MiZQYXXCj79ABZDxSFfEJmx9NfiCnhPm8AA?email=Johonny.AhumadaPereira%40teleperformance.com&e=MIOgQP

**-  **Training Section 2****
https://teleperformance.sharepoint.com/:v:/r/sites/ApplicationSupportTeam/Shared%20Documents/General/Products/TP%20Notify/2.Technical%20Knowledge/Notify%20-KT%20Session%20%20Techical%20Training-%20Global%20Support%20Team%20_%202-20230510_100353-Meeting%20Recording.mp4?csf=1&web=1&e=NIcYGd



LINKS APPS
https://www.notify.ontp.app/auth/login

nprneutpntwvm01

notify.ontp.app


EXE

https://teleperformance.sharepoint.com/:u:/s/TrustSafetyProductCommunity-Notify/ERWZcppLdsFIm6iMYkVRT_gBlVmHmKTxIDO95uyVeKC9-Q?e=jZ2jow

or your local networking team to enable routing from Local TP networks to TP GCC Azure hosted private IP for Notify app: 172.26.196.68"

URLs that need to be whitelisted:

•URL web app: www.notify.ontp.app
•blob storage:  https://storage.notify.ontp.app
•web pub sub: ws.notify.ontp.app
•Url app service 1: api.notify.ontp.app/adm
•Url app service 2: api.notify.ontp.app
•Url app service 3: api.notify.ontp.app/msg


**Installer**
https://teleperformance.sharepoint.com/:u:/s/ApplicationSupportTeam/EWM9DxhVJu9HlOGkOCbOnHABUC6mBb48xJISWt17UDkAMA?email=Johonny.AhumadaPereira%40teleperformance.com&e=m7vXgt

**URLs White List: **

URL web app: www.notify.ontp.app
blob storage:   https://storage.notify.ontp.app
web pub-sub: ws.notify.ontp.app
Url app service 1: api.notify.ontp.app/adm
Url app service 2: api.notify.ontp.app
Url app service 3: api.notify.ontp.app/msg
Url app service 4: api.notify.ontp.app/business



*Super Admin Guide


---

**# **Team****


Name	Role	eMail
Ana Maria Acevedo	Product Owner Manager	Ana.Acevedo@teleperformance.com
Paula Soto Acevedo	Product Owner	Paula.sotoacevedo@teleperformance.com
Alejandro Acevedo Garcia	Project Manager	Alejandro.acevedogarcia@teleperformance.com
Jerry Sebastian Lagos	Architect	Jerry.lagoscifuentes@teleperformance.com
Andres Saldarriaga Ramirez		Andres.saldarriaga@teleperformance.com
Camilo Quevedo Urrego		Camilo.quevedourrego@teleperformance.com
Cristian Apolinar Joven		Cristian.apolinarjoven@teleperformance.com
Juan Diego Calderón Garzón		Juan.calderongarzon@teleperformance.com
Ramkrishan Tripathi		Ramkrishan.tripathi@teleperformance.com
Blas Alarcon Rueda	Quality Assurance Analyst	Blas.alarconrueda@teleperformance.com


![image.png](/.attachments/image-1131f694-0450-4f27-8189-520d350ed2b8.png)


**Guide Creation New Client:**
https://teleperformance.sharepoint.com/:b:/s/ApplicationSupportTeam/ERpzE8fl2gVGqC0PkPd88c4BmnJ6_1ZYwYfg1Ul6yiO8Rw?email=Johonny.AhumadaPereira%40teleperformance.com&e=J0y0B9


word format

https://teleperformance.sharepoint.com/:w:/s/ApplicationSupportTeam/ERsjPrDUy2NLu1S_IIItx7IB3RBWgU-q0roR_wsMD23jbA?email=Johonny.AhumadaPereira%40teleperformance.com&e=PW9ZnX

**The firs you  need search the client in client table** 
![imagen.png](/.attachments/imagen-a5046ea2-aebc-4eda-9388-efa8cd74f446.png)

--- user creation

# The main **tables** to create new users are:

- [ ] **[users].[User]**
- [ ] **[users].[UserClientLocation]**
- [ ] **[users].[UserRole]**


**Scripts to create a New User** 

# 1. **User Creation******
 
**INSERT INTO [users].[User]
	([UserFirstName], [UserLastName], [UserEmailAddress], [UserCCMS],[LocationId])
VALUES
	('Jorge', 'Munoz', 'munozmalpica.5@nlsa.teleperformance.com', 'munozmalpica.5','6')**

----

# 2. **Assign Client Location******
 
**INSERT INTO [users].[UserClientLocation]
           ([UserEmailAddress]
           ,[ClientLocationId])
     VALUES
           ('munozmalpica.5@nlsa.teleperformance.com','6')**
----

# 3. **Assign Role******
 
**INSERT INTO [users].[UserRole]
           ([UserEmailAddress]
           ,[RoleTpCode])
     VALUES
           ('munozmalpica.5@nlsa.teleperformance.com'
           ,380003)**

--------
Appis
https://api.notify.ontp.app/adm/healthchecks
https://api.notify.ontp.app/business/healthchecks
https://api.notify.ontp.app/healthchecks
api.notify.ontp.app/adm -> aznprd-neu-tpnt-app01
api.notify.ontp.app/ -> aznprd-neu-tpnt-app02  (Ruta por default)
api.notify.ontp.app/business -> aznprd-neu-tpnt-app04

Storage
https://storage.notify.ontp.app/clients/


**Other queries**

SELECT UC.UserEmailAddress, CL.ClientLocationId, C.ClientName, C.ClientTpCode
FROM [users].[UserClientLocation] UC
inner join [clients].ClientLocation CL ON UC.ClientLocationId = CL.ClientLocationId
inner join [clients].Client C ON CL.ClientTpCode = C.ClientTpCode
--where [UserEmailAddress] = 'ahumadapereira.5@nlsa.teleperformance.com'

SELECT C.ClientTpCode, C.ClientName, CL.ClientLocationId,CL.AuditClientLocationId, CL.LocationId, LC.CountryName from [clients].ClientLocation CL
inner join [clients].Client C ON CL.ClientTpCode = C.ClientTpCode
inner join locations.Location L ON CL.LocationId = L.LocationId
inner join locations.Country LC ON L.CountryTpCode = LC.CountryTpCode


![image.png](/.attachments/image-a9bdba8e-f239-4dea-bfbc-74c18f9bff61.png)

-----
Tecnical componet
- [ ] ****Architecture Notify****
------------------------------------------------------------------------------------------------------------------------

![image.png](/.attachments/image-e0bddc7d-1d6e-4fd5-8d28-62d204a8d51c.png)

- [ ] Database:** 
- **Principal **database****(Application)
- **azprd-neu-tpnt-sqldb01 :  This is the principal database for notify**. contain all the tables that are worked in the application. this database has a data centralization structure.

# Tables

 **Config.Menu** - **Lobs.Chanel** - **Logs.lob** - **Locations.Country** - **Location.Location** - **Location.Region** - **Logs.logType**  - **parameters. Parameters**- **parameters.ParametersTypes**  - **User** -   ***user.UserAuthentication**** - **user.UserClientLoction** - **user.Userlob** - **user.Userlog** - ****user.UserRole***

![image.png](/.attachments/image-dc1610cb-56d0-498f-84b2-ec9a101231fb.png)

- **Customer database**     **(Client)**
- [ ] **Table Client**
This table has all the clients in the principal database each client has a unique code the field is called  "Clientpcode" for data centralization purposes.

![image.png](/.attachments/image-7ecdc5bc-d9cd-46b5-b69a-bbedabe4c443.png)

- [ ] **Table Clientlocation :**
This table contains the location of the campaign and clientpcode Field.

![image.png](/.attachments/image-34e52f1d-6ec9-47f6-baac-c3a746ff5a77.png)

- [ ] **Table parameters :**
This table is for specific functionality into the application to able some features in notify :

![image.png](/.attachments/image-9ed34f95-56dc-4774-81a8-9e0400c13cfd.png)

- [ ] **Table Clientparameters :**

![image.png](/.attachments/image-d34482e8-a770-4d61-844b-41030317d3a9.png)


- [ ] **Table products:**
This table is for API´S integration with other applications

![image.png](/.attachments/image-5658a80d-0e25-4661-8aa3-853a33a8d606.png)


- [ ] **Table userAutenticathionMethod:**
This table is for API´s integration with other applications 

![image.png](/.attachments/image-e9093474-1fb7-43ad-9c35-7ee140e31c33.png)

- [ ] **Table userAutenticathion:**
This table is for API´s integration with other applications when each user has a code

![image.png](/.attachments/image-7513080c-c414-4d3c-9f6a-63ee57295e90.png)

SELECT TOP (1000) [UserId]
      ,[UserFirstName]
      ,[UserLastName]
      ,[UserName]
      ,[UserEmailAddress]
      ,[UserCCMS]
      ,[UserCCMSId]
      ,[LocationId]
  FROM [users].[User] where [UserCCMS] ='yudi.8'


# Scripts Create

- [ ] **ADJUST ADD CLIENT LOCATION**
 
SELECT  UC.UserEmailAddress, CL.ClientLocationId, C.ClientName, C.ClientTpCode
  FROM [users].[UserClientLocation] UC 
  inner join [clients].ClientLocation CL ON UC.ClientLocationId = CL.ClientLocationId
  inner join [clients].Client C ON CL.ClientTpCode = C.ClientTpCode
  --where [UserEmailAddress] = 'ahumadapereira.5@nlsa.teleperformance.com'

SELECT C.ClientTpCode, C.ClientName, CL.ClientLocationId,CL.AuditClientLocationId, CL.LocationId, LC.CountryName from  [clients].ClientLocation CL 
  inner join [clients].Client C ON CL.ClientTpCode = C.ClientTpCode
  inner join locations.Location L ON CL.LocationId = L.LocationId
  inner join locations.Country LC ON L.CountryTpCode = LC.CountryTpCode

   
  INSERT INTO [users].[UserClientLocation]
           ([UserEmailAddress]
           ,[ClientLocationId])
     VALUES
           (<UserEmailAddress, varchar(70),>
           ,<ClientLocationId, int,>)

-----
- [ ] To create a New User 
- [ ]  Table name: User.userlocationId

SELECT TOP (1000) [UserClientLocationId]
      ,[UserEmailAddress]
      ,[ClientLocationId]
  FROM [users].[UserClientLocation] where UserEmailAddress = 'ahumadapereira.5@nlsa.teleperformance.com'

  insert into users.UserClientLocation
  values ('ahumadapereira.5@nlsa.teleperformance.com', 6);



- [ ]  **ADD NEW ROL****
 
**--Select * from [users].[Role] --- RoleTpCode**

 declare @user varchar(50);
set @user = 'ahumadapereira5@nlsa.teleperformance.com'
 
select * from [users].[UserRole] where UserEmailAddress = @user

----

- [ ] **ADD NEW USER ROL**

   --select * from [users].[Role] --- RoleTpCode
 
declare @user varchar(50);
set @user = 'ahumadapereira.5@nlsa.teleperformance.com'
 
select * from [users].[UserRole] where UserEmailAddress = @user




----

# User Role


  **INSERT INTO [users].[UserRole] ([UserEmailAddress], [RoleTpCode]) VALUES ('XXXXXX.8@nlsa.teleperformance.com',380003)**


![image.png](/.attachments/image-7229d6d4-a84f-4806-96aa-793ca6b0d6c0.png)

----



# **Notify**

**It is a product that sends notifications quickly to all agents at the same time for this reason this application was created**

- [ ] **Interface**

![image.png](/.attachments/image-d6550324-286e-42d6-9094-2ac6f0d5887b.png)

- [ ] **Configuration Module**

![image.png](/.attachments/image-03da7001-4efa-4939-8230-ec6d4a6a733d.png)


# **1. Create a campaign**

**1.1 We need to create some Groups (for example ventas, etc.) **

![image.png](/.attachments/image-0b033e69-4ca9-4def-86a7-c0c0aa49370f.png)

**1.2 Upload the Excel file to create the User** or download the template

**Excel file Template**
https://teleperformance-my.sharepoint.com/:x:/r/personal/ahumadapereira_5_nlsa_teleperformance_com/Documents/Tool/CampaignCreationTemplate.csv?d=wf06b1b2519b04ba3934e625262b86c61&csf=1&web=1&e=Lss9kp

![image.png](/.attachments/image-ee1bb0ff-0669-461c-8289-f538e402863a.png)

- [ ] **Upload  file process** 
![image.png](/.attachments/image-2d6d4ba1-7b70-471b-a3c2-729f557d45f4.png)
![image.png](/.attachments/image-91dd4a98-9a20-4a60-91ea-bfbd4f4999b4.png)

**User Role in Notify**
![image.png](/.attachments/image-be0e4c44-469f-447b-94bd-a6c5a4ffd246.png)

- [ ] **You can create a new user manually in the same group**
![image.png](/.attachments/image-19c79beb-a048-45b0-97a8-2ee709527cc7.png)

- [ ]  **After creating a campaign you can create a notification****

![image.png](/.attachments/image-56f0118d-e4ce-4776-92c6-02318ce6cc24.png)

![image.png](/.attachments/image-772b11ef-67d3-48be-b4ee-5b14d84af47b.png)

- [ ] **To create the notifications, The notification is created and the campaign to which it will be sent en masse is indicated. ** you can send the notification for the campaign or user****

![image.png](/.attachments/image-ea0ed7c4-659b-4de2-a0b2-bff887993c09.png)

- [ ] **You can send two options to send notifications**

- **Text**
- **Image**

![image.png](/.attachments/image-84dcea75-fbae-4937-bd71-6443d8bb0b14.png)

![image.png](/.attachments/image-8bbcf731-dea4-4062-9ca6-ab23a30581b9.png)

![image.png](/.attachments/image-3087a54b-ded4-4a2c-bc93-989baaeaebad.png)


**Example Notifications**

![image.png](/.attachments/image-2aa63910-983b-4f62-bf77-15d0fcca2ebd.png)

- [ ] **You can resent the notifications as admin** 

![image.png](/.attachments/image-2de3eef9-1e91-430d-82dc-9e582cfa6676.png)

![image.png](/.attachments/image-49b67c6a-ee64-40ca-983f-172fd7dd4490.png)

- [ ] **You can send an image**
![image.png](/.attachments/image-f89405f9-cd43-4ed0-ad18-073ba0f3422f.png)

- [ ] **You can schedule a notification on a specific day or date**

![image.png](/.attachments/image-a9685f4c-0b1d-40ca-bd6e-df7af0d2c43e.png)
![image.png](/.attachments/image-2a096dd8-9846-46a7-b1be-afcdeb3996ec.png)
![image.png](/.attachments/image-4d9822c3-3783-427b-babd-3510b2993e60.png)

- [ ] **You can review the flow of activities**

![image.png](/.attachments/image-8055c985-d358-4af8-9fba-d044e278205c.png)

- [ ] **You Can see in the report Options all the Notifications in the dashboard in POWER BI tool**

![image.png](/.attachments/image-403e23ce-0b3f-4833-8038-ea62e0d0db69.png)
![image.png](/.attachments/image-a473bfef-78b9-42f2-9bb7-1f0dd9c00348.png)
![image.png](/.attachments/image-b8dc1365-f364-4ea9-926b-26c82564be0f.png)



