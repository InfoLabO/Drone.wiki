1. Activer le bluetooth
2. Connecter au module Bluetooth_V3 mac : 20:14:05:16:21:66
3. Binder la device en port seriel avec la commande :
'''sudo rfcomm bind /dev/rfcomm0 20:14:05:16:21:66 1'''
4. Ouvrir moserial
5. Cliquer sur ''paramétrage de port'' 
6. Sélectionner le périphérique ''/dev/rfcomm0''
7. C'est prêt.