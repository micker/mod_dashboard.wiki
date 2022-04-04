Hello a new feature is added in v2 version
you can know load a matomo dashboard

1. you need an matomo installation and analytics added in you site :)
2. configure matotmo to remove redirection on loading user
by defaut matomo redirect anonymous user to global dasboard and create a loop in my module disable this
![image](https://user-images.githubusercontent.com/2539440/161502766-61a8dc99-0f99-42ff-8606-d864fe0e32fa.png)
3. create user in matomo and allow access to site*
![image](https://user-images.githubusercontent.com/2539440/161503133-21edf7e9-08b3-4d2a-ae4b-7608b3090742.png)
4. login user create in 3 and create a token
![image](https://user-images.githubusercontent.com/2539440/161503816-c39007c7-26e5-481e-8c09-a270627faab4.png)

Becarefull copy and take in security your token you can't check it after

3. in dashboard module add site id and url
![image](https://user-images.githubusercontent.com/2539440/161500826-1d823937-6aa7-4860-afbf-ae27682ce8da.png)


*You can display a dasboard with 2 modes :
- anonyme mode : allow anyone to see dashboard with direct url (not recommended)
![image](https://user-images.githubusercontent.com/2539440/161501442-6c9cd4eb-c9dc-4240-bba8-ffc3ce36b295.png)
- secure mode : need to generate token and user access

