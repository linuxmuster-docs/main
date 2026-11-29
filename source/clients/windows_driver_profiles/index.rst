.. include:: /guided-inst.subst

.. _windows-driver-profiles-label:

=============================================
Windows-Treiberprofile in der WebUI verwalten
=============================================

Seit linuxmuster.net 7.4 verteilt LINBO Windows-Treiber passend zum Gerätemodell. Ein Windows-Image reicht damit für viele Modelle: Jeder Client bekommt beim Synchronisieren nur die Treiber, die zu seiner Hardware passen.

Die Treiber liegen auf dem Server in **Treiberprofilen**, einem Ordner pro Gerätemodell unter ``/srv/linbo/drivers/<profil>/``. Ein Profil enthält

* die ``match.conf``: für welchen Hersteller und welches Modell das Profil gilt,
* die ``image.conf``: welchem Image das Profil zugeordnet ist,
* die entpackten Treiber mit ihren ``.inf``-Dateien.

In der WebUI verwaltest Du diese Profile unter :menuselection:`Geräteverwaltung --> LINBO 4` in den Reitern ``Driver profiles`` und ``Hardware inventory``. Wie LINBO die Treiber am Client einspielt, wie Du das Windows-Image dafür vorbereitest und wie Du die Profile ohne WebUI auf der Konsole pflegst, beschreibt die Anleitung `Windows-Treiberprofile einrichten <https://github.com/linuxmuster/linuxmuster-linbo7/blob/main/docs/windows-treiberprofile-einrichten.de.md>`_ im LINBO-Repository. Diese Seite ergänzt sie um die Oberfläche.

.. hint::

   Die Reiter gibt es ab der WebUI-Version, die `webui7 PR #296 <https://github.com/linuxmuster/linuxmuster-webui7/pull/296>`_ enthält (Issue `#295 <https://github.com/linuxmuster/linuxmuster-webui7/issues/295>`_). Die WebUI liest und schreibt ``/srv/linbo/drivers`` nicht selbst, sondern nutzt die Treiber-Schnittstelle der linuxmuster-api (`PR #27 <https://github.com/linuxmuster/linuxmuster-api/pull/27>`_).

So funktioniert es
==================

.. code::

   /srv/linbo/drivers/<profil>/   match.conf + image.conf + Treiber
               │
               │  Profil in der WebUI einem Image zuordnen
               ▼
   /srv/linbo/images/<image>/<image>.driverpostsync   (erzeugt linuxmuster-tools)
               │
               │  Sync am Client: Hersteller/Modell vergleichen,
               │  nur passende Treiber übertragen
               ▼
   C:\Drivers\LINBO   →   Windows installiert beim nächsten Start mit pnputil

Ein Image kann beliebig viele Profile haben, ein Profil gehört zu genau einem Image.

Voraussetzungen
===============

* Das Windows-Image enthält den Autostart-Task, der die Treiber beim Systemstart installiert. Wie Du ihn einrichtest, steht im Abschnitt „Einmalig: Windows-Image vorbereiten“ der `LINBO-Anleitung <https://github.com/linuxmuster/linuxmuster-linbo7/blob/main/docs/windows-treiberprofile-einrichten.de.md>`_. Ein Paket liefert ihn noch nicht mit (`linbo7 Issue #177 <https://github.com/linuxmuster/linuxmuster-linbo7/issues/177>`_). Fehlt der Task, installiert Windows die Treiber erst, wenn sich ein Administrator anmeldet.
* Dein Konto hat das Recht ``lm:linbo:drivers``. Global- und Schul-Administratoren haben es standardmäßig.

.. attention::

   Treiberprofile gelten für **den ganzen Server**, nicht pro Schule. Legt ein Schul-Administrator in einer Mehrschul-Umgebung ein Profil an oder ändert es, betrifft das alle Schulen, deren Images dieses Profil nutzen.

Die Reiter im Überblick
=======================

Driver profiles
---------------

Der Reiter listet alle Profile mit Hersteller (Vendor), Modell (Product), zugeordnetem Image und der Zahl der Clients, auf die das Profil passt.

.. figure:: media/01-driver-profiles.png
   :align: center
   :alt: Reiter Driver profiles mit Treiberprofilen
   :width: 80%

   Treiberprofile in LINBO 4

Rechts in jeder Zeile:

* **Stift**: Profil bearbeiten (``match.conf`` und Image)
* **Kette**: Zuordnung zum Image lösen
* **Papierkorb**: Profil löschen

Hardware inventory
------------------

LINBO lädt bei jedem Start die Hardware-Informationen des Clients auf den Server. Der Reiter zeigt für jeden Client der aktiven Schule Hersteller, Modell und Version sowie die Profile, die darauf passen:

