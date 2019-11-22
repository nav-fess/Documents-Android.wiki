## Examples:

## **CloudLoginData.json**
```
{  
  "cloud":
 { 
  "portal":"portal_name",
  "login":"login_name",
  "p":"pass"
 }  
}  
```
_cloud = owncloud | nextcloud | webdav_
  

## **PortalLoginData.json**
```
{  
  "domain":
 { 
  "portal":"portal_name",
  "email":"email_name",
  "p":"pass"
 },  
  "domain":
 { 
  "portal":"portal_name",
  "email":"facebook",
  "fblogin":"email_for_facebook",
  "fbp":"pass_facebook"
 },  
  "domain":
 {
  "portal":"portal_name",
  "email":"google"
 }  
} 
``` 
_domain = eu | sg | info | com | tk_
```
{  
    "enterprise": [  
        {  
            "portal": "portal.com",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.sg",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.eu",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.info",  
            "login": "login_name",  
            "pass": "pass"  
        }  
    ],  

    "personal": [  
        {  
            "login": "login_name",  
            "pass": "pass"  
        },  
        ....  
        {  
            "login": "login_name",  
            "pass": "pass"  
        }  
    ],  

    "facebook": [  
        {  
            "portal": "portal.com",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.sg",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.eu",  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "portal": "portal.info",  
            "login": "login_name",  
            "pass": "pass"  
        }  
    ],  

    "google": [  
        { "portal": "portal.com"  },  
        { "portal": "portal.sg"   },  
        { "portal": "portal.eu"   },  
        { "portal": "portal.info" }  
]
```


## **PortalRegistrationData.json**
```
{  
  "domain":
 {
 "portal":"name_portal",
 "email":"email_name",
 "first_name" : "firstname",
 "last_name": "last name",
 "p":"your_pass"
 }
}  
```
_domain = eu | sg | info |com_


## **StorageAddData.json**
```
{  
  "domain":
  { "name_storage":
   {
    "login":"login_name",
    "p":"your_pass"
  }
 },  
 "domain":
 { "name_storage":
  {
   "portal":"portal_name",
   "login":"login_name",
   "p":"your_pass"
  }  
 }
}
```  
_domain = eu | sg | info | com_
