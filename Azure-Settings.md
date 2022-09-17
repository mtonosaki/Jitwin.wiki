## Active Directory

to prepare login system of Jitwin, follow the below steps.
1. Create a new application to AzureAD
2. Assign users to Jitwin's AAD
3. Set permission for GraphAPI
4. Grant admin consent
5. Make a client secret


***

### 1.Create a new appilcation to AzureAD
- Open [Azure Portal](https://portal.azure.com/) with your Jitwin subscription.  
- Open Azure Active Directory (AAD)  
![IMG000751-20220917-204057-TOMARIKA - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190854769-21f337a8-4fdc-426a-9d91-02bb57b12de0.png)
- New Registory  
![IMG000753-20220917-204226-tomarika - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190854876-dc286387-a55f-4e80-804f-cec087447dcc.png)
![IMG000755-20220917-204638-Register an application - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855105-a7f8fc8b-da61-46be-9285-c395b810deb0.png)
- Add Endpoint URI and confirm the other settings.  
![IMG000757-20220917-205114-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855218-4db42b53-a847-4e16-9913-024823c7c970.png)
![IMG000759-20220917-205230-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855289-20aa6ec0-f2d6-4018-be55-cfb265113098.png)

### 2.Assign users to Jitwin's AAD

- Open the Jitwin applicaiton  
![IMG000761-20220917-205733-tomarika - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855587-03943cf2-b72c-482b-8660-c28174647cae.png)
![IMG000763-20220917-210216-Enterprise applications - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855659-00c1b208-5b76-484d-9fdf-507a93bc6eab.png)
- Add users or groups of login target  
![IMG000765-20220917-210418-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190855770-d3c0378b-35b8-4901-88b6-9c04140dc501.png)

### 3. Set permission for GraphAPI
- Open Jitwin application using [AAD]-->[App registrations]-->[Jitwin]  
- Add permissions
![IMG000767-20220917-214620-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857580-83c068bb-10fe-4afe-8cd6-9f08ce52900f.png)
![IMG000769-20220917-214730-Request API permissions - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857616-2899bd03-d963-4ab8-8e51-f79194c2f78e.png)
![IMG000771-20220917-214816-Request API permissions - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857643-1b6e78b7-b476-4b0e-86d1-142ae6a01f2f.png)
- Add two permissions   ```User.ReadBasic.All``` and ```offline_access```  
- Then confirm them in the below screen.  
![IMG000773-20220917-215020-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857727-0e559058-7e81-422a-a631-3bfc139b7010.png)

### 4. Grant admin consent  
Depending on your AAD policy, you may need to grant admin consent to permissions.  
![IMG000775-20220917-215517-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857913-aeb3fa64-9a15-4c89-908a-93ed79f4a729.png)
　　　↓　↓　↓　    
![IMG000777-20220917-215706-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190857993-e723aaec-319a-467c-9eb7-ad2c2b678336.png)

### 5. Make a client secret  
- Open Jitwin application using [AAD]-->[App registrations]-->[Jitwin]  
- and make a new client secret.  
![IMG000779-20220917-220039-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190858177-018f5e4f-c8ad-4105-a5a4-9587ca953c0d.png)
- Then, copy the client secret.  
![IMG000781-20220917-220206-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190858305-9e61eeef-62d1-4463-91ed-35a0b26af779.png)
- You will also need to copy your Tenant ID and Client ID.  
![IMG000783-20220917-220518-Jitwin - Microsoft Azure](https://user-images.githubusercontent.com/34669114/190858468-9f48f350-c328-46e9-b1b1-217c9a6b411a.png)