* **grün**: Das Profil passt und ist einem Image der LINBO-Gruppe des Clients zugeordnet. Der Client bekommt diese Treiber beim nächsten Sync.
* **grau**: Das Profil passt zum Modell, ist aber keinem Image dieser Gruppe zugeordnet. Der Client bekommt die Treiber nicht.
* ``No matching profile``: Für dieses Modell gibt es noch kein Profil.
* ``No DMI data``: Der Client hat noch keine Hardware-Informationen gemeldet. Starte ihn einmal in LINBO.

.. figure:: media/02-hardware-inventory.png
   :align: center
   :alt: Reiter Hardware inventory mit Abgleich Modell und Profil
   :width: 80%

   Hardware-Inventar und Abgleich Modell → Profil, gefiltert auf die Räume r20x

Über das Suchfeld filterst Du nach Rechnername, Raum, Gruppe oder Modell.

Im Reiter ``Abbilder`` zeigt die Spalte ``Driver profiles``, welche Profile einem Image zugeordnet sind.

Schritt für Schritt
===================

1. Profil anlegen
-----------------

Am einfachsten legst Du ein Profil aus dem Hardware-Inventar an: Klicke in der Zeile eines Clients mit dem gewünschten Modell auf **+**. Name, Vendor und Product sind dann schon ausgefüllt. Alternativ klickst Du im Reiter ``Driver profiles`` unten auf **Erstellen**.

.. figure:: media/03-create-profile.png
   :align: center
   :alt: Dialog zum Anlegen eines Treiberprofils
   :width: 60%

   Neues Treiberprofil

Name
   Ordnername unter ``/srv/linbo/drivers``. Erlaubt sind Buchstaben, Ziffern, ``.``, ``_`` und ``-``, am Anfang ein Buchstabe oder eine Ziffer, z. B. ``lenovo-21l4``. Der Name hat nichts mit der LINBO-Gruppe zu tun.

Vendor (``match.conf``)
   Muss **genau** dem Hersteller des Clients entsprechen, Groß- und Kleinschreibung zählt. ``*`` passt auf jeden Hersteller.

Product (``match.conf``)
   Muss im Modellnamen des Clients nur **enthalten** sein, Groß- und Kleinschreibung zählt: ``21L4`` passt auch auf ``21L4S00P00``. ``*`` passt auf alle Modelle des Herstellers.

Image (``image.conf``)
   Das Image, nach dessen Sync die Treiber installiert werden. Du kannst das Feld leer lassen und das Profil später zuordnen. Angeboten werden nur Images ohne Punkt im Namen.

Mit **Speichern** legt linuxmuster-tools den Ordner mit der ``match.conf`` an. Ist ein Image gewählt, ordnet es das Profil gleich zu.

.. hint::

   Hersteller und Modell eines Clients ohne Inventar ermittelst Du in der LINBO-Shell mit ``cat /sys/class/dmi/id/sys_vendor`` und ``cat /sys/class/dmi/id/product_name``.

2. Treiber ablegen
------------------

Die Treiber selbst lädst Du (noch) nicht über die WebUI hoch. Kopiere die **entpackten** Treiber mit ihren ``.inf``-Dateien auf dem Server in den Profilordner, Unterordner sind erlaubt:

.. code::

   /srv/linbo/drivers/lenovo-21l4/
   ├── match.conf
   ├── image.conf
   ├── netzwerk/…inf
   └── grafik/…inf

EXE-Installer oder ZIP-Archive werden nicht verarbeitet. Treiber, die Windows schon zum Starten braucht (z. B. Storage), müssen bereits im Image sein.

3. Profil einem Image zuordnen
------------------------------

Öffne das Profil mit dem Stift, wähle unter ``image.conf`` das Image und speichere. linuxmuster-tools schreibt dann die ``image.conf`` des Profils und erzeugt die Datei ``/srv/linbo/images/<image>/<image>.driverpostsync`` neu. Sie enthält die Liste aller Profile des Images.

.. figure:: media/04-edit-profile.png
   :align: center
   :alt: Treiberprofil bearbeiten und Image zuordnen
   :width: 60%

   Profil bearbeiten: match.conf und Image

.. attention::

   Die ``.driverpostsync`` **nicht selbst anlegen oder bearbeiten**. linuxmuster-tools erkennt seine eigenen Dateien an der Kopfzeile ``# Managed-By: linuxmusterTools.linbo.driver_hooks v1``. Eine Datei ohne diese Zeile gilt als fremd und wird nicht überschrieben. Weitere Zuordnungen für dieses Image schlagen dann fehl, bis die Datei entfernt wurde.

4. Abgleich prüfen
------------------

Wechsle in den Reiter ``Hardware inventory``. Die Clients der Gruppe, deren Image Du zugeordnet hast, zeigen das Profil jetzt **grün**. Ist es grau, ist das Image nicht in der ``start.conf`` der Gruppe des Clients eingetragen.

