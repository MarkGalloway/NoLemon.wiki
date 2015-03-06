# Development Plan  

1. [Base User Module](#UserModule)
2. [Payment Module](#PaymentModule)
3. [Vehicle Module](#VehicleModule)
4. [Advertisement Module](#AdvertisementModule)
5. [Search Module](#SearchModule)

<a name="UserModule"></a>
### 1. Base User Module  

**Models:**  
- [X] User
- [X] Permissions
- [X] Groups (Mechanic, User, Staff)
- [X] Registration  

**Forms:**  
- [ ] Login 
- [ ] User Admin Create Form 
- [X] Registration  
- [ ] Change Password  

**Views:**  
- [ ] Main Page  
- [ ] Contact Us Page
- [ ] Javascript for Login/Registration/Password Reset Widget  
- [ ] User Profile Page (Preliminary)  

**Admin Views:**
- [ ] Registration  (Add/Resend/Delete)  
- [X] Users  (Add/Edit)  

**Emails:**  
- [ ] HTML Registration/Welcome Email  
- [ ] HTML Password Reset Email  

**Tests:**  
- [ ] Registering  
- [ ] Resending Registration Email  
- [ ] Password Reset     
- [ ] Login   
- [ ] Admin View User Add/Edit  
- [ ] Admin View Registration (Add/Resend/Delete)  

<a name="PaymentModule"></a>
### 2. Payment Module  

**Models:**  
- [ ] Payment Profile  
- [ ] Receipt  
- [ ] Products  

**Forms:**  
- [ ] Checkout 
- [ ] Payment Information

**Views:**  
- [ ] Product Explanation  
- [ ] Checkout  
- [ ] Confirmation  
- [ ] Receipt  
- [ ] Order History  

**Admin Views:**
- [ ] Orders (Add, Edit, Delete)
- [ ] Products (Add, Edit)

**Emails:**  
- [ ] HTML Order Confirmation  

**Tests:**  
- [ ] Test Checkout
- [ ] Test Payment
- [ ] Test Admin Orders View
- [ ] Test Admin Products View
- [ ] Test Order History

<a name="VehicleModule"></a>
### 3. Vehicle Module 

**Models:**  
- [ ] Vehicles
- [ ] Models
- [ ] Makes
- [ ] Trims
- [ ] Bodies
- [ ] Colours
- [ ] Colour_Superclasses
- [ ] Transmissions
- [ ] Fuel_Types
- [ ] Images  

**Forms:**  
- [ ] Vehicle Form  
- [ ] Image Upload Form  

**Views:**  
- [ ] Add Vehicle (User Profile)
- [ ] View Existing Vehicle (User Profile)

**Admin Views:**
- [ ] Vehicles (Image Imbed Form)
- [ ] Images
- [ ] Models
- [ ] Makes
- [ ] Trims
- [ ] Bodies
- [ ] Colour_Superclasses (Colours Imbed Form)
- [ ] Transmissions
- [ ] Fuel_Types

**Tests:**    
- [ ] Test Creating/Editing a vehicle from user profile
- [ ] Test Adding models/makes ect. from admin
- [ ] Test Adding Images

<a name="AdvertisementModule"></a>
### 4. Advertisement Module 

**Models:**  
- [ ] Advertisements
- [ ] Advertisement_Images
- [ ] Advertisement_Videos
- [ ] Shop
- [ ] Mechanics
- [ ] Appointments
- [ ] History_Report
- [ ] Inspection_Report

**Forms:**  
- [ ] Book Appointment Form
- [ ] Reschedule Appointment Form
- [ ] Video Upload Form
- [ ] Video Report Form
- [ ] Video Upvote Form

**Admin Forms:**
- [ ] Advertisement Creation Form

**Emails:**
- [ ] HTML Appointment Confirmation Email  
- [ ] HTML Appointment Reminder Email  
- [ ] HTML Advertisement Complete Email

**Views:**  
- [ ] Pending Appointment View  (Make/Edit)  
- [ ] Advertisement View  
- [ ] Active Advertisement List (User Profile)  

**Admin Views:**
- [ ] Mechanic Shop (Add/Edit/Delete)
- [ ] Mechanic (Add/Edit/Delete)   
- [ ] Advertisement (Add/Edit/Delete - Video/Image/Inspection Report/History Report Imbed Form)
- [ ] Appointments
- [ ] Video Reports

**Tests:**    
- [ ] Test Making Appointments
- [ ] Test Scheduling Appointments
- [ ] Test Uploading Video  
- [ ] Test Viewing Video  
- [ ] Video Stress Test (Many connections and videos)
- [ ] Test Upvoting Video  
- [ ] Test Video Report  
- [ ] Test Uploading History Report
- [ ] Test Uploading Inspection Report
- [ ] Test Creating Advertisement
- [ ] Test Viewing Advertisement
- [ ] Test Releasing Advertisement (Add Advertisement Released Email)


<a name="SearchModule"></a>
### 5. Search Module 

**Models:**  
- [ ] Filters* (optional)
- [ ] Saved Filters*
- [ ] Favourites

**Forms:**  
- [ ] Search Form
- [ ] Adv. Search Form

**Views:**  
- [ ] Search Page 
- [ ] Search Results Page 
- [ ] Favorites Page 

**Tests:**    
- [ ] Test Searching with Variety of Filters
- [ ] Test Favouriting   
- [ ] Search stress test (Many Searches)
