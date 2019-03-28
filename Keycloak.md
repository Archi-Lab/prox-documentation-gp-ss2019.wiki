## Konfiguration

1) Clients anlegen  
- "ptb-web-client"  
Access Type: public   
Nur Standard Flow  
Valid Redirect URIs:  
https://gpdevclient.archi-lab.io/*  
https://gpdev.archi-lab.io/*  
Web Origins:  
https://gpdev.archi-lab.io/
https://gpdevclient.archi-lab.io  

- "project-service"
Access Type: bearer-only

2) Rolen definieren  
- "Dozent"  
Composite Roles - account - view profile  
Damit der User seine Rechte erfragen kann

3) User anlegen  
...  
- Role Mappings: Dozent auswählen  
