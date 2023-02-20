Grundsätzlich ist die Solvis Web-App aus dem Internet nicht erreichbar, weswegen die Solvis V2 App auch nur zu Hause funktioniert. Wenn man die App auch unterwegs nutzen möchte hat man grundsätzlich zwei Möglichkeiten.

1. VPN Konfiguration
2. Solvis Control mit Portfreigabe und  ins Internet stellen

  > Die VPN Konfiguration hat den Vorteil, dass man auch andere Dienste zuhause zugreifen kann wie Fritz Fon.

##  Immer notwendig


Beide Lösung bauen darauf, dass der Internet Router aus dem Internet über einen festen Namen erreichbar ist. Hierzu gibt es diverse kostenlose Dienste. Am bekanntest ist `https://dyndns.org/`.
Sollte eine FritzBox zum Einsatz kommen empfehle ich den eigenen Fritz Dienst der bereits kostenlos ist und direkt in der Fritzbox konfiguriert werden kann:
https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7490/966_MyFRITZ-Konto-erstellen-und-in-FRITZ-Box-einrichten/

Nach der Einrichtung kann die Internetadresse unter "Ihre MyFRITZ!-Adresse" eingesehen werden:

![image](https://user-images.githubusercontent.com/774984/220104460-5d4d212a-9e13-4bdd-8c55-adaae121d8c5.png)


## VPN Konfiguration

- [Fritz Box VPN](https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7530/49_IPSec-VPN-zur-FRITZ-Box-unter-Windows-einrichten/#:~:text=3%20VPN%2DEinstellungen%20in%20FRITZ!Box%20importieren&text=Klicken%20Sie%20im%20Men%C3%BC%20%22Internet,und%20dann%20auf%20%22Weiter%22.)
- [Fritz Tutorial](https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7170/1060_VPN-zur-FRITZ-Box-unter-Android-einrichten/)
- [Android VPN Einrichten](https://support.google.com/android/answer/9089766?hl=de#zippy=)


## Server/Port-Freigabe

Alternativ kann man am Internet Router nur eine Port-Freigabe machen. Damit kann man dan von außen über den Port auf die Solvis Control zugreifen:

### Host aussuchen

Grundsätzlich kann man bei der Fritzbox über den Dropdown den Solvis aussuchen. In selten Fällen muss man die IP manuell eingeben:

  > Die IP hier nur als Beispiel begreifen, das ist die IP die man im Browser eingibt um auf die Solvis Web-App zuzugreifen

![image](https://user-images.githubusercontent.com/774984/220110234-5747b0ff-682b-45a9-9f68-a0bed0ef656a.png)

### Zudem muss man den Port aussuchen

Jetzt kann man in der Regel **Freigaben** hinzufügen, sprich Ports konfigureren die erreichbar sein sollen aus dem Internet. In diesem Beispiel habe ich den Port **80** von Solvis auf die **8080** konfiguriert:

![image](https://user-images.githubusercontent.com/774984/220110641-59d5948a-4260-4b40-a751-ec52f54f06ff.png)

![image](https://user-images.githubusercontent.com/774984/220112663-1539effa-007d-46b6-af93-4fac5c69159c.png)


### Die Adresse in der App konfigurieren

Jetzt kann man einfach den Servernamen aus **Ihre MyFRITZ!-Adresse** in der App eintragen, inklusive mit dem Port den man konfiguriert hat:

<img width="296" alt="image" src="https://user-images.githubusercontent.com/774984/220111545-fd5cff66-e370-4df5-ac26-d08177e32442.png">

