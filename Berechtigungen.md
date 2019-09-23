# Berechtigungen

Die Authentifizierung findet über einen keycloack Server statt, und es wird ein Bearer Token für Anfragen von Rollen erwartet.

Ressource: **Module**   
Pfad: /modules/  
**Erlaubte Berechtigungen ** 

| Rolle  | Aktion             |
| ------ | ------------------ |
| Alle   | Get, Head, Options |
| Dozent | Get, Head, Options |

Ressource: **StudyCourse**  
Pfad: /studyCourses/  
**Erlaubte Berechtigungen ** 

| Rolle  | Aktion             |
| ------ | ------------------ |
| Alle   | Get, Head, Options |
| Dozent | Get, Head, Options |

