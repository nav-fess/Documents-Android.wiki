## **CloudLoginDaga.json:**
{
   "cloud": { "portal":"portal_name","login":"login_name","p":"pass"},
}
_cloud = owncloud | nextcloud | webdav_


## **PortalLoginDaga.json:**
{
  "domen": { "portal":"portal_name","email":"email_name","p":"pass"},
  "domen": { "portal":"portal_name","email":"facebook","fblogin":"email_for_facebook" ,"fbp":"pass_facebook"},
  "domen": { "portal":"portal_name","email":"google"},
}
_domen = eu|sg|info|com|tk_


## **PersonalLoginDaga.json:**
{
  "personal1": { "email":"email_name","p":"pass"},
  "personal2": { "email":"facebook","fblogin":"email_for_facebook" ,"fbp":"pass_facebook"},
  "personal3": { "email":"google" }
}
_domen = eu|sg|info|com|tk_


## **example PortalRegistrationData.json**
{
"domen": {"name_portal", "email":"email_name", "first_name" : "firstname", "last_name": "last name", "p":"your_pass"}}
}
_domen = eu|sg|info|com_


## **StorageAddData.json**
{
  "domen": { "name_storage":{"login":"login_name","p":"your_pass"}}
  "domen": { "name_storage":{"portal":"portal_name", "login":"login_name","p":"your_pass"}}
}
_domen = eu|sg|info|com_
