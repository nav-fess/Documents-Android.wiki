## Examples:

## **CloudLoginData.json**
```
{  
    "owncloud":[  
   {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pass":"pass"  
   },  
  ....
  {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pass":"pass"  
   }  
  ],  
 "nextcloud":[  
 {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pass":"pass"  
   },  
  ....  
  {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pas":"pass"  
   }  
  ],  
 "webdav":[  
 {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pass":"pass"  
   },  
  ....  
  {   
    "portal":"portal_name",  
    "login":"login_name",  
    "pass":"pass"  
  }  
 ]  
}  
```
## **PortalLoginData.json**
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
        {  "portal": "portal.com",  
            "login": "login_name",  
            "pass": "pass"  
        },
        {  "portal": "portal.sg",  
            "login": "login_name",  
            "pass": "pass"  
        },
        {  "portal": "portal.eu",  
            "login": "login_name",  
            "pass": "pass"  
        },
        {  "portal": "portal.info",  
            "login": "login_name",  
            "pass": "pass"  
        }    
    ]
}
```
## **PersonalLoginData.json**
```
{    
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
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "login": "login_name",  
            "pass": "pass"  
        },  
        {  
            "login": "login_name",  
            "pass": "pass"  
        }  
    ],  

    "google": [  
        {  
            "login": "login_name",  
            "pass": "pass"  
        },
        {  
            "login": "login_name",  
            "pass": "pass"  
        },
        {  
            "login": "login_name",  
            "pass": "pass"  
        }    
    ]
```

## **PortalRegistrationData.json**
```
{  
    "domain":[  
    {  
     "portal_name":"portal_name",  
     "login":"email",  
     "first_name" : "first_name",  
     "last_name": "last_name",  
     "pass":"your_pass"  
    },
    ......
   
    {  
     "portal_name":"portal_name",  
     "login":"email",  
     "first_name" : "first_name",  
     "last_name": "last_name",  
     "pass":"your_pass"  
    }  
 ],  
.....  
    "domain":[  
    {  
     "portal_name":"portal_name",  
     "login":"email",  
     "first_name" : "first_name",  
     "last_name": "last_name",  
     "pass":"your_pass"  
    },  
    ......  
   
    {  
     "portal_name":"name_portal",  
     "login":"email",  
     "first_name" : "first_name",  
     "last_name": "last_name",  
     "pass":"your_pass"  
    }  
   ]  
}    
```
_domain = eu | sg | info |com_  


## **StorageAddData.json**  
```
{  
  "portal_name": {  
    "account_data": {  
      "login":"email",  
      "pass":"your_pass"  
    },  
    "storage_data":[  
      {  
        "name":"your_storage_name"  
        "login":"your_login_name",  
        "pass":"your_pass_storage"  
      },  
      ...
      "storage_data":  
      {  
      "name":"your_storage_name"  
      "login":"your_login_name",  
      "pass":"your_pass_storage"  
      }  
    ]  
  },  
  ...  
  "portal_name":{  
    "account_data":{  
      "login":"email",  
      "pass":"your_pass"  
    },  
    "storage_data":[  
     {  
       "name":"your_storage_name",  
       "login":"your_login_name",  
       "pass":"your_pass_storage"  
     },  
     ...  
     "storage_data":  
     {  
       "name":"your_storage_name",  
       "login":"your_login_name",  
       "pass":"your_pass_storage"  
     }  
   ]  
  }  
}  
``` 
## **roles.json**  
```
{  
  "url": "example.onlyoffice.com",  
  "accounts": [  
    {  
      "login": "testadmin@example.com",  
      "pass": "somepass",  
      "role": "admin"  
    },  
    {  
      "login": "testguest@example.com",  
      "pass": "somepass",  
      "role": "guest"  
    }  
  ]  
}  
``` 