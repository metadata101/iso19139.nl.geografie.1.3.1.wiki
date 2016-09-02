Het installeren van een schema plugin is sinds de vernieuwde opzet helaas niet meer zo eenvoudig als in de 2.x serie van GeoNetwork.

Op deze pagina http://geonetwork-opensource.org/manuals/trunk/eng/users/customizing-application/implementing-a-schema-plugin.html#metadata-schemas-and-profiles staat uitgebreid beschreven hoe een schema-plugin tot stand komt en geinstalleerd kan worden.

In het kort komt het neer op de volgende stappen:
- download code
- pas pom.xml in hoofdproject en schemas subproject aan zodat beide naar elkaar verwijzen
- build GeoNetwork volgens de algemene beschrijving en start
- in Admin > Settings, zorg dat in het veld "Configuratie per standaard" de juiste instellingen voor het schema profiel opgenomen zijn.
- Laadt de templates voor het profiel