5. Client synchronisieren
-------------------------

Führe am Client ``Sync + Start`` aus. LINBO vergleicht Hersteller und Modell mit den ``match.conf`` der Profile des Images, überträgt nur die passenden Treiber nach ``C:\Drivers\LINBO``, und Windows installiert sie beim nächsten Start.

Zuordnung lösen und Profil löschen
==================================

* **Kette** löst die Zuordnung. linuxmuster-tools erzeugt die ``.driverpostsync`` des Images neu. Hat das Image danach kein Profil mehr, bleibt eine leere ``.driverpostsync`` stehen. Das ist gewollt: So räumen die Clients ihre alten Treiber beim nächsten Sync auf.
* **Papierkorb** löscht das Profil. Ein zugeordnetes Profil kann nicht gelöscht werden, löse vorher die Zuordnung.

.. attention::

   Das Löschen entfernt den ganzen Ordner ``/srv/linbo/drivers/<profil>`` mit allen Treibern darin und lässt sich nicht rückgängig machen. Die Treiber bekommst Du nur aus Deiner Datensicherung zurück.

Typische Fehler
===============

``linuxmuster-api is not available for this session``
   Die WebUI erreicht die linuxmuster-api nicht. Melde Dich neu an. Hilft das nicht, prüfe, ob der Dienst ``linuxmuster-api`` läuft.

``Permission denied`` in den Reitern
   Deinem Konto fehlt das Recht ``lm:linbo:drivers``.

``Driver profile already exists``
   Es gibt schon ein Profil mit diesem Namen, auch wenn es sich nur in Groß- und Kleinschreibung unterscheidet. Wähle einen anderen Namen.

``contains unsupported characters`` oder ``Windows-reserved profile name``
   Vendor/Product enthalten Zeichen, die LINBO nicht verarbeiten kann, oder der Name ist unter Windows reserviert (z. B. ``con``). Passe die Eingabe an.

``Invalid image.conf`` am Profil
   Die ``image.conf`` wurde von Hand geändert und ist ungültig. Solange sie ungültig ist, lässt sich das Profil in der WebUI weder neu zuordnen noch lösen oder löschen. Weil linuxmuster-tools beim Zuordnen die ``image.conf`` aller Profile liest, schlagen bis dahin auch Zuordnungen anderer Profile fehl. Korrigiere die Datei auf dem Server auf genau eine Sektion ``[image]`` mit genau einer Zeile ``name = <image>``, ohne Kommentare in der Zeile.

``Driver profile … is assigned`` beim Löschen
   Das Profil ist noch einem Image zugeordnet. Löse zuerst die Zuordnung (Kette), dann lösche es.

``Driver profile created, but the image assignment failed``
   Das Profil wurde angelegt, die Zuordnung nicht, z. B. weil das Image nicht existiert oder seine ``.driverpostsync`` fremd ist (siehe oben). Das Profil ist da: ordne es nach der Korrektur mit dem Stift zu.

Profil im Inventar grau
   Das Profil ist keinem Image zugeordnet oder einem, das die Gruppe des Clients nicht nutzt. Ordne es dem Image der Gruppe zu.

Client zeigt ``No matching profile``, obwohl es ein Profil gibt
   Vendor stimmt nicht genau (Schreibweise, Leerzeichen, Groß/Klein) oder Product ist nicht im Modellnamen enthalten. Vergleiche mit den Werten im Inventar.

Treiber werden erst nach Anmeldung eines Administrators installiert
   Im Windows-Image fehlt der Autostart-Task, siehe Voraussetzungen.

Was linuxmuster-tools im Hintergrund prüft und schreibt, und welche Protokolle am Client und unter Windows weiterhelfen, beschreibt der Abschnitt „Prüfen“ der `LINBO-Anleitung <https://github.com/linuxmuster/linuxmuster-linbo7/blob/main/docs/windows-treiberprofile-einrichten.de.md>`_.

Weiterführend
=============

* `Windows-Treiberprofile einrichten <https://github.com/linuxmuster/linuxmuster-linbo7/blob/main/docs/windows-treiberprofile-einrichten.de.md>`_ (linbo7, `PR #176 <https://github.com/linuxmuster/linuxmuster-linbo7/pull/176>`_)
* Windows-Autostart-Task als Paket: `linbo7 Issue #177 <https://github.com/linuxmuster/linuxmuster-linbo7/issues/177>`_
* WebUI: `Issue #295 <https://github.com/linuxmuster/linuxmuster-webui7/issues/295>`_, `PR #296 <https://github.com/linuxmuster/linuxmuster-webui7/pull/296>`_
* linuxmuster-api: `PR #27 <https://github.com/linuxmuster/linuxmuster-api/pull/27>`_
